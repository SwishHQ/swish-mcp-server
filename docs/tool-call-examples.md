# Tool call examples

Example arguments and results for each Swish tool, in the order an app uses them, with the forms some tools ask for and the errors they return. Read them with the [Tools reference](tools.md) and [Errors and limits](errors-and-limits.md).

All values on this page are made up and won't work if you send them. Build against the schemas from `tools/list`, and don't rely on the exact wording of messages.

- [Reading a reply](#reading-a-reply)
- [Addresses](#addresses)
- [Menu](#menu)
- [Choosing a dish's options](#choosing-a-dishs-options)
- [Cart](#cart)
- [Ordering and paying](#ordering-and-paying)
- [Past orders](#past-orders)
- [Cancelling](#cancelling)
- [Errors](#errors)

## Reading a reply

Here's one call in full, under protocol revision 2026-07-28. The rest of this page shows only the `arguments` of each `tools/call` and the `structuredContent` of its result, and leaves out the `_meta` that your MCP SDK adds to every request.

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "list_addresses",
    "arguments": {"limit": 2},
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {"name": "example-app", "version": "1.0.0"},
      "io.modelcontextprotocol/clientCapabilities": {"elicitation": {"form": {}}}
    }
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "result": {
    "resultType": "complete",
    "content": [
      {
        "type": "text",
        "text": "{\"addresses\":[{\"address_id\":\"a_7f3k2m9q\",\"label\":\"Home\",\"address\":\"Flat 4B, Example Residency, 12 Example Street, Sample Nagar\",\"city\":\"Bengaluru\",\"pincode\":\"560000\",\"valid\":true},{\"address_id\":\"a_8p4n1x6r\",\"label\":\"Office\",\"address\":\"Floor 3, Example Towers, 40 Sample Road\",\"city\":null,\"pincode\":null,\"valid\":true}],\"total\":3,\"next_cursor\":\"c_example_page2\"}"
      }
    ],
    "structuredContent": {
      "addresses": [
        {
          "address_id": "a_7f3k2m9q",
          "label": "Home",
          "address": "Flat 4B, Example Residency, 12 Example Street, Sample Nagar",
          "city": "Bengaluru",
          "pincode": "560000",
          "valid": true
        },
        {
          "address_id": "a_8p4n1x6r",
          "label": "Office",
          "address": "Floor 3, Example Towers, 40 Sample Road",
          "city": null,
          "pincode": null,
          "valid": true
        }
      ],
      "total": 3,
      "next_cursor": "c_example_page2"
    }
  }
}
```

- `structuredContent` matches the tool's `outputSchema`. Read your data from it.
- `content` holds one text block with the same JSON as a string, for clients that don't read `structuredContent`. Don't parse both.
- `_meta` carries the protocol version, your client's name and version, and the capabilities your client declares for this request. Declare `elicitation` only if your client can show forms. Your SDK fills it in. It never goes in `arguments`, which accept only the tool's own fields.
- `resultType` is `"complete"` for a finished call, or `"input_required"` when a tool asks for a form. See [Choosing a dish's options](#choosing-a-dishs-options).
- Earlier protocol revisions, which start with `initialize`, have neither these `_meta` keys nor `resultType`.

A call that Swish refuses has `isError: true`, no `structuredContent`, and one text block holding the error as JSON:

```json
{
  "jsonrpc": "2.0",
  "id": 9,
  "result": {
    "resultType": "complete",
    "isError": true,
    "content": [
      {
        "type": "text",
        "text": "{\"error\":\"address_not_found\",\"message\":\"That is not one of the customer’s saved addresses. list_addresses gives their ids.\"}"
      }
    ]
  }
}
```

Parse the text and branch on `error`. If the text isn't JSON, it's usually an input validation message. See [Errors](#errors) for what to do.

## Addresses

### `list_addresses`

The first page is in [Reading a reply](#reading-a-reply). For the next page, pass `next_cursor` back as `cursor`.

Arguments:

```json
{"limit": 2, "cursor": "c_example_page2"}
```

Result:

```json
{
  "addresses": [
    {
      "address_id": "a_2d6h8j0v",
      "label": "Parents",
      "address": "House 7, Sample Colony, Example Main Road",
      "city": "Bengaluru",
      "pincode": "560000",
      "valid": true
    }
  ],
  "total": 3,
  "next_cursor": null
}
```

`next_cursor` is `null` on the last page.

### `search_places`

Arguments:

```json
{"query": "Example Residency, 12 Example Street, Sample Nagar"}
```

Result:

```json
{
  "places": [
    {
      "place_id": "pl_Ex4mpleRes1dency",
      "name": "Example Residency",
      "address": "12 Example Street, Sample Nagar, Bengaluru"
    },
    {
      "place_id": "pl_Ex4mpleTowers02",
      "name": "Example Towers",
      "address": "40 Sample Road, Sample Nagar, Bengaluru"
    }
  ]
}
```

Let the customer pick the right place before you save it.

### `add_address`

Arguments:

```json
{
  "place_id": "pl_Ex4mpleRes1dency",
  "label": "Home",
  "details": "Flat 4B, 2nd floor, opposite the sample park"
}
```

Result:

```json
{
  "address": {
    "address_id": "a_9c2e5t1w",
    "label": "Home",
    "address": "Flat 4B, 2nd floor, opposite the sample park, Example Residency, 12 Example Street, Sample Nagar, Bengaluru",
    "city": "Bengaluru",
    "pincode": "560000",
    "valid": true
  },
  "kitchen": {
    "taking_orders": true,
    "delivery_minutes": 30,
    "note": null
  }
}
```

Each call saves a new address. If the result is unclear, check `list_addresses` before you call again.

## Menu

### `get_menu`

Arguments:

```json
{"address_id": "a_7f3k2m9q", "category": "Rolls", "limit": 2}
```

Result:

```json
{
  "kitchen": {"state": "open", "delivery_minutes": 25, "note": null},
  "currency": "INR",
  "categories": [
    {"name": "Rolls", "dishes": 12},
    {"name": "Beverages", "dishes": 9}
  ],
  "dishes": [
    {
      "dish_id": "d_41027",
      "name": "Paneer Tikka Roll",
      "description": "Grilled paneer with onions and mint chutney in a soft wrap.",
      "category": "Rolls",
      "diet": "veg",
      "price": 149,
      "list_price": 169,
      "available": true,
      "has_choices": true,
      "subtitle": "Serves 1",
      "short_description": "Grilled paneer wrap",
      "bestseller": true,
      "labels": ["New"],
      "stock_note": null,
      "image_url": "https://images.example.com/dishes/paneer-tikka-roll.jpg"
    },
    {
      "dish_id": "d_41033",
      "name": "Egg Roll",
      "description": "Egg and onions in a flaky paratha.",
      "category": "Rolls",
      "diet": "egg",
      "price": 119,
      "list_price": null,
      "available": false,
      "has_choices": null,
      "subtitle": null,
      "short_description": null,
      "bestseller": false,
      "substitutes": [
        {
          "dish_id": "d_41027",
          "name": "Paneer Tikka Roll",
          "price": 149,
          "available": true,
          "image_url": "https://images.example.com/dishes/paneer-tikka-roll.jpg"
        }
      ],
      "stock_note": "Sold Out",
      "image_url": null
    }
  ],
  "total_matching": 12,
  "next_cursor": "c_example_menu2"
}
```

- `image_url` is an `https` link to the dish's photo as Swish lists it, or `null` when there's none. When it's `null`, show the dish without a picture. Whether to load and show images is up to your client.
- `has_choices: null` means it isn't known whether the dish has choices. Call `get_dish_options` before you add it.
- `labels` and `substitutes` appear only when Swish gives them.

### `search_menu`

Arguments:

```json
{"address_id": "a_7f3k2m9q", "query": "masala chai", "limit": 1}
```

Result:

```json
{
  "search_scope": "Menu dishes only. Dish add-ons, including beverages, are not searched. get_dish_options with prompt_for_choices: false lists a chosen dish’s current add-ons without opening a choices form.",
  "kitchen": {"state": "open", "delivery_minutes": 25, "note": null},
  "currency": "INR",
  "categories": [
    {"name": "Rolls", "dishes": 12},
    {"name": "Beverages", "dishes": 9}
  ],
  "dishes": [
    {
      "dish_id": "d_52001",
      "name": "Masala Chai",
      "description": "Tea brewed with milk, ginger and cardamom.",
      "category": "Beverages",
      "diet": "veg",
      "price": 49,
      "list_price": null,
      "available": true,
      "has_choices": false,
      "subtitle": "250 mL",
      "short_description": null,
      "bestseller": false,
      "stock_note": null,
      "image_url": "https://images.example.com/dishes/masala-chai.jpg"
    }
  ],
  "total_matching": 1,
  "next_cursor": null
}
```

### `get_dish_options`

Without `prompt_for_choices`, it reads the dish's choices silently. Nothing is confirmed and no cart changes.

Arguments:

```json
{"address_id": "a_7f3k2m9q", "dish_id": "d_41027"}
```

Result:

```json
{
  "details": [
    {"name": "Information", "text": "Energy 410 kcal, Protein 18 g"},
    {"name": "Disclaimer", "text": "Values are per serve and approximate."}
  ],
  "allergen_note": "Swish has not listed allergen information for this dish.",
  "nutrition_basis": {
    "status": "stated",
    "statements": [
      {"detail": "Disclaimer", "basis": "per_serve"}
    ],
    "note": "The nutrition values are as Swish lists them, on the basis its note states. Give them as listed, without converting them."
  },
  "dish": {
    "dish_id": "d_41027",
    "name": "Paneer Tikka Roll",
    "price": 149,
    "available": true,
    "image_url": "https://images.example.com/dishes/paneer-tikka-roll.jpg",
    "labels": ["New"]
  },
  "currency": "INR",
  "groups": [
    {
      "group_id": "g_201",
      "kind": "variant",
      "selector": "radio",
      "name": "Size",
      "min": 1,
      "max": 1,
      "options": [
        {"option_id": "o_2011", "name": "Regular", "price_added": 0, "available": true, "is_default": true, "max_quantity": null},
        {"option_id": "o_2012", "name": "Large", "price_added": 40, "available": true, "is_default": false, "max_quantity": null}
      ]
    },
    {
      "group_id": "g_301",
      "kind": "add_on",
      "selector": "checkbox",
      "name": "Add a drink",
      "min": 0,
      "max": 2,
      "options": [
        {
          "option_id": "o_3011",
          "name": "Cold Coffee",
          "price_added": 89,
          "available": true,
          "is_default": false,
          "max_quantity": 1,
          "variant_groups": [
            {
              "group_id": "g_401",
              "kind": "variant",
              "selector": "radio",
              "name": "Sweetness",
              "min": 1,
              "max": 1,
              "options": [
                {"option_id": "o_4011", "name": "Regular", "price_added": 0, "available": true, "is_default": true, "max_quantity": null},
                {"option_id": "o_4012", "name": "Less sugar", "price_added": 0, "available": true, "is_default": false, "max_quantity": null}
              ]
            }
          ]
        },
        {"option_id": "o_3012", "name": "Masala Chai", "price_added": 49, "available": true, "is_default": false, "max_quantity": 1}
      ]
    },
    {
      "group_id": "g_302",
      "kind": "add_on",
      "selector": "stepper",
      "name": "Extra dips",
      "min": 0,
      "max": 1,
      "options": [
        {"option_id": "o_3021", "name": "Mint Mayo", "price_added": 15, "available": true, "is_default": false, "max_quantity": 3}
      ]
    }
  ]
}
```

- A group's `selector` is how it's chosen: `radio` takes one option, `checkbox` takes several, and `stepper` takes a quantity of each option, up to its `max_quantity`.
- An add-on's own choices, such as the Cold Coffee's sweetness, are in its `variant_groups`, with the same shape as a group.
- `allergen_note` isn't `null` here, so Swish hasn't listed allergen information. That doesn't mean the dish has no allergens.

## Choosing a dish's options

The customer confirms a dish's choices before you add it. If your client can show forms, Swish can ask for them in a form. Otherwise, ask in the chat.

### In a form

Swish asks for a form only when the request declares form elicitation in its client capabilities, under protocol revision 2026-07-28. Then `get_dish_options` with `prompt_for_choices: true`, and `update_cart` for a dish whose choices aren't confirmed yet, can return an input-required result instead of a finished one. The MCP specification describes this in [Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation) and [Multi round-trip requests](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr).

`get_dish_options` arguments:

```json
{"address_id": "a_7f3k2m9q", "dish_id": "d_41027", "prompt_for_choices": true}
```

The response's `result`:

```json
{
  "resultType": "input_required",
  "inputRequests": {
    "dish_choices": {
      "method": "elicitation/create",
      "params": {
        "mode": "form",
        "message": "Choose the options for Paneer Tikka Roll.",
        "requestedSchema": {
          "type": "object",
          "properties": {
            "choice_0": {
              "type": "string",
              "title": "Size",
              "oneOf": [
                {"const": "option_0", "title": "Regular"},
                {"const": "option_1", "title": "Large (+₹40)"}
              ],
              "default": "option_0"
            },
            "choice_1": {"type": "boolean", "title": "Add a drink: Cold Coffee (+₹89)", "default": false},
            "choice_2": {"type": "boolean", "title": "Add a drink: Masala Chai (+₹49)", "default": false},
            "choice_3": {
              "type": "string",
              "title": "Cold Coffee / Sweetness",
              "description": "Applies only when Cold Coffee is selected.",
              "oneOf": [
                {"const": "none", "title": "Not adding Cold Coffee"},
                {"const": "option_0", "title": "Regular"},
                {"const": "option_1", "title": "Less sugar"}
              ],
              "default": "option_0"
            },
            "choice_4": {"type": "integer", "title": "Extra dips: Mint Mayo (+₹15)", "minimum": 0, "maximum": 3, "default": 0}
          },
          "required": ["choice_0"]
        }
      }
    }
  },
  "requestState": "example-opaque-state-1"
}
```

This isn't a finished result: it has no `content` or `structuredContent` yet. Show the form to the customer as your client shows `elicitation/create` requests. Build it from `requestedSchema`. The field names are opaque, so don't map them to groups yourself.

When the customer submits, send the same tool call again: the same `name` and `arguments`, a new JSON-RPC `id`, the `requestState` exactly as you got it, and the answer in `inputResponses` under the same key. `requestState` and `inputResponses` go in `params`, not in `arguments`.

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 12,
  "method": "tools/call",
  "params": {
    "name": "get_dish_options",
    "arguments": {"address_id": "a_7f3k2m9q", "dish_id": "d_41027", "prompt_for_choices": true},
    "inputResponses": {
      "dish_choices": {
        "action": "accept",
        "content": {"choice_0": "option_1", "choice_1": true, "choice_2": false, "choice_3": "option_1", "choice_4": 1}
      }
    },
    "requestState": "example-opaque-state-1"
  }
}
```

The finished result is the whole [`get_dish_options`](#get_dish_options) result shown above, with two more fields:

```json
{
  "choices_confirmed": true,
  "selected_options": [
    {"group_id": "g_201", "option_id": "o_2012"},
    {"group_id": "g_301", "option_id": "o_3011", "variants": [{"group_id": "g_401", "option_id": "o_4012"}]},
    {"group_id": "g_302", "option_id": "o_3021", "quantity": 1}
  ]
}
```

Nothing is added to the cart yet. Pass `selected_options` to `update_cart` as the line's `options`, with `choices_confirmed: true`. An empty `selected_options` means the customer accepted no extras.

`update_cart` asks in the same way when you add a dish with choices without `choices_confirmed: true`. Answer its form and send the same `update_cart` call again. Its finished result is the priced cart.

- If the customer declines or dismisses the form (`"action": "decline"` or `"cancel"`), the call returns [`choice_cancelled`](#errors) and changes nothing.
- A form answers only the call that asked for it. If it has expired, or the arguments differ, the call returns `invalid_options`. Ask for the choices again.
- Never fill in or submit a form for the customer. Swish's forms only ask for dish choices, never for a one-time code, a password or payment details.

### In the chat

Without forms, `get_dish_options` returns the groups and no form, even with `prompt_for_choices: true`. Show the customer the choices, then call `update_cart` with their picks and `choices_confirmed: true`, as in [`update_cart`](#update_cart). Don't confirm choices the customer hasn't seen.

Adding a dish with choices without `choices_confirmed: true` returns `choices_required`, and the cart doesn't change:

```json
{
  "error": "choices_required",
  "message": "This dish has customization to review before adding it. get_dish_options lists the choices. Confirm the customer’s choices, including defaults or no extras, then send choices_confirmed: true.",
  "details": {"dish_id": "d_41027", "change_index": 0}
}
```

## Cart

### `get_cart`

An empty cart:

Arguments:

```json
{"address_id": "a_7f3k2m9q"}
```

Result:

```json
{
  "empty": true,
  "address": {
    "address_id": "a_7f3k2m9q",
    "label": "Home",
    "address": "Flat 4B, Example Residency, 12 Example Street, Sample Nagar"
  },
  "kitchen": {"state": "open", "delivery_minutes": 25, "note": null},
  "currency": "INR",
  "lines": [],
  "free_items": [],
  "not_served": [],
  "choices_not_served": [],
  "removed_combos": [],
  "delivery_eligibility": null,
  "bill": null,
  "coupon": {
    "applied": false,
    "note": "Coupons are checked once the cart has dishes.",
    "code": null,
    "title": null,
    "discount": 0,
    "reward_balance_used": 0,
    "offer": null
  },
  "coupons": [],
  "swish_money_available": false
}
```

### `update_cart`

Adds the roll with the choices confirmed above, and two masala chai, which have no choices. Each add-on's own picks go in its `variants`, and a stepper add-on's count in its `quantity`.

Arguments:

```json
{
  "address_id": "a_7f3k2m9q",
  "changes": [
    {
      "dish_id": "d_41027",
      "quantity": 1,
      "options": [
        {"group_id": "g_201", "option_id": "o_2012"},
        {"group_id": "g_301", "option_id": "o_3011", "variants": [{"group_id": "g_401", "option_id": "o_4012"}]},
        {"group_id": "g_302", "option_id": "o_3021", "quantity": 1}
      ],
      "choices_confirmed": true
    },
    {"dish_id": "d_52001", "quantity": 2}
  ]
}
```

Result:

```json
{
  "empty": false,
  "address": {
    "address_id": "a_7f3k2m9q",
    "label": "Home",
    "address": "Flat 4B, Example Residency, 12 Example Street, Sample Nagar"
  },
  "kitchen": {"state": "open", "delivery_minutes": 25, "note": null},
  "currency": "INR",
  "lines": [
    {
      "dish_id": "d_41027",
      "name": "Paneer Tikka Roll",
      "quantity": 1,
      "unit_price": 189,
      "list_price": 209,
      "options": [
        {"group_id": "g_201", "option_id": "o_2012", "name": "Large", "quantity": 1, "unit_price": null},
        {
          "group_id": "g_301",
          "option_id": "o_3011",
          "name": "Cold Coffee",
          "quantity": 1,
          "unit_price": 89,
          "variants": [{"group_id": "g_401", "option_id": "o_4012", "name": "Less sugar"}]
        },
        {"group_id": "g_302", "option_id": "o_3021", "name": "Mint Mayo", "quantity": 1, "unit_price": 15}
      ]
    },
    {
      "dish_id": "d_52001",
      "name": "Masala Chai",
      "quantity": 2,
      "unit_price": 49,
      "list_price": null,
      "options": []
    }
  ],
  "free_items": [],
  "not_served": [],
  "choices_not_served": [],
  "removed_combos": [],
  "delivery_eligibility": {
    "basis": "after_item_coupon_and_reward_discounts",
    "cart_changes_require_repricing": true,
    "note": "Free-delivery hints describe the current cart after discounts, not a guaranteed menu-price amount to add. Coupon and reward discounts can change with the cart; the updated bill confirms the actual delivery fee."
  },
  "bill": {
    "item_total": 411,
    "item_discount": 20,
    "subtotal": 391,
    "delivery_fee": 0,
    "delivery_short_by": null,
    "free_delivery_above": 199,
    "packaging_fee": 10,
    "taxes": 19.55,
    "to_pay": 420.55
  },
  "coupon": {
    "applied": false,
    "note": "No coupon lowers this bill yet. Coupons that do not apply yet say why in coupons.",
    "code": null,
    "title": null,
    "discount": 0,
    "reward_balance_used": 0,
    "offer": null
  },
  "coupons": [],
  "pairings": [
    {
      "dish_id": "d_41027",
      "groups": [
        {
          "group_id": "g_301",
          "name": "Add a drink",
          "options": [
            {"option_id": "o_3012", "name": "Masala Chai", "price_added": 49, "available": true}
          ]
        }
      ]
    }
  ],
  "swish_money_available": false
}
```

- Show the bill as Swish gives it. Don't add up lines or work out totals yourself. Cart and bill results don't include dish images.
- `pairings` lists the roll's add-ons that the customer didn't pick. The chai has none. Pairings come only the first time a dish is added to the cart. Offer them once, and add one only if the customer asks.

### `clear_cart`

Use it instead of ordering, when the customer wants to start again. It isn't a step before `get_quote`.

Arguments:

```json
{"address_id": "a_7f3k2m9q"}
```

Result:

```json
{"empty": true}
```

Ask the customer before you clear a cart.

## Ordering and paying

These examples pay by UPI. A method that can't be used for the order returns `payment_method_not_available`.

### `get_quote`

Arguments:

```json
{"address_id": "a_7f3k2m9q", "payment_method": "upi"}
```

Result:

```json
{
  "quote_id": "qt_ExampleQuote0000001",
  "expires_at": "2026-12-07T13:15:00.000Z",
  "payment_method": "upi",
  "address": {
    "address_id": "a_7f3k2m9q",
    "label": "Home",
    "address": "Flat 4B, Example Residency, 12 Example Street, Sample Nagar"
  },
  "kitchen": {"delivery_minutes": 25},
  "currency": "INR",
  "lines": [
    {
      "dish_id": "d_41027",
      "name": "Paneer Tikka Roll",
      "quantity": 1,
      "unit_price": 189,
      "list_price": 209,
      "options": [
        {"group_id": "g_201", "option_id": "o_2012", "name": "Large", "quantity": 1, "unit_price": null},
        {
          "group_id": "g_301",
          "option_id": "o_3011",
          "name": "Cold Coffee",
          "quantity": 1,
          "unit_price": 89,
          "variants": [{"group_id": "g_401", "option_id": "o_4012", "name": "Less sugar"}]
        },
        {"group_id": "g_302", "option_id": "o_3021", "name": "Mint Mayo", "quantity": 1, "unit_price": 15}
      ]
    },
    {"dish_id": "d_52001", "name": "Masala Chai", "quantity": 2, "unit_price": 49, "list_price": null, "options": []}
  ],
  "free_items": [],
  "delivery_eligibility": {
    "basis": "after_item_coupon_and_reward_discounts",
    "cart_changes_require_repricing": true,
    "note": "Free-delivery hints describe the current cart after discounts, not a guaranteed menu-price amount to add. Coupon and reward discounts can change with the cart; the updated bill confirms the actual delivery fee."
  },
  "bill": {
    "item_total": 411,
    "item_discount": 20,
    "subtotal": 391,
    "delivery_fee": 0,
    "delivery_short_by": null,
    "free_delivery_above": 199,
    "packaging_fee": 10,
    "taxes": 19.55,
    "to_pay": 420.55
  },
  "swish_money": {"balance": 0, "used": 0},
  "coupon": {
    "applied": false,
    "note": "No coupon lowers this bill yet. Coupons that do not apply yet say why in coupons.",
    "code": null,
    "title": null,
    "discount": 0,
    "reward_balance_used": 0,
    "offer": null
  }
}
```

Show the customer the items, this bill and the delivery address, and get their agreement before you place the order.

### `place_order`

Arguments:

```json
{"quote_id": "qt_ExampleQuote0000001"}
```

Result for a UPI order:

```json
{
  "order_id": "EX10427",
  "status": "awaiting_payment",
  "to_pay": 420.55,
  "currency": "INR",
  "pay_url": "https://pay.example.com/swish/EX10427",
  "expires_at": "2026-12-07T13:20:00.000Z",
  "upi_intent": "upi://pay?pa=example@upi&pn=Swish&am=420.55&cu=INR&tr=EX10427"
}
```

- `awaiting_payment` means the order is waiting for the customer to pay, and Swish hasn't confirmed a payment. The order is placed only once Swish records the payment. Give the customer `pay_url`, which works until `expires_at`, then follow the order with `get_order_status`. Don't tell the customer the order is paid or placed until `get_order_status` shows it.
- `upi_intent` is a `upi://pay` link for the same payment. On a phone, opening it starts the customer's UPI app. Only apps Swish has enabled it for get it, and only beside `pay_url`; otherwise it's left out.
- For Swish Money and cash on delivery, `pay_url` and `expires_at` are `null`, and there's no `upi_intent`.
- Calling `place_order` again with the same `quote_id` returns this same order. After a timeout or an unclear result, call `get_order_status` before anything else. See [Retrying safely](errors-and-limits.md#retrying-safely).

### `get_order_status`

Arguments:

```json
{"order_id": "EX10427"}
```

Result while the order waits for payment:

```json
{
  "order_id": "EX10427",
  "status": "awaiting_payment",
  "title_prefix": null,
  "title": null,
  "subtitle": null,
  "notice": null,
  "minutes_left": null,
  "to_pay": 420.55,
  "item_count": 3,
  "tracking_url": null,
  "message": "Waiting for the customer to pay by UPI. Nothing has been charged yet. If they no longer want it, cancel_order cancels it.",
  "pay_url": "https://pay.example.com/swish/EX10427",
  "expires_at": "2026-12-07T13:20:00.000Z",
  "upi_intent": "upi://pay?pa=example@upi&pn=Swish&am=420.55&cu=INR&tr=EX10427"
}
```

Result once Swish has recorded the payment and the kitchen is working on the order:

```json
{
  "order_id": "EX10427",
  "status": "in_progress",
  "title_prefix": "Arriving in",
  "title": "18 mins",
  "subtitle": "Your order is being prepared",
  "notice": null,
  "minutes_left": 18,
  "to_pay": 420.55,
  "item_count": 3,
  "tracking_url": null,
  "message": null,
  "pay_url": null,
  "expires_at": null
}
```

`title_prefix`, `title` and `subtitle` are Swish's own words, as the Swish app shows them. Show them as they are. If `status` is `checking`, the outcome isn't known yet: don't place another order, and ask again later.

## Past orders

### `get_past_orders`

Arguments:

```json
{"limit": 1}
```

Result:

```json
{
  "currency": "INR",
  "orders": [
    {
      "placed_at": "2026-11-30T08:12:00.000Z",
      "status": "delivered",
      "to_pay": 238,
      "item_count": 2,
      "lines": [
        {"name": "Paneer Tikka Roll", "quantity": 1, "dish_id": "d_41027", "choices": ["Regular"]},
        {"name": "Seasonal Lemonade", "quantity": 1, "dish_id": null, "choices": []}
      ]
    }
  ],
  "next_cursor": "c_example_orders2"
}
```

A past order's dishes may no longer be on the menu, and a line's `dish_id` can be `null`. To order the same dishes again, find each one on the current menu and build a new cart.

## Cancelling

Only an order placed through your app that's still `awaiting_payment` can be cancelled, and only when the customer asks. See [Cancelling an order](tools.md#cancelling-an-order).

### An unpaid order

`cancel_order` arguments:

```json
{"order_id": "EX10427"}
```

Result:

```json
{
  "order_id": "EX10427",
  "status": "cancelled",
  "to_pay": 420.55,
  "currency": "INR",
  "message": "Cancelled before it was paid, so Swish did not place it. If a payment for it still goes through, Swish refunds it automatically."
}
```

### A placed or paid order

A placed or paid order can't be cancelled from the chat. `cancel_order` refuses it, and the message sends the customer to the Swish app:

```json
{
  "error": "order_not_cancellable",
  "message": "This order has been placed, so it cannot be cancelled through the assistant. To cancel it, the customer can open it in the Swish app and tap Help.",
  "details": {"reason": "placed", "order_id": "EX10388"}
}
```

Show the message as it is.

## Errors

The text of a refusal, parsed. See [Error codes](errors-and-limits.md#error-codes) for every code and what to do.

`place_order` while another UPI order of the customer's is still waiting for payment:

```json
{
  "error": "payment_pending",
  "message": "The customer has a UPI payment waiting. They can pay it at the link from place_order until it expires, or wait for it to expire before ordering again.",
  "details": {"order_id": "EX10427"}
}
```

`place_order` after the cart changed since the quote:

```json
{
  "error": "quote_changed",
  "message": "Something changed since the quote (details says what, with the new bill). Nothing was ordered. get_quote gives a new one to show the customer.",
  "details": {"changed": ["cart"]}
}
```

A choices form the customer declined:

```json
{
  "error": "choice_cancelled",
  "message": "Dish choices were cancelled. No change was made by this request."
}
```

Arguments that don't fit the tool's input schema, here an unknown field. The call is refused before the tool runs, and the text is plain language, not JSON:

```json
{
  "resultType": "complete",
  "isError": true,
  "content": [
    {
      "type": "text",
      "text": "Input validation error: Invalid arguments for tool get_menu: (a description of what's wrong)"
    }
  ]
}
```

When the text says the input failed validation, the tool didn't run. Fix the arguments rather than sending the same call again.

Treat any other text you can't parse, and any `error` code your app doesn't know, as a failed call whose outcome you don't know. Show the customer what you can, and don't retry automatically. After `add_address`, `place_order` or `cancel_order`, don't assume nothing happened: follow [Retrying safely](errors-and-limits.md#retrying-safely).
