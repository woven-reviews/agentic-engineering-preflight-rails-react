# Environment Preflight — Ruby on Rails + React

A tiny app on the **same stack** you'll use for the assessment — Ruby 3.4.11 + Rails 8.1.4 +
PostgreSQL 17 backend, React 18 + TypeScript + Vite frontend, all orchestrated with Docker
Compose. It does nothing interesting on purpose: its only job is to confirm your machine can
**build and run the stack** *before* your timer starts, so you don't lose any of your window to
setup.

Run this ahead of time. If it comes up green, you're ready.

## Run it

```bash
docker compose up --build
```

The first run installs the exact Bundler, Bun, and Playwright dependencies used by the
assessment and builds the session-log extractor image. That is the slow part. The dependency
manifests, lockfiles, and dependency-installing Dockerfiles are exact copies of the assessment's,
so those image layers are reused when the real app builds. Subsequent runs are fast.

Then open:

- **Frontend:** <http://localhost:5174> — should show **✅ Stack is up** with `database: ok`.
- **API health:** <http://localhost:3100/api/v1/health> → `{"status":"ok"}`
- **Database check:** <http://localhost:3100/api/v1/health/db> → `{"status":"ok","database":"ok"}`

Seeing the green check means the whole chain works: the frontend ran with Bun and Vite, reached
Rails through the same proxy shape used by the assessment, and Rails applied its migration and
queried PostgreSQL.

Once the green check shows, the page also gives you your pre-flight key,
`WOVEN-PREFLIGHT-GREEN`, and a **Return to Woven to unlock your assessment** button, which opens
<https://scenarios.woventeams.com/preflight/passed?key=WOVEN-PREFLIGHT-GREEN>. If the link doesn't
unlock your assessment, paste the key into your Woven Getting Started page. The key and the
button only appear on a green check.

The `migrate`, `tooling`, `playwright`, and `extractor` services exit with code 0 after doing
their work. They are one-shot services, so seeing them stopped is expected.

## Using podman

Podman works in place of Docker for this preflight and the session-log exports, with nothing
Docker-branded installed. Set it up once:

```sh
brew install podman podman-compose            # Linux: your package manager's podman and podman-compose
podman machine init --cpus 4 --memory 8192    # macOS/Windows; the 2 GB default is too small
podman machine start
```

Run `podman machine start` again after every reboot. Then run the preflight with
`podman-compose` in place of `docker compose`:

```sh
podman-compose up --build
```

Everything else above holds: the same URLs and green check, `API_PORT` and `FRONTEND_PORT`
to move the ports, and `podman-compose down` to tear down. The session-log exports below use
Docker when its engine answers and podman otherwise.

## If it doesn't come up

- **Docker not running** — start Docker Desktop (or `podman machine start`) and retry.
- **Port already in use** (5174, 3100) — stop whatever is using it, or choose other ports:

  ```bash
  API_PORT=3101 FRONTEND_PORT=5175 docker compose up --build
  ```

- **Slow first build** — expected. Bundler, Bun, and the Playwright browser download are the
  long poles; let them finish once.
- **The frontend waits** — it starts only after Rails is healthy, and Rails starts only after
  PostgreSQL is healthy and the migration finishes. Bring up the whole stack together.

- **Windows: a script fails with `bad interpreter`, `$'\r': command not found`, or `no such file
  or directory`.** Your copy was cloned before we fixed line endings, and `git pull` doesn't
  rewrite files you already have. Delete the folder and clone again, or run this from the repo
  root (it discards any local changes):

  ```bash
  git rm -r --cached -q .
  git reset --hard
  ```

Tear down with `docker compose down`. Leave the images in place — keeping them cached is the
point.

## What's inside

Almost nothing, deliberately.

- `backend/` — one Rails API with a `pings` table, one migration, and health endpoints.
- `frontend/` — one React page that calls the database health endpoint.
- `e2e/` — the assessment's exact Playwright dependency boundary, warmed at startup.
- `scripts/` — the session-log exports used after the assessment.

The dependency files are the interesting part, not the code. They mirror the assessment even
where this tiny app does not use every listed package.

## Session log extraction

Manual exports run in a container under Docker or podman; no host Python installation is
needed. The extractor image installs the pinned `session-log-extractors` v0.1.3 release.
Docker or podman must be running, and the first image build needs network access to install
the library; `up --build` above already warms that build for you.

For a manual export, invoke the Claude command or Codex/Copilot skill from this checkout's
root. They run `scripts/export_session_logs.sh`, which builds `scripts/Dockerfile`, mounts only
the relevant harness session data read-only, and writes exports into the checkout. The
extractors produce JSON only, with images inline; upload only the JSON files to Qualified.
Markdown exports and image-description steps are no longer used.

Manual exports are scoped to sessions belonging to the current repository. Use `--strict`
to restrict selection to sessions started in the checkout root. `--help` lists the
supported options, including `--output`, explicit session selection, and
`--tool-result-bytes`. The wrappers retain the repository's 4,096-byte result cap even
though the library default is larger.
