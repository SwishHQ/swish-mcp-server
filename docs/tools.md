# Tools reference

Each tool the Swish MCP server offers, with its inputs, results and annotations, and how the tools fit together in an order.

Build against the schemas your client gets from `tools/list` after sign-in. If they differ from this page, follow `tools/list`. [Tool call examples](tool-call-examples.md) has example arguments and results for every tool.

- [Conventions](#conventions)
- [Tools at a glance](#tools-at-a-glance)
- [A typical order](#a-typical-order)
- [Forms](#forms)
- [Addresses](#addresses): [`list_addresses`](#list_addresses), [`search_places`](#search_places), [`add_address`](#add_address)
- [Menu](#menu): [`get_menu`](#get_menu), [`search_menu`](#search_menu), [`get_dish_options`](#get_dish_options)
- [Cart](#cart): [`get_cart`](#get_cart), [`update_cart`](#update_cart), [`clear_cart`](#clear_cart)
- [Orders](#orders): [`get_quote`](#get_quote), [`place_order`](#place_order), [`get_order_status`](#get_order_status), [`get_past_orders`](#get_past_orders)
- [Cancelling an order](#cancelling-an-order): [`cancel_order`](#cancel_order)

## Conventions

- **Who the tools act for.** Every tool acts for the Swish customer who signed in, and the connection identifies that customer, so no tool needs a customer ID.
- **Features that are turned off.** If a tool or input is turned off for a customer, the call returns `not_available` and does nothing.
- **Ids.** `address_id`, `dish_id`, `group_id`, `option_id`, `quote_id` and `order_id` are opaque strings. Use them exactly as a tool returned them. `order_id` is Swish's reference for an order.
- **Prices.** Every price is in Indian rupees (`currency: "INR"`) and comes from Swish. Don't calculate prices or totals yourself; read them from the tool results.
- **Null means unknown.** A field that can be `null` is `null` when Swish doesn't know or doesn't give the value. Never read `null` as `false`, zero or a default. For example, a dish whose `diet` is `null` isn't known to be veg or non-veg.
- **Results.** A successful call returns `structuredContent`, which matches the tool's `outputSchema`, and the same JSON as a text block.
- **Errors.** A call that Swish refuses returns `isError: true`, with a text block holding `{"error": "<code>", "message": "...", "details": {...}}`. `details` is present only when it helps. Arguments that don't fit a tool's input schema are refused with `isError: true` too, but with a plain-text message instead of this JSON. See [Errors and limits](errors-and-limits.md#error-format).
- **Usage limits.** Every tool has a usage limit for each customer. When it's reached, the call returns `too_many_requests` with `details.retry_after_seconds`. See [Usage limits](errors-and-limits.md#usage-limits).
- **Paging.** Tools that page return `next_cursor`. Pass it back as `cursor` to get the next page. It's `null` on the last page.
- **Inputs are strict.** Unknown fields are rejected. Strings and numbers have bounds, listed with each tool.
- **Annotations.** Every tool sets `readOnlyHint`, `destructiveHint`, `idempotentHint` and `openWorldHint`. They're hints: use them to guide approvals, and get the customer's agreement before placing or cancelling an order.

## Tools at a glance

| Tool | Title | What it does | Read-only | Destructive | Idempotent |
| --- | --- | --- | :---: | :---: | :---: |
| `list_addresses` | List saved addresses | Lists the customer's saved delivery addresses | ✓ | | ✓ |
| `search_places` | Search places | Finds up to five places in India that match a typed address | ✓ | | ✓ |
| `add_address` | Add a delivery address | Saves a place as a new delivery address, if a Swish kitchen delivers there | | | |
| `get_menu` | Get the menu | Gives the menu of the kitchen that delivers to an address | ✓ | | ✓ |
| `search_menu` | Search the menu | Finds dishes by name or description on that menu | ✓ | | ✓ |
| `get_dish_options` | Get a dish's choices | Gives a dish's details, variants and add-ons | ✓ | | ✓ |
| `get_cart` | Get the cart | Gives the assistant's cart, priced by Swish | ✓ | | ✓ |
| `update_cart` | Update the cart | Sets quantities of cart lines, then gives the priced cart | | | ✓ |
| `clear_cart` | Clear the cart | Empties the cart for a delivery area | | ✓ | ✓ |
| `get_quote` | Get the final bill | Gives the final bill for a payment method, with a `quote_id` | ✓ | | ✓ |
| `place_order` | Place the order | Places the order for a quote | | ✓ | ✓ |
| `get_order_status` | Get an order's status | Gives the state of an order | ✓ | | ✓ |
| `get_past_orders` | Past Swish orders | Lists the customer's past orders | ✓ | | ✓ |
| `cancel_order` | Cancel an unpaid order | Cancels an order that's still waiting for UPI payment | | ✓ | ✓ |

`openWorldHint` is `false` for every tool: each one works only with Swish.

## A typical order

```text
list_addresses                      pick the delivery address
  └─ get_menu / search_menu         find dishes at that address's kitchen
       └─ get_dish_options          read a chosen dish's choices
            └─ update_cart          add the dish with the confirmed choices
                 └─ get_cart        review items, bill and "Deliver to" with the customer
                      └─ get_quote  final bill for the payment method the customer chose
                           └─ place_order
                                └─ get_order_status
```

If the customer has no saved address, start with `search_places` and `add_address`.

Call `place_order` only after the customer has seen the final items, bill and delivery address and agreed to pay. See [Your responsibilities](developers.md#your-responsibilities).

Cancelling is a separate flow, used only when the customer asks for it. See [Cancelling an order](#cancelling-an-order).

## Forms

Some tools can ask the customer to choose a dish's options in a form, through MCP [elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation). Swish asks for a form only on a request that uses protocol revision 2026-07-28 and declares form elicitation in its client capabilities.

| Tool | The form asks for | When |
| --- | --- | --- |
| `get_dish_options` | The dish's choices | With `prompt_for_choices: true` |
| `update_cart` | The choices of a dish being added | When a new dish's choices aren't confirmed |

Instead of a finished result, the call then returns an input-required result, with the form in `inputRequests` and an opaque `requestState`. To continue:

1. Show the form to the customer. Build it from its `requestedSchema`. Its field names are opaque, so don't map them to groups or options yourself.
2. Send the same tool call again, with the same arguments and a new JSON-RPC `id`. Add the customer's answer in `inputResponses`, under the key the form came with, and the `requestState` exactly as you got it. Both go in `params`, not in `arguments`. See [Multi round-trip requests](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr).
3. An answer works only for the call that asked for it. If the form has expired or the arguments differ, the call is refused with `invalid_options`. Ask again.

If the customer declines or dismisses a form, the request changes nothing and returns `choice_cancelled`. Never answer a form for the customer. Swish's forms only ask for dish choices, never for a one-time code, a password or payment details.

Clients without forms ask in the chat. `get_dish_options` returns the groups to show the customer, and you send their picks to `update_cart` with `choices_confirmed: true`. See [Tool call examples](tool-call-examples.md#choosing-a-dishs-options).

## Addresses

### `list_addresses`

Lists the delivery addresses saved on the customer's Swish account. The `address_id` is what the menu, cart and order tools take.

| Input | Type | Required | Description |
| --- | --- | :---: | --- |
| `limit` | integer, 1–20 | | How many addresses to return. Default 10 |
| `cursor` | string, ≤ 500 | | `next_cursor` from the previous page |

**Returns** `addresses`, each with `address_id`, `label`, `address`, `city` and `pincode` (both nullable) and `valid` (whether Swish marks the address valid), the `total` number of saved addresses, and `next_cursor`.

### `search_places`

Finds up to five places in India that match an address the customer typed. Nothing is saved.

| Input | Type | Required | Description |
| --- | --- | :---: | --- |
| `query` | string, 3–100 | ✓ | The address as the customer typed it, such as a building, street and area |

**Returns** `places`, each with a `place_id`, a `name` and the rest of the `address`.

**Notes**

- Each search counts towards a daily limit for the customer, shared with `add_address`. When it's reached, the call returns `place_search_limit`. Make one good query, with the building, street and area, rather than several small variations. Leave out the flat number.
- Let the customer pick the right place from the results before you call `add_address`.

### `add_address`

Saves a place from `search_places` as one of the customer's Swish delivery addresses, with their label and flat, floor and landmark. It saves the address only where a Swish kitchen delivers. Elsewhere nothing is saved.

| Input | Type | Required | Description |
| --- | --- | :---: | --- |
| `place_id` | string, 1–300 | ✓ | A `place_id`, as `search_places` gives it |
| `label` | string, 1–30 | ✓ | The customer's name for the address, such as Home or Office |
| `details` | string, 1–200 | ✓ | The flat or house number, floor and a landmark, as the customer gives them |

**Returns** the saved `address`, with the same fields as in `list_addresses`, and the `kitchen` that delivers there: whether it's taking orders, its delivery time and a note.

**Notes**

- Each call saves a new address, so it isn't idempotent. Don't repeat a call for the same place. If a call's outcome is unclear, check `list_addresses` before you try again.
- Counts towards the same daily limit as `search_places`.
- Refusals: `no_store_for_place` when Swish doesn't deliver there, `place_not_found` and `place_search_limit`.

## Menu

### `get_menu`

Gives the menu of the Swish kitchen that delivers to one saved address, a page at a time.

| Input | Type | Required | Description |
| --- | --- | :---: | --- |
| `address_id` | string, 1–64 | ✓ | A saved address id, as `list_addresses` gives it |
| `veg_only` | boolean | | Only vegetarian dishes. Default `false` |
| `max_price` | number, > 0 to 100000 | | Only dishes priced at most this, in rupees |
| `category` | string, 1–100 | | Only dishes in this menu category, such as `Rolls` |
| `limit` | integer, 1–50 | | How many dishes to return. Default 20 |
| `cursor` | string, ≤ 500 | | `next_cursor` from the previous page |
| `collection` | enum | | Only the dishes in one of the Swish app's own collections, such as `new` for its new dishes. `tools/list` gives the accepted keys |
| `include_discovery` | boolean | | Adds `discovery`: the app's food collections and curated sections for this address. Omitted by default |

**Returns**

- `kitchen`: its `state` (`open`, `rain` or `other`), `delivery_minutes` and a `note`. `open` and `rain` take orders. The minutes and note are nullable
- `categories`: each category's `name` and number of `dishes`
- `dishes`, each with:
  - `dish_id`, `name`, `description`, `category`, `price`, `available` and `bestseller`
  - `diet`: `veg`, `egg`, `non_veg` or `null` when not known
  - `has_choices`: whether the dish has choices to pick before adding it, or `null` when not known. When it's `null`, call `get_dish_options` before you add the dish
  - `list_price`: the price before the kitchen's discount, or `null` when there's none
  - `subtitle` and `short_description`: Swish's short lines for the dish, or `null` when there are none
  - `stock_note`: for a dish that can't be ordered, Swish's words for when it's back, such as Sold Out; otherwise `null`
  - `image_url`: an `https` link to the dish's photo as Swish lists it, or `null` when Swish lists none. Whether to show it is up to your client. Only dishes in `get_menu` and `search_menu` results and the `dish` from `get_dish_options` have it. Cart, quote and order results don't
  - `labels` and `substitutes`, when Swish gives them. Each substitute has its own `dish_id`, `name`, `price`, `available` and `image_url`
- `discovery`, only when `include_discovery` is `true`. The dishes in its sections have `image_url` too
- `total_matching` and `next_cursor`

**Notes**

- When the kitchen isn't taking orders, the call is refused with `store_not_taking_orders`.
- An unknown `category` is refused with `unknown_category`, and `details` lists the categories the menu has.
- If Swish can't read a collection, the call returns `collection_unavailable`. Ask again without `collection` for the whole menu.

### `search_menu`

Finds dishes by name or description on the menu of the kitchen that delivers to one saved address. It returns them in the same form as `get_menu`, with a `search_scope` that says what was searched.

Takes the same inputs as [`get_menu`](#get_menu), plus:

| Input | Type | Required | Description |
| --- | --- | :---: | --- |
| `query` | string, 2–50 | ✓ | Words to find in dish names and descriptions |

**Notes**

- Search covers menu dishes, not their add-ons. Drinks and extras sold as add-ons don't appear. To see a chosen dish's add-ons, call `get_dish_options` for that dish.
- Search matches descriptions too, so results can include dishes that only mention the word. Search for each item by name with a small `limit`, and check the names.

### `get_dish_options`

Gives one dish's details, variants and add-ons at the kitchen that delivers to a saved address. It never changes a cart.

| Input | Type | Required | Description |
| --- | --- | :---: | --- |
| `address_id` | string, 1–64 | ✓ | A saved address id |
| `dish_id` | string, 1–64 | ✓ | A dish id, as `get_menu` or `search_menu` gives it |
| `prompt_for_choices` | boolean | | Omitted or `false`: just reads the choices. `true`: asks the customer to choose, for a dish they've picked. Default `false` |

**Returns**

- `dish`: its `dish_id`, `name`, `price`, `available`, `image_url` (as in [`get_menu`](#get_menu)) and any `labels`
- `details`: the information Swish lists, such as nutrition, with its disclaimer. `allergen_note` says when Swish hasn't listed allergen information, and is `null` otherwise. `nutrition_basis` says what the listed nutrition is per, and is `null` when Swish lists no nutrition
- `groups`: each with a `group_id`, `kind` (`variant` or `add_on`), `selector` (`radio` for one option, `checkbox` for several, `stepper` for a quantity of each), `name`, selection bounds (`min`, `max`) and `options`, each with an `option_id`, `name`, `price_added`, `available`, `is_default` and `max_quantity` (how many of an add-on can be chosen, `null` for a variant). An add-on's own choices are in its `variant_groups`, in the same shape
- after the customer accepts choices: `selected_options` and `choices_confirmed: true`. An empty `selected_options` means the customer accepted no extras

**Notes**

- Use `prompt_for_choices: true` only for a dish the customer has chosen whose choices still need confirming. Then show the choices and let the customer pick. Where your client supports forms, Swish asks in a form: see [Forms](#forms).
- A dish with no choices returns no groups.
- If allergen information isn't listed, that doesn't mean the dish is free of allergens. Say so to the customer.

## Cart

The cart belongs to the assistant connection's customer and is separate from the cart in the Swish app. There's one cart for each delivery kitchen. It's kept for 24 hours after the last change. See [How ordering works](how-ordering-works.md#the-cart).

### `get_cart`

Gives the cart priced by Swish for the kitchen that delivers to one saved address. Nothing is ordered.

| Input | Type | Required | Description |
| --- | --- | :---: | --- |
| `address_id` | string, 1–64 | ✓ | A saved address id |

**Returns**

- `empty`, and the delivery `address` (`address_id`, `label`, `address`)
- `kitchen`: its `state`, `delivery_minutes` and a `note`
- `lines`: each with `dish_id`, `name`, `quantity`, `unit_price`, `list_price` and the chosen `options`
- `free_items`, and anything Swish couldn't serve as asked (`not_served`, `choices_not_served`, and `removed_combos`: the names of combos Swish took out of the cart)
- `bill`: `item_total`, `item_discount`, `subtotal`, `delivery_fee`, `packaging_fee`, `taxes`, `to_pay`, and `delivery_short_by` and `free_delivery_above` when Swish gives them
- `coupon` and `coupons`: details of any offer, when Swish gives them
- `delivery_eligibility`, which explains the delivery-fee hints
- `swish_money_available`: whether Swish Money can pay for this cart

### `update_cart`

Sets the quantity of one or more lines in the cart for the kitchen delivering to `address_id`, then returns the whole cart priced by Swish, as `get_cart` does. A line is a dish with one set of choices. Nothing is ordered.

| Input | Type | Required | Description |
| --- | --- | :---: | --- |
| `address_id` | string, 1–64 | ✓ | A saved address id |
| `changes` | array, 1–10 | ✓ | The lines to set |
| `changes[].dish_id` | string, 1–64 | ✓ | A dish id |
| `changes[].quantity` | integer, 0–3 | ✓ | How many of this line the cart should hold. `0` removes the line |
| `changes[].options` | array, ≤ 20 | | The customer's choices: `group_id`, `option_id`, an optional add-on `quantity` (1–10) and the add-on's nested `variants`. Default `[]` |
| `changes[].choices_confirmed` | boolean | | Required for a new line of a dish with choices: `true` once the customer has confirmed them, including defaults or no extras |

**Returns** the priced cart, as [`get_cart`](#get_cart). The first time a dish is added to the cart, the result can also have `pairings`: the dish's add-ons that the customer didn't pick, by `dish_id`, in `groups` (`group_id`, `name` and `options`, each with `option_id`, `name`, `price_added` and `available`).

**Notes**

- Offer `pairings` to the customer once, and add one only if they ask for it.
- Setting a quantity is idempotent: sending the same change twice leaves the same cart.
- A cart holds at most 3 of a dish (`quantity_limit`) and 20 lines (`too_many_lines`).
- Adding a dish with choices without `choices_confirmed: true` returns `choices_required`, or a [form](#forms) for the choices, and the cart doesn't change. Set it only after the customer has confirmed their choices.
- Changing the quantity of a line already in the cart, or removing it, needs no new confirmation.

### `clear_cart`

Empties the cart for the kitchen delivering to `address_id`. The lines can't be brought back. Nothing is ordered.

| Input | Type | Required | Description |
| --- | --- | :---: | --- |
| `address_id` | string, 1–64 | | A saved address id. Without it, clears the only cart the customer has. If there are carts for more than one delivery area, it's required (`cart_address_required`) |

**Returns** `empty: true`.

**Notes** Ask the customer before you clear a cart.

## Orders

### `get_quote`

Gives the final bill for the cart, for one saved address and a payment method, priced by Swish as it's charged. Nothing is ordered.

| Input | Type | Required | Description |
| --- | --- | :---: | --- |
| `address_id` | string, 1–64 | ✓ | A saved address id |
| `payment_method` | enum | ✓ | `swish_money`, `cash_on_delivery` or `upi`. See the payment notes |

**Returns** a `quote_id` and `expires_at` (10 minutes), the `payment_method`, the `address`, `kitchen.delivery_minutes`, `currency`, the `lines`, `free_items`, `delivery_eligibility`, the `bill`, the `coupon`, and `swish_money` for every method: the `balance` and how much of it this order uses (`used`, `0` when it uses none).

**Payment notes**

- A method that can't be used for the order returns `payment_method_not_available`. Offer another method, and don't suggest adding money.
- Offer `swish_money` only when the latest `get_cart` or `update_cart` result has `swish_money_available: true`. The balance must cover the whole bill. If it doesn't, the call returns `swish_money_not_enough`, with the amount short and an `add_money_url` that opens Swish Money in the Swish app.
- Call `get_quote` only after the customer has reviewed the cart and chosen how to pay. See [How ordering works](how-ordering-works.md#paying).

### `place_order`

Places the order for a quote from `get_quote`, if nothing has changed since. If anything has, nothing is ordered and the new bill is returned.

| Input | Type | Required | Description |
| --- | --- | :---: | --- |
| `quote_id` | string, 22 characters | ✓ | A `quote_id`, as `get_quote` gives it |

**Returns** `order_id`, `status`, `to_pay` and `currency`. `order_id` is Swish's opaque reference for the order. It can be `null` while Swish hasn't given one yet: then call `get_order_status` without an `order_id` to follow the order. `pay_url` and `expires_at` are set only when the order is `awaiting_payment`; otherwise they're `null`. Apps that Swish has enabled it for also get `upi_intent` beside `pay_url`: a `upi://pay` link that opens the customer's UPI app for the same payment, until `expires_at`. For other apps, and for any other status, the field is left out.

**Notes**

- **Swish Money:** the bill is paid from the balance as the order is placed.
- **Cash on delivery:** the customer pays at the door. If Swish doesn't offer cash for the order, nothing is placed (`cash_not_available`).
- **Waiting for payment:** if the result has the status `awaiting_payment`, the order is waiting for the customer to pay, and payment has not yet been confirmed. Show the customer the `pay_url` from the result, a Swish payment page that works until `expires_at` (on a phone, you can open `upi_intent` instead if your app gets it), then follow the order with `get_order_status`. Swish places the order once it records the payment. Don't tell the customer the order is paid or placed until `get_order_status` shows it.
- **Idempotent per quote.** Calling it again with the same `quote_id` returns the same order instead of placing a second one for that quote. A new quote can place a new order.
- **Customer agreement.** Get the customer's agreement before you call. The server's check that the quote is still valid and unchanged doesn't replace that agreement.
- Refusals include `quote_changed` (with what changed and the new bill), `quote_expired`, `order_in_progress`, `payment_pending`, `order_being_placed`, `order_unresolved`, `dish_unavailable` and `order_not_placed`. See [Errors and limits](errors-and-limits.md#checkout).
- After an uncertain result, such as a timeout, `swish_unavailable`, `internal_error` or the status `checking`, call `get_order_status` before anything else. Don't get a new quote until you know the outcome. See [Retrying safely](errors-and-limits.md#retrying-safely).

### `get_order_status`

Gives the state of an order. While it's in progress, the result includes the status text the Swish app shows, with the minutes left.

| Input | Type | Required | Description |
| --- | --- | :---: | --- |
| `order_id` | string, 1–64 | | An `order_id`, as `place_order` or `get_order_status` gives it. Without it: the customer's current order. That's an order placed through an assistant that's still being settled, or else their order in progress, wherever it was placed, including the Swish app |

**Returns**

- `order_id`: Swish's opaque reference for the order, or `null` while Swish hasn't given one or when there's no order
- `status`: one of `confirming`, `checking`, `awaiting_payment`, `placed`, `in_progress`, `delivered`, `not_placed`, `cancelled`, `failed`, `not_delivered`, `other` or `none`. For `other`, show Swish's own words
- Swish's own words for the state: `title_prefix`, `title` and `subtitle`, and a tracking `notice`, labelled `reward`, `delay` or `other`. Each can be `null`
- `minutes_left`, `to_pay` and `item_count`, each nullable
- `tracking_url`: not used yet, always `null`
- `pay_url` and `expires_at`: while the order is `awaiting_payment`, the Swish payment page and when it expires; otherwise `null`
- `upi_intent`: as in [`place_order`](#place_order). Only beside a `pay_url`, and only for apps Swish has enabled it for; otherwise left out
- `message`: plain words on whether anything was charged, or where to get help. It's `null` for states that Swish's own words already describe

**Notes** `awaiting_payment` means the order is waiting for the customer to pay at `pay_url`; it's placed once Swish records the payment. If the link expires first, the status can change to `checking`. `checking` means the outcome isn't known yet. Don't place another order for the same attempt. See [Retrying safely](errors-and-limits.md#retrying-safely).

### `get_past_orders`

Lists the customer's past orders and their dishes, newest first.

| Input | Type | Required | Description |
| --- | --- | :---: | --- |
| `limit` | integer, 1–20 | | How many orders to return. Default 5 |
| `cursor` | string, ≤ 500 | | `next_cursor` from the previous page |

**Returns** `currency`, `next_cursor` and `orders`, each with:

- `placed_at` and `to_pay`, each nullable
- `status` and `item_count`
- `lines`, each with the dish `name`, `quantity`, `choices` and `dish_id`, which is `null` when Swish doesn't give one

**Notes** A past order's dishes, prices and choices may no longer be available. To order them again, find each dish on the current menu and build a new cart.

## Cancelling an order

Cancel only when the customer asks to. Only an order placed through the assistant that's still waiting for its UPI payment can be cancelled here. An order that's been placed or paid, by any payment method, has to be cancelled in the Swish app: `cancel_order` returns `order_not_cancellable`, and its message tells the customer to open the order in the app and tap Help.

### `cancel_order`

Cancels an order placed through this assistant that's still `awaiting_payment`, so Swish doesn't place it and its payment link stops working.

| Input | Type | Required | Description |
| --- | --- | :---: | --- |
| `order_id` | string, 1–64 | | An `order_id`, as `place_order` or `get_order_status` gives it. Without it: the latest order placed through this assistant, never one placed in the Swish app |

**Returns**

- `order_id`: Swish's reference for the order, or `null` while Swish hasn't given one
- `status`: `cancelled`, or `not_placed` when the order had already ended without being placed
- `to_pay` and `currency`: the order's bill
- `message`: plain words for the customer on what happened, and what Swish does with a payment that still goes through. Show it as it is

**Notes**

- **Only at the customer's request.** It's marked destructive. Call it only after the customer has asked to cancel.
- **Placed or paid orders.** These return `order_not_cancellable` with `details.reason` set to `placed`. Show the message, which sends the customer to Help in the Swish app. An order number that isn't an unpaid order placed through this assistant, such as an order placed in the app, returns `order_not_found` with the same direction.
- **Idempotent per order.** Calling it again for the same order gives the order's current state and cancels nothing more. When you retry, pass the same `order_id`, so the call can't apply to a newer order.
- **Unclear results.** After a timeout, `swish_unavailable`, `internal_error` or `cancel_unconfirmed`, don't tell the customer the order is cancelled, and tell them not to pay its link yet. See [Retrying safely](errors-and-limits.md#retrying-safely).
- Refusals include `order_not_cancellable`, `order_not_found` and `cancel_unconfirmed`. See [Cancellation](errors-and-limits.md#cancellation).
