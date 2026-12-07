# FAQ

For setup problems, see [Troubleshooting](connect.md#troubleshooting).

## About the connector

### What is the Swish MCP server?

It lets AI assistants order from Swish for you. MCP, the [Model Context Protocol](https://modelcontextprotocol.io), is an open standard that lets assistants connect to other services. Once Swish is connected, you can ask your assistant to find food, build a cart, place an order and track it.

### Which assistants can I use?

Claude (web, desktop and mobile), Claude Code and ChatGPT. Grok, Grok Bot and Cursor cloud agents are still in testing. See [Connect your assistant](connect.md).

### Can I use Cursor, VS Code or another MCP client?

Cursor's cloud agents can connect while we test them; see [Cursor cloud agents](connect.md#cursor-cloud-agents). Cursor's desktop app, VS Code and other apps that sign in through your own computer can't connect.

### Why does the sign-in page say Cursor when I'm connecting Grok Bot?

That's how Grok Bot shows up on Swish's sign-in page. It's expected when you've just started connecting Grok Bot or a Cursor cloud agent yourself. If you haven't, close the page without entering a code.

### Is Swish in the Claude or ChatGPT directory?

Not yet. Add it with the server URL, `https://mcp.justswish.in/mcp`. See [Connect your assistant](connect.md).

### Does it cost anything?

No. You only pay for what you order. Your assistant's plan may limit features such as custom connectors.

### Can I build an app on it?

Yes. Read [Build with Swish](developers.md), then [apply for developer access](https://mcp.justswish.in/developers). We review every app before it can sign customers in.

## Your account

### Do I need a Swish account?

Yes. If you don't have one, sign up in the Swish app first, then connect.

### Does the assistant see my sign-in code?

No. You enter the code on Swish's own page. Never type it into the chat.

### Does Swish see my conversations?

No. Swish only gets the requests your assistant makes, such as a dish search or a cart change, though those can include details from what you said. See [Privacy and safety](privacy-and-safety.md).

### How do I disconnect?

In your assistant's settings. See [Disconnect](connect.md#disconnect).

## Ordering

### Where does Swish deliver?

To the areas around Swish's kitchens. Ask the assistant to add your address and it'll tell you whether Swish delivers there.

### Are the prices the same as in the Swish app?

Yes. For the same cart and address, the assistant gets the same prices, offers and bill from Swish as the app does.

### Is the assistant's cart the same as my cart in the Swish app?

No. The assistant keeps its own cart, so anything you've added in the app stays there. If you connect more than one assistant, they share a cart.

If you started an order in the app and haven't paid for it, placing an order through the assistant cancels that unpaid order.

### Will the assistant order without asking me?

It shouldn't. The assistant shows you the cart, the bill and the delivery address, then asks how you'd like to pay, and **your answer places the order**. To approve every order separately, see [Control what the assistant can do](connect.md#control-what-the-assistant-can-do).

### How can I pay?

With Swish Money, UPI or cash on delivery, depending on the order. You never enter card, bank or UPI details in the chat. See [Paying](how-ordering-works.md#paying).

### Can the assistant cancel my order?

Only a UPI order you haven't paid for yet. To cancel an order that's been placed or paid, open it in the Swish app and tap Help. See [Cancelling](how-ordering-works.md#cancelling).

### What if I'm not sure an order went through?

Don't order again. Ask the assistant for the order's status. If it's still unclear, contact support through Help in the Swish app or at [support@justswish.in](mailto:support@justswish.in), with the order number if you have one.

### Can I place two orders at once?

No. You can order again once your current order is delivered or cancelled.

### Why does the assistant ask me to confirm a dish's options?

So you get what you meant. Swish asks the assistant to check a dish's options with you before adding it, even if you want the defaults or no extras.

### Is the allergen information reliable?

The assistant shows what Swish lists for each dish. If allergen information isn't listed, that doesn't mean the dish is allergen-free. If you have an allergy, check with Swish before you order.

### Something went wrong with my order. Who do I contact?

Swish support, through Help in the Swish app or at [support@justswish.in](mailto:support@justswish.in). For a problem with the connector itself, [open an issue](https://github.com/SwishHQ/swish-mcp-server/issues/new/choose).
