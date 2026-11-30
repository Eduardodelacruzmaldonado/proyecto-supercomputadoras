# AGENTS.md

Django 6.1.2 + SQLite web application (`supercomputadoras_project/` + `computadoras/`) for managing TOP500 supercomputer specifications.

## Commands

- **Install dependencies:** `py -m pip install -r requirements.txt`
- **Apply migrations:** `py manage.py migrate`
- **Seed TOP500 data:** `py manage.py poblar_datos`
- **Run all tests:** `py manage.py test`
- **Run a single test class:** `py manage.py test computadoras.tests.SupercomputadoraCRUDViewsTest`
- **Run dev server:** `py manage.py runserver`
- **Production server (`Procfile`):** `gunicorn supercomputadoras_project.wsgi --log-file -`

## Architecture & Conventions

- **Entrypoints:** `manage.py` (CLI), `supercomputadoras_project/settings.py` (config), `supercomputadoras_project/urls.py` (root routes), `computadoras/` (main app: models, CBVs, forms, templates, `management/commands/poblar_datos.py`).
- **Database:** SQLite at `db.sqlite3`.
- **Static files:** Source assets live in `static/`; `STATIC_ROOT` is `staticfiles/` served via `WhiteNoiseMiddleware`. Run `py manage.py collectstatic` after editing `static/` if deploying.
- **Locale:** `LANGUAGE_CODE = 'es-mx'`, `TIME_ZONE = 'America/Mexico_City'`.
- **Non-app directories:** `documentacion_latex/` (LaTeX report and screenshots) and `mis_exports/` (chat exports) are archival/documentation; leave them untouched unless explicitly asked.
