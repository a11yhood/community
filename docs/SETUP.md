# Setup Guide

Welcome to A11yhood! This guide will get your local development environment up and running.

If you're setting up for the first time or on a new machine, follow this guide in order. If you're only working on one part of the stack, jump to the relevant section.

---

## Table of Contents

- [Repositories](#repositories)
- [Quick Start — Front End](#quick-start---front-end)
- [Run the full stack locally](#run-the-full-stack-locally)
- [Credentials and secrets](#credentials-and-secrets)
- [Troubleshooting](#troubleshooting)

---

## Repositories

A11yhood is split across three repositories:

| Repository | Stack | Link |
|-----------|-------|------|
| Frontend | React 19 with TypeScript | [a11yhood/a11yhood.github.io](https://github.com/a11yhood/a11yhood.github.io) |
| Backend | Python with FastAPI and Postgres | [a11yhood/backend](https://github.com/a11yhood/backend) |
| Community | Markdown | [a11yhood/community](https://github.com/a11yhood/community) |
| branding | images | [a11yhood/branding](https://github.com/a11yhood/branding)

---

## Quick Start - Front end

If you want to run the full stack locally, here's the short version. See the individual sections below for details on each step.

```bash
# Clone both repos
git clone https://github.com/a11yhood/a11yhood.github.io.git
git clone https://github.com/a11yhood/backend.git
```

Each repository's README has the installation steps for that part of the stack:

- [Frontend installation](https://github.com/a11yhood/a11yhood.github.io/blob/main/README.md#installation)
- [Backend installation](https://github.com/a11yhood/backend/blob/main/README.md#installation)

---

## Run the full stack locally

To work on a feature that touches both repos, run the backend against **your own** Supabase test project and point the frontend at it. The shared test project that CI uses is not available to contributors.

### 1. Create a Supabase test project

1. Create a new, free [Supabase](https://supabase.com) project. Use it only for testing, never for real data.
2. From its settings, note the project URL, the **service role** key (`sb_secret_...`), the publishable (anon) key (`sb_publishable_...`), the project ref (the part of the URL before `.supabase.co`) and the Postgres connection string.

### 2. Configure the backend

In the backend repo:

```bash
cp env.test.example .env.test
```

Fill in `.env.test`:

| Variable | Value |
|----------|-------|
| `SUPABASE_URL` | Your project URL |
| `SUPABASE_KEY` | The **service role** key, not the anon key |
| `SUPABASE_ANON_KEY` | The publishable key |
| `SUPABASE_DB_URL` | The Postgres connection string (used by the migration script) |
| `ALLOWED_TEST_PROJECT_REFS` | Your project ref. The backend refuses to touch any other project in `TEST_MODE`. |
| `SECRET_KEY` | A random string: `python -c "import secrets; print(secrets.token_hex(32))"` |

### 3. Create the database

Apply the base schema once, then the migrations:

```bash
psql "$SUPABASE_DB_URL" -f supabase-schema.sql   # once, on an empty project
pixi run apply-migrations                        # reads .env.test; safe to re-run
```

`pixi run apply-migrations` needs `psql` on your `PATH`. It applies the files in `migrations/` in order and records which ones it has applied, so running it again only applies new ones. Run it again whenever you pull a change that adds a migration.

### 4. Start the backend

```bash
pixi run dev
```

This serves the backend over **HTTPS on port 8443** using `.env.test`. It needs a certificate in `certs/` (`localhost.pem` and `localhost-key.pem`). If you don't have one, create it with [mkcert](https://github.com/FiloSottile/mkcert):

```bash
mkcert -install
mkcert -cert-file certs/localhost.pem -key-file certs/localhost-key.pem localhost
```

### 5. Point the frontend at the backend

The frontend proxies `/api` requests to a backend URL, and by default it expects `http://localhost:8002`, which does not match the port above. In the frontend repo, add this to `.env.local`:

```env
VITE_API_URL=https://localhost:8443
VITE_DEV_MODE=true
VITE_DEV_USER=admin
```

Then start it:

```bash
pixi run dev
```

The terminal prints `Backend: <url>` at startup, so check that it shows the 8443 address. Open `https://localhost:5173`.

The browser only talks to `localhost:5173`, and Vite forwards each `/api/...` request to the backend, so there are no CORS settings to change. `VITE_DEV_MODE` signs you in as a dev user, which the backend allows only in `TEST_MODE` (which `.env.test` turns on). The frontend needs no Supabase keys for this.

---

## Credentials and secrets

- Never ask for, share or commit production credentials, or credentials for the shared test project. Create your own Supabase project instead.
- `.env`, `.env.test` and `.env.local` are gitignored. Run `git status` before every push to check that none of them is staged.
- If a key ends up in a commit, a pull request or a screenshot, rotate it in Supabase right away. Deleting the commit is not enough.

---

## Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| The frontend shows network errors, or the terminal shows a proxy error for `/api` | The frontend is still pointing at the default `http://localhost:8002`. Set `VITE_API_URL=https://localhost:8443` in `.env.local` and restart `pixi run dev`. |
| The backend refuses to start or to connect to the database in `TEST_MODE` | `ALLOWED_TEST_PROJECT_REFS` in `.env.test` does not include your project ref. |
| `pixi run apply-migrations` says no database URL was found | Add `SUPABASE_DB_URL` to `.env.test`. |
| `pixi run apply-migrations` says `psql` is required | Install the PostgreSQL client tools. |
| The backend fails to start with a certificate error | `certs/localhost.pem` and `certs/localhost-key.pem` are missing. See step 4. |
