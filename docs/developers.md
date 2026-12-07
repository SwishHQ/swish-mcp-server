# Build with the Swish MCP server

You can build an app or AI assistant that orders from Swish for its users. We review every app before it can sign customers in.

**[Apply for developer access](https://mcp.justswish.in/developers)**

To connect an assistant that already works with Swish, see [Connect your assistant](connect.md) instead.

## What you can build

The server is hosted at `https://mcp.justswish.in/mcp`. There's nothing to install and no API key. Each customer signs in with their own Swish account, and every tool call acts only for that customer.

With the [tools](tools.md), your app can help a customer pick or add a delivery address, browse and search the menu of the kitchen that serves it, choose a dish's options, build a cart priced by Swish, get the final bill, place the order, track it, and cancel it while it's still waiting for UPI payment.

Your app can't do anything without a signed-in customer, can't see other customers' data, and can't move money except to pay for the customer's own order.

## How access works

The [application](https://mcp.justswish.in/developers) asks about you and your app, the exact [callback URLs](#callback-urls) your app receives the sign-in result at, and what your app will do with Swish. We review each application and reply to the email address you give. If we approve your app, we email you its Client ID, along with any instructions.

Each customer then signs in on Swish's own page, which shows your app's name, with their Swish phone number and a one-time code. Your app never sees the code.

## What your app needs

Your app is an OAuth public client that follows the [MCP authorization specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization). [Authentication](authentication.md) covers the flow and endpoints.

- **The Client ID we email you.** Send it as `client_id`. There's no dynamic client registration.
- **Authorization code flow with PKCE.** Use `S256`. There's no client secret: the token endpoint only accepts public clients.
- **The resource indicator.** Send `resource=https://mcp.justswish.in/mcp` when you authorize and when you request tokens.
- **Rotating refresh tokens.** Store the new refresh token from every refresh. If a refresh fails with `invalid_grant`, send the customer through sign-in again.

### Callback URLs

Callback URLs are matched exactly, as whole strings.

- Use `https://` on a public domain name.
- Don't use wildcards or a `#` fragment.
- Local and loopback callbacks, such as `http://localhost:8080/callback`, and custom URL schemes, such as `myapp://`, can't be approved.
- In every authorization request, send a `redirect_uri` that exactly matches one of your approved callback URLs.

## Your first calls

Once a customer has signed in, call `https://mcp.justswish.in/mcp` over Streamable HTTP with `Authorization: Bearer <access_token>`. Use an [MCP SDK](https://modelcontextprotocol.io/docs/sdk) that supports authorization; it takes care of the protocol version, `initialize` and the token challenge.

Start with calls that only read, so you can test the connection without changing anything.

1. List the tools and their schemas. Build against what `tools/list` returns, since it's the source of truth.

   ```json
   {"jsonrpc": "2.0", "id": 1, "method": "tools/list"}
   ```

2. List the customer's saved addresses:

   ```json
   {
     "jsonrpc": "2.0",
     "id": 2,
     "method": "tools/call",
     "params": {"name": "list_addresses", "arguments": {"limit": 5}}
   }
   ```

3. Read the first page of the menu for one of those addresses, using an `address_id` from the previous result:

   ```json
   {
     "jsonrpc": "2.0",
     "id": 3,
     "method": "tools/call",
     "params": {
       "name": "get_menu",
       "arguments": {"address_id": "<address_id>", "veg_only": true, "limit": 5}
     }
   }
   ```

A successful result has `structuredContent` that matches the tool's `outputSchema`. A refused call has `isError: true`: Swish's own refusals carry a JSON error code, and arguments that don't match the input schema get a plain-text message. See [Errors and limits](errors-and-limits.md#error-format), and [Tool call examples](tool-call-examples.md) for complete replies.

## Your responsibilities

- **Get the customer's agreement before every order.** Show the final items, the bill from `get_quote` and the delivery address. Call `place_order` only after the customer agrees to pay with the method shown. Use the tool annotations to drive your approval prompts.
- **Ask again if anything changes.** When `place_order` returns `quote_changed`, show the new bill and get the customer's agreement again.
- **Cancel only when the customer asks.** `cancel_order` only cancels an unpaid UPI order placed through your app. For a placed or paid order, show Swish's message, which tells the customer to cancel it in the Swish app. See [Cancelling an order](tools.md#cancelling-an-order).
- **Never retry a write blindly.** `add_address`, `place_order` and `cancel_order` can take effect even when the result is unclear. Check with `list_addresses` or `get_order_status` before you try again. See [Retrying safely](errors-and-limits.md#retrying-safely).
- **Use Swish's prices.** Show the prices and totals the tools return. Don't calculate or change them.
- **Show dishes as Swish lists them.** Use `image_url` for pictures, and show no picture when it's `null`.
- **Let the customer answer forms.** If your client supports MCP forms, show Swish's forms to the customer and send back only their answer. See [Forms](tools.md#forms).
- **Protect the customer's tokens.** Store them securely, use them only for the customer who signed in, and stop using a connection when the customer disconnects your app.
- **Respect usage limits.** When a tool returns `too_many_requests`, wait `details.retry_after_seconds` before trying again.

## Reference

- [Authentication](authentication.md): the OAuth flow, discovery endpoints and tokens
- [Tools reference](tools.md): each tool's inputs, results and annotations
- [Tool call examples](tool-call-examples.md): example arguments and results for every tool
- [Errors and limits](errors-and-limits.md): error codes, retries and usage limits
- [Changelog](../CHANGELOG.md)
- Questions about developer access: [support@justswish.in](mailto:support@justswish.in)
