# Swish MCP Server

Order from [Swish](https://justswish.in) without leaving your AI assistant: ask what's on the menu, build a cart, check the bill and place the order.

## Connect

Add this URL to your assistant as a custom connector (some assistants call it an MCP server):

```text
https://mcp.justswish.in/mcp
```

Then sign in with the phone number on your Swish account. Swish texts you a code, you enter it on Swish's sign-in page, and you're connected. There's no API key or config file.

Swish works with [Claude](docs/connect.md#claude), [Claude Code](docs/connect.md#claude-code) and [ChatGPT](docs/connect.md#chatgpt). [Grok](docs/connect.md#grok), [Grok Bot](docs/connect.md#grok-bot) and [Cursor cloud agents](docs/connect.md#cursor-cloud-agents) are still in testing, and Cursor's desktop app can't connect.

To check that everything works, ask:

```text
List my saved Swish addresses.
```

## Things to ask

```text
What's on the Swish menu near home?
Show me vegetarian dishes under ₹200 that can be delivered to my office.
Add two masala chai and a paneer roll to my cart, then show me the bill.
Where's my order?
```

There are more in [Example prompts](docs/example-prompts.md).

## What it can change on your account

Most tools only read: your saved addresses, the menu, your cart and bill, your past orders and an order's status. These tools change something:

| Tool | What it does |
| --- | --- |
| `place_order` | **Places an order and pays for it.** With Swish Money, the bill is charged to your Swish Money balance as the order is placed. With cash on delivery, you pay at the door. With UPI, you get a link to a Swish payment page, and the order goes ahead once you pay there. Placing an order also cancels any unpaid order you started in the Swish app. |
| `cancel_order` | **Cancels a UPI order you haven't paid for yet.** To cancel an order that's been placed or paid, open it in the Swish app and tap Help. |
| `update_cart`, `clear_cart` | **Adds, changes or deletes dishes in the assistant's cart**, or empties it. This cart is separate from the one in the Swish app. |
| `add_address` | **Saves a new delivery address** to your Swish account. |

The connector doesn't send messages, publish anything, delete your saved addresses or orders, or change who can access your Swish account.

When you're ready to order, the assistant shows you the cart, the bill and the delivery address, then asks how you'd like to pay. **Your answer places the order**, so check everything first. You can pay with Swish Money, UPI or cash on delivery, depending on the order.

[How ordering works](docs/how-ordering-works.md) has the details, and [Privacy and safety](docs/privacy-and-safety.md) explains what Swish receives from your assistant.

## Build on Swish

You can build an app or assistant that orders from Swish for its users. Each customer signs in with their own Swish account, and we review every app before it can sign anyone in. Read the [developer guide](docs/developers.md), then [apply for access](https://mcp.justswish.in/developers).

Reference:

- [Tools](docs/tools.md) and [example calls](docs/tool-call-examples.md)
- [Errors and limits](docs/errors-and-limits.md)
- [Authentication](docs/authentication.md)
- [Changelog](CHANGELOG.md)

## Help and feedback

- **Orders, payments and your Swish account:** Help in the Swish app, or [support@justswish.in](mailto:support@justswish.in).
- **Problems with the connector:** see [troubleshooting](docs/connect.md#troubleshooting) and the [FAQ](docs/faq.md), then [open an issue](https://github.com/SwishHQ/swish-mcp-server/issues/new/choose). Issues are public, so leave out personal details.
- **Security vulnerabilities:** follow the [security policy](SECURITY.md) instead of opening an issue.

[Privacy policy](https://justswish.in/privacy-policy) · [Terms of service](https://justswish.in/terms-of-service)
