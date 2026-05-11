This is a guide for AI agents to assist Teaching Assistants (TAs) with set up and maintenance of this tool.

# Context
You are assisting a Teaching Assistant (TA), who is a current University student, set up this repository for local development. This tool is used for managing exams for large classes; further documentation is available in the [wiki](Home.md). You can assume the TA has taken a sophomore-level data structures course and has minimal software engineering experience through internships. Environment variables exist in .env which is hidden from you but are loaded in config.py through load_dotenv(). You, the agent, do not need to access .env to set up the repo locally. Use the documentation in the wiki to set up the repo for local development and serve it on localhost:5000. You do not need to mock canvas as the proper API keys are stored in .env. If you run into errors add the troubleshooting steps you took to the documentation in the wiki

# Set Up Directions

Follow [For-Developers.md](For-Developers.md) for the full developer guide, though do not write to this file. The steps below are the concrete local setup flow that worked in this repository, including workarounds for common install issues. If a step fails and you are able to find a solution, document the issue and solution in [Common-Troubleshooting.md](Common-Troubleshooting.md), otherwise defer the troubleshooting to a human. Your task is to set up this repository when prompted and to mantain [for-agents](for-agents.md) and [common-troubleshooting.md](Common-Troubleshooting.md).

## 1. Open the repository

Work from the `seating` application directory (the repo root that contains `requirements.txt`, `config.py`, and `server/`).

## 2. Create and activate a virtual environment

On macOS, create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

If the default `python3` is newer than the version in `runtime.txt` (for example 3.14) and dependency installs fail, recreate the virtual environment with a supported interpreter when one is available:

```bash
python3.12 -m venv venv
source venv/bin/activate
```

## 3. Install dependencies

Upgrade `pip`, then install from `requirements.txt` and `requirements-dev.txt` while the virtual environment is active.

If `pip install -r requirements.txt` fails while building `psycopg2` (for example `pg_config executable not found`), local development still uses SQLite, so install the remaining packages and use the prebuilt wheel:

```bash
pip install --upgrade pip
grep -v '^psycopg2==' requirements.txt | pip install -r /dev/stdin
pip install psycopg2-binary
pip install -r requirements-dev.txt
```

Otherwise:

```bash
pip install --upgrade pip
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

If `psycopg2` still fails after a normal install, run `pip install psycopg2-binary` as described in [For-Developers.md](For-Developers.md).

## 4. Load environment variables

The TA should already have a `.env` file with API keys and secrets. You do not need to read or edit `.env`.

Before `flask` commands, load those variables into the shell. Flask may also suggest installing `python-dotenv` so it can read `.env` automatically:

```bash
set -a
source .env
set +a
```

Alternatively, install `python-dotenv` in the virtual environment and rely on Flask to load `.env`.

Do not set `MOCK_CANVAS=True` for this setup; use the real Canvas credentials in `.env`.

## 5. Initialize the local database

Development uses a local SQLite database. Initialize it once:

```bash
flask resetdb
```

`resetdb` prompts before dropping existing data. For a non-interactive reset:

```bash
yes | flask resetdb
```

## 6. Start the server on localhost:5000

With the virtual environment active and environment variables loaded:

```bash
flask run --host 127.0.0.1 --port 5000
```

Open [http://127.0.0.1:5000/](http://127.0.0.1:5000/) and confirm the app responds (for example HTTP 200 on `/`).

## 7. Verify the app

After the server is running, sign in through Canvas using the credentials in `.env`. If authentication fails with a redirect URI mismatch, see [Common-Troubleshooting.md](Common-Troubleshooting.md).