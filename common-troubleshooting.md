# Common Issues

## `psycopg2` install fails during `pip install -r requirements.txt`

**Problem:** `pip install -r requirements.txt` can fail with `Error: pg_config executable not found` while building `psycopg2`. Local development uses SQLite, so a local PostgreSQL install is not required for the app to run.

**Solution:** Install the rest of the dependencies, then install the prebuilt wheel:

```bash
grep -v '^psycopg2==' requirements.txt | pip install -r /dev/stdin
pip install psycopg2-binary
pip install -r requirements-dev.txt
```

## Python version mismatch

**Problem:** The repo targets Python 3.10 (`runtime.txt`). If the default `python3` on your machine is newer (for example 3.14), dependency installs or runtime behavior may fail.

**Solution:** Create the virtual environment with a supported interpreter when one is available, for example:

```bash
python3.12 -m venv venv
source venv/bin/activate
```

## `flask resetdb` prompts for confirmation

**Problem:** `flask resetdb` invokes `dropdb`, which asks `Are you sure you want to delete all data?` before dropping tables.

**Solution:** Confirm when prompted, or pipe `yes` for a non-interactive reset:

```bash
yes | flask resetdb
```

## Flask does not load `.env` automatically

**Problem:** `flask run` may print `Do "pip install python-dotenv" to use them` and fail to read required variables from `.env`.

**Solution:** Either install `python-dotenv` in the virtual environment, or export variables before Flask commands:

```bash
set -a
source .env
set +a
flask resetdb
flask run
```

## Incorrect URI
 **Problem:** You may encounter the error `redirect_uri does not match client settings` when trying to authenticate using Canvas if you are not mocking Canvas. This means that the URI (a unique resource identifier) in your local project does not match the URI specified when you set up your Canvas API key.

 **Solution:** If you are working on local development, the URI should be `http://127.0.0.1:5000/authorized/`. Ensure you update `@auth_module.route('/login/')` (the Flask endpoint for logging in) in `server/controllers/auth_controllers.py` to list the callback scheme to be `http`, otherwise the tool will attempt to hit `https://127.0.0.1:5000/authorized/`. Make sure you do not push this change to the Github repository, because in production the tool needs the scheme to be `https`

 If you are working with production development, the URI should be `https://127.0.0.1:5000/authorized/`
