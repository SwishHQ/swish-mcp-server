# Connect your assistant

Every assistant uses the same server URL:

```text
https://mcp.justswish.in/mcp
```

You'll need a Swish account and the phone you signed up with, since sign-in uses a code sent by SMS. If you don't have an account yet, sign up in the Swish app first.

Jump to: [Claude](#claude) · [Claude Code](#claude-code) · [ChatGPT](#chatgpt) · [Grok](#grok) · [Cursor cloud agents](#cursor-cloud-agents) · [Grok Bot](#grok-bot) · [Troubleshooting](#troubleshooting)

Assistants move their settings around from time to time. If a step doesn't match what you see, check the [provider's documentation](#provider-documentation).

## Claude

Custom connectors work on Claude's free and paid plans.

1. In Claude on the web or the desktop app, open [**Customize > Connectors**](https://claude.ai/customize/connectors).
2. Select **+ Add**, then **Add custom connector**.
3. Enter `https://mcp.justswish.in/mcp` as the server URL and select **Continue**.
4. Check the name Claude filled in. You can change it to `Swish`.
5. Under **Sign-in method**, leave **OAuth** and **Claude's OAuth client (CIMD)** selected. You don't need your own client ID.
6. Select **Add**, then **Connect**, and [sign in](#signing-in).

On Team and Enterprise plans, an Owner adds Swish once in **Organization settings > Connectors** (**Add**, then **Custom**, then **Web**) with the same settings. Members then find Swish in **Customize > Connectors** and select **Connect**.

Once connected, Swish works in Claude on the web, desktop and mobile. To use it in a chat, select **+** in the message box, then **Connectors**, and turn Swish on.

## Claude Code

Claude Code picks up the Swish connector from your Claude account.

1. Add Swish in Claude and sign in, as described [above](#claude).
2. Sign in to Claude Code with the same Claude account.
3. In an open session, run `/reload-plugins`, or start a new session.
4. Run `/mcp`. Swish appears with your other claude.ai connectors.

You can also add the connector to your claude.ai account from Claude Code with `claude mcp add --web`. See [Claude Code's documentation](#provider-documentation).

Don't add Swish to Claude Code's own configuration with `claude mcp add --transport http` or a `.mcp.json` file. That route can't sign in to Swish.

## ChatGPT

Whether you can add a custom MCP server depends on your ChatGPT plan and, at work, your workspace settings. In a workspace, an admin may need to add Swish for you.

1. In ChatGPT on the web, open [**Plugins**](https://chatgpt.com/plugins).
2. Select **+**, then **Add custom MCP server**.
3. Name it `Swish`, with the description `Order food from Swish`.
4. Under **Connection**, enter `https://mcp.justswish.in/mcp` as the server URL and choose **OAuth** for authentication.
5. Read the warning ChatGPT shows and acknowledge it.
6. Select **Create as a plugin** and review the tools ChatGPT found. Install the plugin if ChatGPT asks.
7. When Swish's sign-in page opens, [sign in](#signing-in).

In a chat, type `@`, pick Swish, and ask for something, for example "What's on the Swish menu near home?"

## Grok

We're still testing Grok. If something doesn't work, [let us know](#troubleshooting).

On Grok Business and Enterprise, a team admin has to add the connector before members can use it.

1. Go to [grok.com/connectors](https://grok.com/connectors).
2. Select **New Connector**, then **Custom**.
3. Enter `https://mcp.justswish.in/mcp` as the MCP server URL.
4. When Swish's sign-in page opens, [sign in](#signing-in).

## Cursor cloud agents

We're still testing Cursor's hosted cloud agents. Cursor's desktop app can't connect. If something doesn't work, [let us know](#troubleshooting).

1. At [cursor.com/agents](https://cursor.com/agents), add Swish as a remote MCP server for cloud agents, with the URL `https://mcp.justswish.in/mcp`. On a team, an admin can add it as a team server instead.
2. When Swish's sign-in page opens, [sign in](#signing-in).

## Grok Bot

We're still testing Grok Bot. If something doesn't work, [let us know](#troubleshooting).

1. In the Grok Bot desktop app, open **Connect apps** from the sidebar.
2. At the bottom, choose **Add a custom connector**.
3. Enter `Swish` as the **Name**, choose **Remote HTTPS** as the **Type**, and enter `https://mcp.justswish.in/mcp` as the **Server URL**. Leave the optional fields empty.
4. Choose **Add plugin**.
5. When Grok Bot asks you to **Authorize** or **Authenticate**, Swish's sign-in page opens. It will say **Cursor**, which is expected for Grok Bot. [Sign in](#signing-in) there.

To use Swish in a task, type `@` and select Swish.

## Signing in

All assistants use the same sign-in page on `mcp.justswish.in`.

1. Check the name at the top, for example **Claude wants to connect to your Swish account**. Grok Bot and Cursor cloud agents both show up as **Cursor**.
2. Enter the 10-digit mobile number on your Swish account and select **Continue**. Swish texts you a 6-digit code.
3. Enter the code and select **Continue**.
4. You're sent back to your assistant, now connected.

If the page names an assistant you didn't just start connecting, close it without entering a code.

Your assistant never sees the code. Don't type it into a chat or share it with anyone.

## Check that it works

Ask for something that doesn't change anything:

```text
List my saved Swish addresses.
```

If you haven't saved any yet, ask the assistant to add one:

```text
Add a Swish delivery address for my home.
```

## Control what the assistant can do

Choosing a payment method places your order. Depending on its settings, your assistant may also ask you to approve the order before it goes through.

In Claude, you can make it always ask. Open [**Customize > Connectors**](https://claude.ai/customize/connectors), select Swish, and under **Tool permissions** set **Place the order** and **Cancel an unpaid order** to **Always ask**. If Claude later offers **Always allow** for either in a chat, don't pick it, because that overrides the setting. If you don't see **Always ask**, choose **Needs approval** and use **Manual** mode in your chats.

ChatGPT, Grok, Grok Bot and Cursor have their own approval settings. See each [provider's documentation](#provider-documentation).

Tools that only read, such as the menu and the cart, are marked read-only, so most assistants run them without asking.

## Disconnect

- **Claude:** in [**Customize > Connectors**](https://claude.ai/customize/connectors), select Swish, then **Disconnect**. To remove the connector entirely, choose **Remove** from the three-dot menu. This also disconnects Claude Code.
- **ChatGPT:** in **Settings > Plugins**, select Swish. Under **Connection** or **Connected accounts**, open the **⋯** menu and select **Disconnect**. Uninstalling the plugin may not disconnect it.
- **Grok:** remove the Swish connector at [grok.com/connectors](https://grok.com/connectors).
- **Cursor cloud agents:** open **Customize**, find Swish, and log out on its cloud row. Signing out on your computer doesn't sign out cloud agents.
- **Grok Bot:** open **Connect apps**, select Swish, and choose **Disconnect**.

If you think someone else is using your Swish account, contact support through Help in the Swish app or at [support@justswish.in](mailto:support@justswish.in).

## Troubleshooting

| What you see | What to do |
| --- | --- |
| **This app cannot connect to Swish** | Swish doesn't work with that app, for example Cursor's desktop app. Use one of the assistants on this page. |
| The page names an assistant you didn't just start connecting | Close the page without entering your code. |
| Swish says ordering through an assistant isn't available for your account | Email [support@justswish.in](mailto:support@justswish.in). |
| No SMS code arrives | Wait a minute, then select **Resend code**. You can ask for only a limited number of codes. |
| **Too many codes have been asked for this number** or **Too many wrong codes** | Wait for the time shown on the page, then try again. |
| **This sign-in has expired** | Start again from your assistant, and finish signing in without a long pause. |
| **Swish is not answering right now** or **Swish did not answer in time** | Try again in a minute. |
| Sign-in doesn't take you back to Grok, Grok Bot or Cursor | These are still in testing. Try again later. In Grok Bot, choose **Reconnect** on Swish. |
| Claude Code doesn't list Swish | Run `/reload-plugins` or start a new session, then run `/mcp` again. Check that Claude Code is signed in to the Claude account where you added Swish. |
| The assistant says Swish doesn't deliver to your address | No Swish kitchen covers it yet. Try another saved address. |
| The assistant says the kitchen is closed, paused or busy | It isn't taking orders right now. Try again later. |
| The assistant asks you to sign in again | Your connection has ended, for example after a long time without use. Connect again. |
| Swish tools don't show up in the chat | Check that Swish is turned on for the conversation. In Claude, select **+**, then **Connectors**. In ChatGPT and Grok Bot, type `@` and select Swish. |

Still stuck? [Open an issue](https://github.com/SwishHQ/swish-mcp-server/issues/new/choose) or email [support@justswish.in](mailto:support@justswish.in) with the assistant you used and what you saw. Issues are public, so leave out personal details such as your phone number, address and order numbers.

## Provider documentation

| Assistant | Documentation |
| --- | --- |
| Claude | [Get started with custom connectors using remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp), and tool permissions in [Get started with Claude Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) |
| Claude Code | [Use MCP servers from claude.ai](https://code.claude.com/docs/en/mcp#use-mcp-servers-from-claude-ai) |
| ChatGPT | [Connecting custom MCP servers in ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) |
| Grok | [Connectors](https://docs.grok.com/grok/connectors) |
| Cursor cloud agents | [Model Context Protocol (MCP)](https://docs.grok.com/build/agents-window/mcp). Cursor's documentation has moved to docs.grok.com |
| Grok Bot | [Use the computer and apps](https://docs.grok.com/grok-bot/computer-and-apps) and [MCP support](https://docs.grok.com/grok-bot/mcp) |
