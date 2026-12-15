# Quill admin

Self-hosted admin for Quill. The pages are `@quillsql/admin`: dashboards at `/`, virtual tables at `/virtual-tables`, and the report builder at `/report-builder`. The browser posts to `/api/quill` on this app. That route asks the Quill metadata server which SQL to run, then runs it against your PostgreSQL database.

`/api/quill` turns on `adminEnabled` and, when the request names no tenant, queries with `QUILL_ALL_TENANTS`. That is the internal admin. A customer-facing app should pass the signed-in user's tenants and set `adminEnabled` from your own authorization.

## Requirements

- Node.js 24.14.1 or newer, and npm 11.11.0 or newer
- A PostgreSQL database. To query Snowflake instead, or another engine, change the adapter in `app/api/quill/route.ts`. [Switching to Snowflake](#switching-to-snowflake) and [Database engines](#database-engines) cover that.

## Dependencies

`npm install` installs the app, `pg`, and `snowflake-sdk`. `app/api/quill/route.ts` imports the PostgreSQL adapter and passes `DATABASE_URL` to it:

```ts
import { postgres } from '@quillsql/node/postgres';

const quill = new Quill({
  privateKey,
  adapter: postgres(databaseConnectionString),
});
```

### Switching to Snowflake

`snowflake-sdk` is already installed, so there is nothing else to add. In `app/api/quill/route.ts`, replace the PostgreSQL import and the adapter call:

```ts
import { snowflake } from '@quillsql/node/snowflake';

const quill = new Quill({
  privateKey,
  adapter: snowflake(databaseConnectionString),
});
```

Set `DATABASE_URL` to a Snowflake URL:

```
snowflake://user:password@account/database/warehouse
```

`account` is the Snowflake account hostname. Percent-encode any reserved characters in the username or password. The same `databaseConnectionString` is passed through; only the adapter and the URL change.

For another engine, install that engine's package, replace the import, and call the new function with `databaseConnectionString` in the same place.

### Database engines

| Engine | Install | Adapter |
| --- | --- | --- |
| PostgreSQL | already installed (`pg`) | `import { postgres } from '@quillsql/node/postgres'` |
| Redshift | already installed (`pg`) | `import { redshift } from '@quillsql/node/redshift'` |
| Snowflake | already installed (`snowflake-sdk`) | `import { snowflake } from '@quillsql/node/snowflake'` |
| MySQL | `npm install mysql2` | `import { mysql } from '@quillsql/node/mysql'` |
| SQL Server | `npm install mssql` | `import { mssql } from '@quillsql/node/mssql'` |
| ClickHouse | `npm install @clickhouse/client` | `import { clickhouse } from '@quillsql/node/clickhouse'` |
| Databricks | `npm install @databricks/sql` | `import { databricks } from '@quillsql/node/databricks'` |
| BigQuery | `npm install @google-cloud/bigquery` | `import { bigquery } from '@quillsql/node/bigquery'` |

Each function takes `DATABASE_URL`. PostgreSQL is what this app uses. PostgreSQL and Redshift both use the `pg` package. Snowflake uses the `snowflake-sdk` package that `npm install` already added.

| Engine | `DATABASE_URL` |
| --- | --- |
| PostgreSQL | `postgresql://user:password@host:5432/database` |
| Redshift | `redshift://user:password@host:5439/database` |
| Snowflake | `snowflake://user:password@account/database/warehouse` |
| MySQL | `mysql://user:password@host:3306/database` |
| SQL Server | `mssql://user:password@host:1433/database` |
| ClickHouse | `http://user:password@host:8123` |
| Databricks | `https://:token@host/sql/1.0/warehouses/<id>?catalog=<catalog>` |
| BigQuery | `<dataset>{<service-account-json>}` |

Percent-encode any reserved characters in the username, password, or token. `account` in a Snowflake URL is the account hostname. In a Databricks URL the password is the access token and the path is the warehouse HTTP path. A BigQuery value is the dataset name immediately followed by the service account JSON.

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

PostgreSQL URL. `/api/quill` passes this string to `postgres()` from `@quillsql/node/postgres`:

```
postgresql://user:password@host:5432/database
```

Percent-encode any reserved characters in the username or password. For Snowflake, use the URL in [Switching to Snowflake](#switching-to-snowflake) and change the adapter import. `snowflake-sdk` is already installed. For another engine, use that engine's string from [Database engines](#database-engines) and change the adapter import in `app/api/quill/route.ts`.
