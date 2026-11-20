# Accounts

## Local sign-in

Users can register with email and password when registration is open. Email verification and password reset need SMTP; without SMTP those steps stay off. Two-factor authentication uses TOTP authenticator apps. Refresh sessions last 30 days by default (`REFRESH_TOKEN_EXPIRE_DAYS`).

## Preferences

Each account sets language, units, timezone, first day of the week, and appearance. Those choices apply after sign-in.

## Admin

Administrators manage users, registration, whether public activity links are allowed, and other server settings. Close registration when the instance should stay invite-only.

## SSO

External OIDC or OAuth2 providers are configured by an admin. Users can link those identities to an existing local account. Mobile handoff for native apps uses the server’s SSO success path when the client requests it.

## API keys

Scoped API keys let other programs write without a browser session. Blood pressure ingest uses the `health:write` scope. Treat keys like passwords; revoke them from the security settings when a device leaves.

## Followers and privacy

Users can follow each other, accept or decline requests, and switch the home feed between personal and followed content. There are no likes or comments.

Activity visibility is private, followers-only, or public within what the admin allows. Field-level hiding on shared views is described under [Activities](activities.md).
