# Quill admin

Self-hosted admin for Quill. The pages are `@quillsql/admin`: dashboards at `/`, virtual tables at `/virtual-tables`, and the report builder at `/report-builder`. The browser posts to `/api/quill` on this app. That route asks the Quill metadata server which SQL to run, then runs it against your Snowflake warehouse.

`/api/quill` turns on `adminEnabled` and, when the request names no tenant, queries with `QUILL_ALL_TENANTS`. That is the internal admin. A customer-facing app should pass the signed-in user's tenants and set `adminEnabled` from your own authorization.

## Requirements

- Node.js 24.14.1 or newer, and npm 11.11.0 or newer
- The Quill metadata server at `http://localhost:8080`. `app/api/quill/route.ts` sends every metadata request there.
- A Snowflake warehouse

## Setup

```bash
cp example.env .env
npm install
npm run dev
```

The app listens on [http://localhost:3001](http://localhost:3001). `.env` is gitignored.

### `QUILL_PRIVATE_KEY`

Private key of an **organization token**. The query route sends it as the bearer to the metadata server.

An organization token is issued for the organization and has no environment of its own. It authorizes every environment in that organization, which is what the sidebar environment switcher needs when it loads a different environment.

Two ways to get one:

- Run `quill login` and approve the device code in the browser. The approval page shows the private key for 15 minutes. That key is organization-scoped.
- In Quill, open an environment and choose **Authentication tokens → Organization tokens → Create**. Copy the private key before closing the dialog. It is not shown again.

A token under **Public keys** is client-scoped. It authorizes that environment and its sandboxes. Requests for another environment are rejected, so the switcher fails with one of those keys.

### `QUILL_PUBLIC_KEY`

The id of the environment this admin opens. On the `quill login` approval page, that id is the public key printed beside the organization token. In the admin UI it is **General → Public key** on the environment.

To open at the organization, use the organization id instead (**Authentication tokens → Organization tokens → Copy organization ID**). The metadata server resolves that id to the organization's environments.

The public key in the token-created dialog is the token's Ed25519 key. It verifies client tokens. `QUILL_PUBLIC_KEY` is the environment id or the organization id.

### `DATABASE_URL`

Snowflake URL, parsed as account, username, password, database, and warehouse:

```
snowflake://user:password@account/database/warehouse
```

`account` is the Snowflake account hostname. Percent-encode any reserved characters in the username or password. `/api/quill` passes this string to the Snowflake adapter in `@quillsql/node`.
