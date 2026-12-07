# Errors and limits

The errors Swish tools return, what to do about each, how to retry safely, and the limits that apply.

- [Error format](#error-format)
- [Error codes](#error-codes)
- [Retrying safely](#retrying-safely)
- [Authentication errors](#authentication-errors)
- [Usage limits](#usage-limits)
- [Sign-in limits](#sign-in-limits)
- [Cart and order limits](#cart-and-order-limits)

## Error format

When Swish refuses a tool call, the result has `isError: true` and one text block with a JSON object:

```json
{
  "error": "quote_changed",
  "message": "Something changed since the quote (details says what, with the new bill). Nothing was ordered. get_quote gives a new one to show the customer.",
  "details": { }
}
```

| Field | Description |
| --- | --- |
| `error` | A fixed code from [Error codes](#error-codes). Branch on this, not on the message |
| `message` | A fixed sentence saying what happened and what to try. It may change wording over time |
| `details` | Facts that help, present only for some codes. For example, the categories a menu has, or how much Swish Money is short. When Swish gives its own sentence for a refusal, it's in `details.swish_message`. Show it to the customer as it is |

An unexpected failure returns `{"error": "internal_error", "message": "Something went wrong on Swish’s side. Try again in a minute."}`. If that happens on `add_address`, `place_order` or `cancel_order`, don't simply try again: follow [Retrying safely](#retrying-safely).

Arguments that don't fit the tool's input schema, such as a missing or unknown field or a value out of bounds, are refused before the tool runs. The result also has `isError: true`, but its text is a plain-language message, not the JSON above. Fix the arguments rather than sending the same call again. An unknown tool name or a malformed `tools/call` request gets a JSON-RPC error instead of a result.

If you get any other error text you can't parse, don't assume nothing happened. Treat it like `internal_error`.

See [Tool call examples](tool-call-examples.md#reading-a-reply) for a complete reply of each kind.

## Error codes

### Account and service

| Code | Meaning | What to do |
| --- | --- | --- |
| `not_available` | The tool or input is turned off for this account | Tell the customer, who can contact Swish support. Don't retry. For a menu input, ask again without it |
| `account_blocked` | Swish can't take orders from this account now | The customer can contact Swish support |
| `swish_unavailable` | Swish didn't answer in time | For a read-only or idempotent tool, try once more. For `add_address`, `place_order` or `cancel_order`, follow [Retrying safely](#retrying-safely) |
| `too_many_requests` | The account made too many of these requests. `details.retry_after_seconds` says how long to wait | Wait that many seconds, then try again. See [Usage limits](#usage-limits) |
| `internal_error` | Something went wrong on Swish's side | For a read-only or idempotent tool, try again in a minute. For `add_address`, `place_order` or `cancel_order`, follow [Retrying safely](#retrying-safely) |

### Addresses

| Code | Meaning | What to do |
| --- | --- | --- |
| `address_not_found` | The `address_id` isn't one of the customer's saved addresses | Call `list_addresses` for valid ids |
| `no_store_for_address` | Swish doesn't deliver to this address yet | Use another saved address |
| `place_not_found` | Swish couldn't use that place | Use a `place_id` from `search_places`, or pick another match |
| `no_store_for_place` | Swish doesn't deliver to this place, so nothing was saved | Tell the customer. Don't save a nearby place to get around it |
| `place_search_limit` | The customer has used today's place searches | Try again tomorrow, or add the address in the Swish app |

### Menu and dishes

| Code | Meaning | What to do |
| --- | --- | --- |
| `store_not_taking_orders` | The kitchen for this address is closed, paused or too busy | Tell the customer. Try again later |
| `dish_not_found` | The dish isn't on the menu at this address | Use a `dish_id` from `get_menu` or `search_menu` |
| `unknown_category` | The category isn't on this menu. `details` lists the categories it has | Use one of the listed categories |
| `collection_unavailable` | Swish couldn't read that collection just now | Ask again without `collection` for the whole menu |
| `invalid_cursor` | The cursor doesn't belong to this request | Ask again without a cursor |

### Cart

| Code | Meaning | What to do |
| --- | --- | --- |
| `invalid_options` | The choices don't fit this dish, or the answer to a choices [form](tools.md#forms) has expired or doesn't belong to this call | Call `get_dish_options` for the groups, bounds and available options, or ask for the choices again |
| `choices_required` | The dish has choices the customer hasn't confirmed. The cart didn't change | Show the choices, get the customer's confirmation, then retry with `choices_confirmed: true` |
| `choice_cancelled` | The customer declined or dismissed the choices form. This request changed nothing | Ask the customer what they'd like to do. Don't send the form again unless they ask |
| `quantity_limit` | A cart holds at most 3 of one dish | Let the customer choose what to change |
| `too_many_lines` | A cart holds at most 20 lines | Let the customer choose what to remove |
| `cart_address_required` | There are carts for more than one delivery area | Call `clear_cart` with an `address_id` |
| `cart_not_served` | Swish can't serve some of the cart as chosen. `details` lists the dishes and choices | Change or remove those lines with `update_cart` |

### Checkout

| Code | Meaning | What to do |
| --- | --- | --- |
| `cart_empty` | The cart is empty | Add dishes with `update_cart` |
| `dish_unavailable` | A dish in the cart is out of stock or can't be made now | Name it, offer its substitutes, and remove it only once the customer agrees |
| `payment_method_not_available` | That payment method can't be used for this account or order | Offer another method. Don't suggest adding money |
| `swish_money_not_enough` | The Swish Money balance doesn't cover the bill. `details` gives the balance, the bill, the amount short and an `add_money_url` | Tell the customer how much is short and give the link, or offer another method |
| `cash_not_available` | Cash on delivery isn't available for this order | Offer another method |
| `order_too_large` | Swish can't take an order this large | Make the cart smaller |
| `quote_not_found` | The `quote_id` isn't known | Call `get_quote` |
| `quote_expired` | The quote is older than 10 minutes | Call `get_quote`. If the items, address, bill and method are unchanged, go ahead without asking again |
| `quote_changed` | Something changed since the quote. `details` says what, with the new bill. Nothing was ordered | Call `get_quote`, show the customer the changed terms and get their agreement before you order |
| `order_in_progress` | The customer already has an order on its way | Use `get_order_status`. A new order can be placed once that order has ended, such as when it's delivered or its cancellation is confirmed |
| `payment_pending` | Another of the customer's orders is waiting for UPI payment. `details.order_id` gives its number when there is one. This request placed no order | Follow that order with `get_order_status`, passing `details.order_id`, or no `order_id` when there's none. The customer can pay it before its link expires, or wait for it to expire. If they ask, `cancel_order` can cancel it. Don't place another order meanwhile |
| `order_being_placed` | Another of the customer's orders is still being placed. `details.order_id` gives its number when there is one. This request placed no order | Call `get_order_status`, passing `details.order_id`, or no `order_id` when there's none. Wait for that order's outcome before you order again |
| `order_unresolved` | The outcome of an earlier order isn't known yet. `details.order_id` gives its number when there is one. This request placed no order | Call `get_order_status`, passing `details.order_id`, or no `order_id` when there's none. Don't order again until it's settled. If it stays unclear, the customer can contact Swish support, who will check the charge |
| `reservation_failed` | Swish couldn't place the order right now. Nothing was ordered | Call `get_quote` for a new quote to try again |
| `order_not_placed` | Swish couldn't place the order. Nothing was charged | Offer to try again with a new bill |
| `order_not_found` | The order isn't known for this account | Check the `order_id`, or call `get_order_status` without one |

### Cancellation

These come from `cancel_order`. See [Cancelling an order](tools.md#cancelling-an-order).

| Code | Meaning | What to do |
| --- | --- | --- |
| `order_not_cancellable` | The order can't be cancelled here. `details.reason` says why: `placed` (placed or paid), `being_placed`, `checking` or `busy` | Show `message` and follow it. For a placed or paid order, it sends the customer to Help in the Swish app |
| `order_not_found` | No unpaid order placed through this assistant has that number, or there's none to cancel | Show `message`. An order placed in the Swish app can be cancelled through Help in the app |
| `cancel_unconfirmed` | Swish didn't confirm whether the order is cancelled | Don't say it's cancelled, and tell the customer not to pay its link. Follow [Retrying safely](#retrying-safely) |

### Codes not listed here

Swish can add codes. Treat a code your app doesn't know as a failed call whose outcome may not be clear: show `message` to the customer, and don't retry automatically. After `add_address`, `place_order` or `cancel_order`, don't assume nothing happened. Check with `list_addresses` or `get_order_status`, as in [Retrying safely](#retrying-safely).

## Retrying safely

For an unclear result, check whether a write already happened before repeating it. In particular:

- **`add_address`** saves a new address on every call. If a call's outcome is unclear, call `list_addresses` and check whether the address was saved before you try again.
- **`place_order`** can place an order even when it doesn't return a clear result. Before you place an order again:

  1. If `place_order` timed out, returned `swish_unavailable` or `internal_error`, or returned the status `checking`, don't call `get_quote` or `place_order` again yet.
  2. Call `get_order_status`. Pass the `order_id` if you have one. Without it, the tool gives the customer's current order, including one placed through an assistant that's still being settled.
  3. If the status shows the order, tell the customer and don't order again. If it shows `checking`, wait and ask again.
  4. Only when the status shows that nothing was placed, such as `not_placed`, offer to try again with a new quote, and get the customer's agreement first.
  5. If the outcome stays unclear, tell the customer not to order again and to contact Swish support through Help in the Swish app or at [support@justswish.in](mailto:support@justswish.in), giving the order number if they have one.

  Calling `place_order` again with the same `quote_id` is safe: it returns the same order rather than placing a second one. A new quote isn't protected in the same way, because it can place a new order.

- **`cancel_order`** can cancel an order even when it doesn't return a clear result. After a timeout, `swish_unavailable`, `internal_error` or `cancel_unconfirmed`:

  1. Don't tell the customer the order is cancelled, and don't start a new order in its place yet.
  2. Call `get_order_status` with that order's `order_id`.
  3. If the order is `awaiting_payment`, tell the customer not to pay its link until the outcome is clear.
  4. To try again, repeat the same request with the same `order_id`. It doesn't cancel any other order.
  5. If the outcome stays unclear, the customer can use Help in the Swish app or contact [support@justswish.in](mailto:support@justswish.in).

## Authentication errors

The `/mcp` endpoint answers HTTP `401` with a `WWW-Authenticate` header when the access token is missing, expired or revoked. A client that follows MCP authorization refreshes the token or starts sign-in again. See [Authentication](authentication.md).

## Usage limits

Every tool has a usage limit for each customer. Limits apply across all of a customer's assistant connections, and Swish sets and changes them to keep the service reliable, so don't rely on fixed numbers.

When a limit is reached, the tool returns `too_many_requests`, and nothing is done:

```json
{
  "error": "too_many_requests",
  "message": "This account has made too many of these requests through the assistant. It can make this one again in about 5 minutes.",
  "details": { "retry_after_seconds": 300 }
}
```

`details.retry_after_seconds` is a whole number of seconds. Wait at least that long before you call the same tool again. Use the number rather than reading the message.

Place searches have their own daily limit, shared by `search_places` and `add_address`. When it's reached, they return `place_search_limit`. The customer can try again the next day, or add the address in the Swish app.

At busy times, Swish may also answer `too_many_requests` or `swish_unavailable`.

## Sign-in limits

If sign-in is temporarily limited, Swish's sign-in page shows how long to wait before trying again. A sign-in that isn't finished in time expires, and the customer starts again from their assistant or app.

## Cart and order limits

These limits affect what a cart and an order can hold. Tool inputs that would break them are refused with the codes in [Cart](#cart) and [Checkout](#checkout).

| What | Limit |
| --- | --- |
| Quantity of one dish in a cart | 3 |
| Lines in a cart | 20 |
| A quote is valid for | 10 minutes |
| A cart is kept after the last change | 24 hours |
| Orders on their way at once | 1 |
