# Authentication

How an MCP client signs a Swish customer in. It's written for developers building a client, and for anyone checking how credentials are handled. To connect an assistant, see [Connect your assistant](connect.md). To build an app, start with [Build with Swish](developers.md).

## Overview

The server follows the [MCP authorization specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization). The MCP server is an OAuth protected resource, and Swish runs its own authorization server on the same host.

| | |
| --- | --- |
| Grant | OAuth 2.1 authorization code, with refresh tokens |
| PKCE | Required, `S256` only |
| Client authentication | Public clients only (`token_endpoint_auth_method: none`) |
| Client ID | The Client ID we email you when we approve your app. [Client ID Metadata Documents](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/) are also supported. There's no dynamic client registration |
| Resource indicator | Required: `resource=https://mcp.justswish.in/mcp` ([RFC 8707](https://www.rfc-editor.org/rfc/rfc8707)) |
| Issuer in the response | `iss` is returned with every authorization response ([RFC 9207](https://www.rfc-editor.org/rfc/rfc9207)) |
| Redirect URIs | Matched exactly against the redirect URIs approved for the client |
| Scopes | None |
| Who signs in | A Swish customer, with their phone number and a one-time code, on Swish's own page. The client never sees the code |

Each access token acts for one Swish customer, so no tool takes a customer ID.

## Endpoints

| Purpose | URL |
| --- | --- |
| MCP endpoint (Streamable HTTP) | `https://mcp.justswish.in/mcp` |
| Protected resource metadata | `https://mcp.justswish.in/.well-known/oauth-protected-resource/mcp` |
| Authorization server metadata | `https://mcp.justswish.in/.well-known/oauth-authorization-server` |
| Authorization endpoint | `https://mcp.justswish.in/authorize` |
| Token endpoint | `https://mcp.justswish.in/token` |

Read the supported grants, PKCE methods and other capabilities from the authorization server metadata rather than hard-coding them.

## The sign-in flow

1. The client calls `/mcp` without a token. The server answers `401`, with a `WWW-Authenticate` header whose `resource_metadata` points to the protected resource metadata.
2. The client reads the protected resource metadata, which names `https://mcp.justswish.in` as the authorization server, and then the authorization server metadata.
3. The client opens `/authorize` in the customer's browser, with its `client_id`, a PKCE `S256` challenge, `state`, its `redirect_uri` and `resource=https://mcp.justswish.in/mcp`. The `client_id` is the Client ID we issued, or the URL of the client's metadata document if it uses one.
4. Swish checks that the client and its `redirect_uri` are approved. The page shows "*Client* wants to connect to your Swish account", and the customer signs in with their phone number and the one-time code Swish sends by SMS.
5. Swish redirects to the client's `redirect_uri` with `code`, `state` and `iss`.
6. The client exchanges the code at `/token`, with its PKCE `code_verifier` and the same `resource`, and gets an access token and a refresh token.
7. The client calls `/mcp` with `Authorization: Bearer <access_token>`.

If the client or its `redirect_uri` isn't approved, Swish shows an error page and doesn't redirect.

## Tokens

- The token endpoint accepts `application/x-www-form-urlencoded` requests for the `authorization_code` and `refresh_token` grants.
- Authorization codes are single-use and short-lived. Exchange them straight away.
- Tokens are opaque. Don't parse them.
- Use `expires_in` from each token response to know when the access token expires, then refresh it. If `/mcp` answers `401`, refresh and try again.
- Refresh tokens rotate. Store the new refresh token from every refresh response and use it next time.
- If a refresh fails with `invalid_grant`, sign the customer in again. This also happens when a connection ends after a long time without use.

## Approved clients

Only clients we've reviewed can sign customers in: the assistants in [Connect your assistant](connect.md), and apps we've approved. The review covers each client's identity and redirect URIs, and the sign-in page shows the client's name as approved.

To get your app reviewed, read [Build with Swish](developers.md) and [apply for developer access](https://mcp.justswish.in/developers).

## Clients that can't connect

- Clients that use a local or loopback callback, such as `http://localhost:<port>/callback`. This includes Cursor's desktop app, and Claude Code's own sign-in for servers added with `claude mcp add --transport http`.
- Clients that use a custom URL scheme, such as `myapp://`.
- Clients that rely on dynamic client registration.
- Clients we haven't reviewed.

A Swish connection can place orders and spend Swish Money, so Swish only sends sign-in results to callbacks we've reviewed.

To use Swish from Claude Code, use the connector you added in Claude. See [Claude Code](connect.md#claude-code).
