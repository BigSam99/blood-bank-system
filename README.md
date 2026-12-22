# Blood Bank Management System

A web-based system for managing blood-bank operations: tracking blood bags from donation through testing to patient use.

## Features

- Donor and patient records (`donor/`, `patient/`)
- Blood bag handling and stock tracking (`blood/`)
- Recording blood-test results for each bag received
- Web interface with templates and static assets

## Tech

- Python / Django (`manage.py`, app modules, templates)
- SQLite (`db.sqlite3`) for local development

## Run locally

```bash
pip install django
python manage.py migrate
python manage.py runserver
```

Then open http://127.0.0.1:8000/ in your browser.

An early full-stack project of mine — the same interest in health systems later led to my MSc dissertation on offline-first, encrypted portable health records.
