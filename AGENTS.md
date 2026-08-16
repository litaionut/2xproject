# AGENTS.md

## Cursor Cloud specific instructions

### Project

`2xProject` is a single server-rendered **Django 4.2** web app (SQLite, no external
services). All code lives under `src/twoxproject/`. There is no Node/frontend build,
no Docker, no Postgres/Redis. `db.sqlite3` and `datadump.json` are committed with
seed data.

### Environment

- Target Python is `3.11.4` (`.python-version`), but the VM ships Python 3.12 and
  Django 4.2 runs fine on it. The environment uses a virtualenv at
  `src/twoxproject/.venv` created with the system `python3`.
- The update script (run automatically on startup) creates/refreshes that virtualenv
  and installs `src/twoxproject/requirements.txt`. Always use the venv interpreter:
  `src/twoxproject/.venv/bin/python`.
- System package `python3.12-venv` is required for venv creation and is preinstalled
  in the VM snapshot; it is intentionally NOT in the update script.

### Run / test / lint (from `src/twoxproject/`)

- Run dev server: `.venv/bin/python manage.py runserver 0.0.0.0:8000` (serves on port 8000).
- Lint / sanity: `.venv/bin/python manage.py check`.
- Tests: `.venv/bin/python manage.py test` — note the repo currently has **no tests**
  (this reports "NO TESTS RAN", which is expected, not a failure).
- Migrations are already applied in the committed `db.sqlite3`; `migrate` is a no-op.

### Gotchas

- The `Step` model fields are `step_title`, `step_description`, `unit_number`,
  `upvotes` (there is no `title` attribute). Registration does NOT auto-login; users
  must log in at `/login/` after registering at `/register/`.
- `db.sqlite3` is a committed file. Exercising the app writes to it — avoid committing
  incidental test data (e.g. `git checkout -- src/twoxproject/db.sqlite3`).
