# Security policy

If you think you've found a security vulnerability in the Swish MCP server, please report it to us privately.

## Reporting

Email [support@justswish.in](mailto:support@justswish.in) with "Security vulnerability" in the subject. Don't open a public issue, pull request or discussion about it.

Please include:

- what the vulnerability is and what an attacker could do with it
- the steps to reproduce it, with the requests and responses involved
- the assistant or client you used, if any

Leave out other people's personal data, and any tokens or codes that still work.

## Scope

In scope:

- the MCP endpoint, `https://mcp.justswish.in/mcp`
- sign-in: the sign-in pages, `/authorize`, `/token` and the OAuth metadata endpoints
- any other page on `mcp.justswish.in`
- the tools described in this repository's documentation

Out of scope:

- the Swish app and other Swish websites (contact [support@justswish.in](mailto:support@justswish.in))
- the AI assistants themselves, such as Claude or ChatGPT (report those to their providers)
- denial of service and load testing
- social engineering of Swish staff or customers

## Testing rules

- Use only your own Swish account.
- Don't access, change or delete anyone else's data.
- Don't place orders you don't intend to receive and pay for.
- Don't run automated scans or load tests against the live service.
- Stop and report as soon as you find a vulnerability.

## After you report

We'll review your report and may contact you with questions. Please give us reasonable time to fix the issue before you share it with anyone else.
