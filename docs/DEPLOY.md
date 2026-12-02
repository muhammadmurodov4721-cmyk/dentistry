# Deploying a shared demo

This describes putting the system somewhere a second person can open it — a
reviewer, a colleague, the clinic's accountant looking at a screen before
answering an open question. It is **not** a production deployment guide. Going
live for the clinic needs a cut-over date and signed opening balances
(`OPEN_QUESTIONS.md` A6) and a backup and retention policy (D1), neither of
which exists yet.

The demo carries **seeded, fictional data only**. Nothing from the clinic's
workbook goes on a hosted environment: it holds patient-level clinical
records, salary history and the director's personal details, and the hosts
below are shared infrastructure with no agreement covering any of that.

## The layout

| Part | Host | Cost |
| --- | --- | --- |
| Frontend (static bundle) | Cloudflare Pages | Free |
| Backend (FastAPI container) | Railway | ~$2.50/month of usage |
| Postgres | Neon | Free tier |
| Redis | Upstash | Free tier |

Railway can run all four itself, which is fewer accounts and about $5–6 of
usage a month; see *Everything on Railway* at the end. The split exists
because Postgres and the backend are what cost money, and two of the four
parts have usable free tiers elsewhere.

## Order of operations

The frontend and the backend each need to know the other's URL, which is
circular until you break it deliberately:

1. Neon and Upstash — they depend on nothing.
2. Railway backend, then **generate its domain**.
3. Cloudflare Pages, with the backend's domain as a build variable.
4. Return to Railway and set `CORS_ORIGINS` to the Pages domain. Redeploy.

Step 4 is not optional. The browser enforces it, and skipping it produces a
site that loads perfectly and fails every request.

## 1. Neon (Postgres)

Create a project on Postgres 17. From the connection details, take the host,
database, role and password as separate values — `config.py` builds the URL
from parts and does not read a `DATABASE_URL`.

Set `POSTGRES_SSLMODE=require`. Neon accepts TLS only, and leaving the mode
empty means connecting on whichever default the driver happens to apply rather
than one this deployment chose.

Nothing else is needed: the engine already disables the statement cache
(`app/core/db.py`), which is what a pooled endpoint requires.

## 2. Upstash (Redis)

Create a Redis database and copy the `rediss://` URL into `REDIS_URL`. The TLS
scheme works as-is.

Redis is not decoration here. Without it the process falls back to
`InMemoryRateLimiter` (`app/core/rate_limit.py:28`), which counts per process
and therefore is not a limit at all once there is more than one worker — the
module says so itself rather than pretending otherwise.

## 3. Railway (backend)

New project → Deploy from GitHub repo → **Root Directory `backend`**. Railway
finds the Dockerfile and builds its final stage (`runtime`), which is correct.

- **Networking** → Generate Domain. The container listens on Railway's
  injected `PORT`, so no target port needs setting by hand.
- **Pre-Deploy Command**: `alembic upgrade head`. This is the compose stack's
  one-shot `migrate` service in Railway's vocabulary — migrations run before
  the new container takes traffic, not from inside it.
- **Volume** (only if you intend to exercise document upload): mount at
  `/var/lib/erp/documents` and set `DOCUMENT_STORAGE_PATH` to match. The trial
  plan caps a volume at 1 GB. A document's bytes live here and its checksum
  lives in the database, so the two are only meaningful together.

Variables:

| Variable | Value |
| --- | --- |
| `APP_ENV` | `production` |
| `APP_DEBUG` | `false` |
| `LOG_FORMAT` | `json` |
| `SECRET_KEY` | `python3 -c "import secrets; print(secrets.token_urlsafe(64))"` |
| `POSTGRES_HOST` `_PORT` `_DB` `_USER` `_PASSWORD` | from Neon |
| `POSTGRES_SSLMODE` | `require` |
| `REDIS_URL` | from Upstash (`rediss://…`) |
| `CORS_ORIGINS` | the Pages URL, after step 4 |

`validate_for_production` (`app/core/config.py`) refuses to start with a
placeholder secret, a short key or `APP_DEBUG=true`. That is the intended
behaviour, not an obstacle to work around.

One consequence worth knowing: `APP_ENV=production` also turns off `/docs` and
`/openapi.json` (`app/main.py`), deliberately — the schema describes every
financial endpoint. If the point of the demo is for someone to read the API,
run the demo as `development` instead and accept that the secret checks no
longer run.

### Seeding

Once, after the first successful deploy:

```bash
railway run --service <backend-service> python -m app.cli seed-demo
```

It prints sign-in credentials for one fictional account per role.

## 4. Cloudflare Pages (frontend)

Connect the repository. Settings:

- **Root directory**: `frontend`
- **Build command**: `npm run build`
- **Output directory**: `dist`
- **Environment variable**: `VITE_API_BASE_URL=https://<backend>.up.railway.app`

No trailing slash on that URL. `src/lib/api.ts` appends `/api/v1` to it, and a
trailing slash produces `//api/v1`, which some proxies normalise and some do
not. Vite inlines the value at build time, so changing it later means a
rebuild, not a restart.

Node is pinned by `frontend/.node-version`.

`frontend/public/_redirects` and `frontend/public/_headers` are copied into
`dist` by Vite and reproduce what `nginx.conf` does in the container: the SPA
fallback, the four security headers, and the cache policy. Keep them in step
with the nginx config — a header dropped from one and not the other is a
header the deployed site silently stops sending.

One known difference from nginx: `no-store` is declared for `/` and
`/index.html` only. A deep route such as `/patients/<id>` is served through the
rewrite and takes Cloudflare's default HTML caching, which revalidates. The
rule is not layered onto `/*` on purpose — where two rules match one path, a
host may combine the values for a header rather than let the more specific one
win, and `no-store, public, max-age=31536000` is a policy nobody intended.

### Preview deployments and CORS

`CORS_ORIGINS` is an exact list (`config.py`), and Pages gives every commit its
own preview hostname. Those previews will fail CORS. Use the production URL, or
add the stable branch alias `https://<branch>.<project>.pages.dev` to the list.

## Everything on Railway instead

Four services in one project, same repo, different root directories: `backend`,
`frontend`, plus Postgres and Redis from Railway's templates. Two differences
from the above:

- The frontend service serves nginx on port 80, so set the target port
  explicitly in its networking settings — nginx does not read `PORT`.
- Pass the API URL as a **build argument**, `VITE_API_BASE_URL`, not a runtime
  variable. The frontend Dockerfile declares the `ARG`; a runtime variable
  arrives long after the value has been baked into the bundle.

Point `POSTGRES_HOST` at `${{Postgres.RAILWAY_PRIVATE_DOMAIN}}` so database
traffic stays on the private network and off the egress meter, and leave
`POSTGRES_SSLMODE` empty — a private network link is not a public proxy.

## Before you share the link

- Seeded data only. See the note at the top of this file.
- A fresh `SECRET_KEY` per environment. Never the development one.
- `vite.config.ts` builds with `sourcemap: true`, so a public static host
  serves readable source to anyone who opens devtools. Harmless for a demo
  with fictional data; turn it off before this is in front of the clinic.
- Railway's trial is one-time: $5 of credit, 30 days, whichever ends first.
