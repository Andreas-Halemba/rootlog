# Personal bearer tokens for remote MCP authentication

## Status
Accepted

## Context
Rootlog needs to attribute remote MCP calls to individual verified Rootlog Accounts before direct company OIDC integration is available. MCP clients commonly support an `Authorization` header, and Rootlog must allow a user to revoke access without affecting other clients or users.

## Decision
Remote MCP clients authenticate using a personal Rootlog MCP Token in the `Authorization: Bearer <token>` request header.

A token belongs to exactly one verified Rootlog Account. Rootlog displays the secret only once at creation and stores only a secure hash plus non-secret metadata: a user-chosen name, creation time, last-used time, and revocation time. Tokens do not expire automatically. A caller may create, inspect metadata for, and revoke only their own tokens; Administrators may revoke tokens as needed. Revoked tokens are rejected immediately.

Rootlog records the token identity and available AI Host metadata as call provenance, but never logs the raw bearer token. MCP tools authorize each request using the Caller and Team scope; a valid token alone does not bypass resource-level authorization.

## Consequences
- Initial MCP setup is portable across clients that support bearer authentication.
- Users must treat tokens as passwords: never commit, paste into shared chats, or share them.
- Token rotation is voluntary and implemented by creating a replacement token and revoking the old one.
- Rootlog can later add OAuth/OIDC without changing the domain-level concept of a Caller or the resource authorization rules.
