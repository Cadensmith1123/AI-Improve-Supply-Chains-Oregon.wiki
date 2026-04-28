_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# Developer Setup & Project Conventions

> Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”

## Quick start (step-by-step)
1. Clone the repo
2. Install prerequisites
3. Configure environment
4. Run locally
5. Run tests

## Prerequisites
- Package manager(s): Conda used for development 
- Database(s): MySql
- Dependencies (can be found in requirements.txt):
  - pandas (for CSV formatting and export)
  - pyJWT
  - flask
  - python-dotenv
  - mysql-connector-python
  - gunicorn
  - pyotp
  - itsdangerous
  - qrcode[pil]

## Clone and setup
```bash
git clone main
python /db/functions/rebuild_database.py #build databases
python app.py (or gunicorn)

```

## Environment variables
  - DB_USER
  - DB_PASSWORD
  - DB_HOST
  - DB_NAME

  - JWT_SECRET
  - JWT_ISSUER
  - JWT_AUDIENCE
  - JWT_ACCESS_TTL_SECONDS

  - AUTH_DB_HOST
  - AUTH_DB_PORT
  - AUTH_DB_USER
  - AUTH_DB_PASSWORD
  - AUTH_DB_NAME
  
  - ANON_RECOVERY_TTL_SECONDS: How long anon users recovery cookie is valid between issuance

  - MAPBOX_TOKEN

## Run locally
```bash
# start deps
pip install -r requirements.txt

# run app
python app.py (for testing or gunicorn for prod)
```

## Repo layout (conventions)
- `/auth`: Holds logic for minting and validating JWT, hashing and validating passwords, JWT middleware, and functions for user creation and deletion
- `/docs`: Holds documentation
- `/db`: Holds database demos, functions for interacting with database, procedure SQL files, and schema SQL files
- `/frontend_flask`: Holds the main application including calculations (logic.py), Blueprints, Templates, Styles, and database bridge (access_db.py)
- `/tests/db_tests`: Holds tests for the database that recreate database (on test mysql), test access functions, test complex access functions (scenario_management), and test tenancy. 

## Wiki editing workflow (optional but recommended)
- Edits done in GitHub UI

