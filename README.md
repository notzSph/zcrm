# zCRM

![Version](https://img.shields.io/badge/version-0.5.0b-blue)
![Frontend](https://img.shields.io/badge/frontend-Next.js-black)
![Backend](https://img.shields.io/badge/backend-FastAPI-009688)
![Database](https://img.shields.io/badge/database-PostgreSQL-336791)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

**Release:** `v0.5.0b` — internal beta freeze.

A lean CRM for tracking outbound opportunities, their pipeline status, and follow-ups.

## Stack

- Next.js + SCSS (`apps/web`)
- FastAPI (`apps/api`)
- PostgreSQL

## Run locally

1. Create the environment file:

   ```bash
   cp infra/.env.example infra/.env
   ```

2. Generate a password hash for the first user:

   ```bash
   cd apps/api
   python -m app.scripts.hash_password
   ```

3. Put the resulting hash in `infra/.env` as `ADMIN_PASSWORD_HASH`. Set a long
   random `JAYZOO_API_KEY` too.

4. Start the stack:

   ```bash
   docker compose -f infra/docker-compose.yml up --build -d
   ```

5. Open <http://localhost:3200>.

The API is bound to `127.0.0.1:8200`; the web app is bound to
`127.0.0.1:3200` so an Nginx reverse proxy can expose it safely.

## API automation

Use `X-API-Key: <JAYZOO_API_KEY>` for agent automation. Browser requests use
the secure session created at login.

Useful endpoints:

- `GET /api/v1/leads`
- `POST /api/v1/leads`
- `PATCH /api/v1/leads/{lead_id}`
- `POST /api/v1/leads/{lead_id}/reminders`
- `GET /api/v1/reminders?bucket=overdue|today|upcoming`

Agent operations use `X-API-Key` and `X-Business-ID`:

- `GET /api/v1/agent/capabilities`
- `POST /api/v1/agent/session` — exchange the unrestricted `JAYZOO_API_KEY` for a short-lived owner session; send the returned token as `Cookie: zcrm_session=...` when calling session-only routes
- `PUT /api/v1/agent/leads` — upsert by `external_ref`
- `PATCH /api/v1/agent/leads/{lead_id}/status`
- `POST /api/v1/agent/leads/{lead_id}/interactions` — deduplicates by `external_ref`
- `POST /api/v1/agent/leads/{lead_id}/reminders` — deduplicates by `external_ref`
- `POST /api/v1/leads/{lead_id}/attachments` — multipart upload, also supports agent headers

See [`docs/agent-workflow.md`](docs/agent-workflow.md) for the Discord-to-CRM operating
playbook and retry-safe `external_ref` convention.

Agent reminder creation can target a workspace member's calendar by adding
`X-Calendar-User-Email: member@zcrm.example`; the API validates membership, stores the
reminder owner, and uses that user's CalDAV profile. Credentials never leave the API.

## Backend structure

The API follows the same layered layout as zTrading:

- `apps/api/app/core` – database and settings
- `apps/api/app/api/v1` – auth, business context, and CRM routes
- `apps/api/app/models` and `apps/api/app/schemas` – public model/schema packages
- `apps/api/migrations` – Alembic revisions

Docker applies migrations before starting the API. For an existing database created by
the pre-Alembic build, back it up and stamp or reconcile its schema before deploying;
the initial revision is intended for a fresh database.

The current deployable basic CRM includes SMTP password-reset delivery, a PostgreSQL
integration smoke test, and explicit backup/restore scripts.

### Operations

Create a database backup from the Docker host:

```bash
./scripts/backup-db.sh /var/backups/zcrm
```

Restore only after stopping application traffic and confirming the target backup:

```bash
CONFIRM_RESTORE=yes ./scripts/restore-db.sh /var/backups/zcrm/zcrm-YYYYMMDDTHHMMSSZ.dump
```

Run the PostgreSQL smoke test against an already migrated integration database:

```bash
cd apps/api
RUN_POSTGRES_TESTS=1 DATABASE_URL='postgresql+psycopg://...' pytest -q
```

Password reset delivery uses SMTP. Set `PUBLIC_APP_URL`, `SMTP_HOST`,
`SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_FROM`, and `SMTP_STARTTLS`
in `infra/.env`. Reset responses never expose tokens; links are sent by email.

CalDAV reminder sync is disabled by default. To sync zCRM reminders to an iCloud
calendar, set `CALDAV_ENABLED=true`, then fill in `CALDAV_USERNAME`,
`CALDAV_APP_PASSWORD`, and `CALDAV_CALENDAR_NAME` in `infra/.env`. The app-specific
password is generated from Apple Account settings; do not use the normal Apple
Account password. Creating or updating a reminder writes a timed event, and
deleting a reminder removes its synced event.

After restarting the stack, verify discovery with `GET /api/calendar/caldav`
while logged in. A successful response includes the discovered calendar URL.
# Lead evidence retrieval configuration

The API exposes authenticated, read-only `GET /api/v1/leads/{lead_id}/evidence`
and `GET /api/v1/leads/{lead_id}/briefing` routes. Both check lead access in
zCRM and request evidence from zRAG with a server-derived business and lead
scope. The briefing adds live CRM fields and uses LangChain's structured
output with no tools or write access. It returns citations selected only from
the retrieved zRAG chunks; model-generated citation IDs are checked against
that set.

Configure these API environment variables to enable it:

- `Z_RAG_API_URL`: private base URL of the zRAG API.
- `Z_RAG_API_TOKEN`: the zRAG API token.
- `Z_RAG_SCOPE_SECRET`: the shared scope-signing secret. It must match the
  secret mounted in zRAG at `Z_RAG_SCOPE_SECRET_FILE`.
- `Z_RAG_CRM_COLLECTION`: collection slug containing CRM evidence, default
  `crm`.

To enable model briefings, set `OPENAI_API_KEY` and optionally `OPENAI_MODEL`
in the API's `infra/.env`. Compose passes these variables only to the API
container. Without a key, evidence retrieval still works and the briefing route
returns `503`. Calling the briefing route sends the current lead fields and its
scoped retrieved evidence to the configured model provider. Do not use this
integration with records whose handling policy forbids that transfer.

The sync worker uses its own `infra/zrag-worker.env` file. Create it from
`infra/zrag-worker.env.example`; keep the writer token there so the CRM API
container never receives it. The CRM API writes interaction changes to a
transactional outbox. A separate `sync-worker` retries zRAG upserts and deletion
tombstones. To index existing
interactions after deployment, run:

```bash
sudo docker compose -f infra/docker-compose.yml run --rm sync-worker \
  python -m app.integrations.zrag_worker --backfill --once
```

New and edited interaction records sync automatically. Lead and business
deletions enqueue tombstones.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
