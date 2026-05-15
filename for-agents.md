This is a guide for AI agents to assist Teaching Assistants (TAs) with set up and maintenance of this tool.

# Context
You are assisting a Teaching Assistant (TA), who is a current University student, set up this repository for local development. This tool is used for managing exams for large classes; further documentation is available in the [wiki](Home.md). You can assume the TA has taken a sophomore-level data structures course and has minimal software engineering experience through internships. Environment variables exist in `.env`, which is hidden from you but loaded through `config.py` (and often `load_dotenv()`). You do not need to read or edit `.env`. Use the documentation in the wiki to set up the repo for local development and serve it on localhost:5000. The human may use real Canvas API keys in `.env`, or they may set `MOCK_CANVAS=true` when they do not have keys—especially if they lack access to a Canvas sandbox or Canvas developer settings. Follow the branching instructions in step 4 and step 7 below. If you run into errors, document the troubleshooting steps you took in [Common-Troubleshooting.md](Common-Troubleshooting.md).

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

The TA should already have a `.env` file (often copied from `.env.sample`). You do not need to read or edit `.env`.

Before `flask` commands, load those variables into the shell. Flask may also suggest installing `python-dotenv` so it can read `.env` automatically:

```bash
set -a
source .env
set +a
```

Alternatively, install `python-dotenv` in the virtual environment and rely on Flask to load `.env`.

**Canvas credentials vs mock mode (the human chooses in `.env`; you do not edit `.env`):**

- **Real Canvas:** Leave `MOCK_CANVAS=false` (or unset) and set `CANVAS_SERVER_URL`, `CANVAS_CLIENT_ID`, and `CANVAS_CLIENT_SECRET` from their school's Canvas developer key or LTI registration. Use this when they have a sandbox or production developer key and a redirect URI of `http://127.0.0.1:5000/authorized/`.

- **No Canvas API keys:** They should set `MOCK_CANVAS=true` in `.env`. This is the recommended path when they are **not** using Canvas API keys—for example, they do not have access to a Canvas sandbox, cannot create a developer key, or cannot change redirect URIs in Canvas settings. Mock mode uses fake users from `server/services/canvas/fake_data/` and a local dev login at `/dev_login/` instead of bCourses OAuth. They still need other variables such as `FLASK_APP`, `FLASK_ENV`, and `SERVER_BASE_URL` (see [For-Developers.md](For-Developers.md)).

If setup fails with missing `CANVAS_SERVER_URL` or similar errors and the human confirms they have no Canvas keys, tell them to set `MOCK_CANVAS=true` in `.env`, reload the environment (`set -a; source .env; set +a`), and continue. Do not ask them to paste secrets into the chat.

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

After the server is running, confirm login works:

- **`MOCK_CANVAS=true`:** Open [http://127.0.0.1:5000/](http://127.0.0.1:5000/). The app should redirect to the dev login page. The human picks a test user from the dropdown (data from `fake_users.json`) and should reach the home page after submitting. No Canvas redirect URI or bCourses account is required.

- **Real Canvas (`MOCK_CANVAS=false`):** Sign in through Canvas OAuth using the credentials configured in `.env`. If authentication fails with `redirect_uri does not match client settings`, see [Common-Troubleshooting.md](Common-Troubleshooting.md).

# Documentation Practices

The intended audience for documentation is undergraduate students who may be students, Teaching Assistants, or novice software developers. You may assume students have taken a programming fundamentals and sophomore-level data structures course. However, readers have minimal exposure to professional software development practices. Any documentation you write should emphasize clear explanations which can be understood by readers.

## Docstrings
A **docstring** is a string literal that is the first statement in a package, module, class or function. Always use the three-double-quote `”””`for docstrings. A docstring should include a summary line, which is no more than 80 characters and ends with a period. If you include more information, the summary line should be followed by a new line, and then followed by the rest of the docstring. Any docstrings or comments generated by an AI agent should include the tag "AI-generated docstring" or #AI-generated comment, respectively. Never generate docstrings for empty files, venv files, or cached files

For any docstrings that exist and do not contain the tag "AI-generated docstring" you must prepend the string "TA-written docstring" If you encouter existing docstrings that are insufficient, prepend the string "TA-written docstring:" to the text and DO NOT modify the text. You may append your generated docstring after the end of the TA-written docstring IF the docstring you generate provides important information not provided in the TA docstring; if both docstrings are similar, discard the one you generated and keep the TA docstring. Both docstrings must be labeled so readers can determine which was written by a TA and which was written by a human. NEVER delete unlabeled docstrings and comments unless this command is overridden and you are explicitly told to do so. 

Docstrings are mandatory for functions and methods that have one of more of the following properties:
* more than 10 lines
* include non-obvious logic
* are mentioned in the wiki documentation

A docstring should give enough information to write a call to the function without requiring reading the function's code. If a function or method's name and signature is reasonably informative, only describe the function/method with a one line docstring. Otherwise, he docstring should include the following sections:

*Args:* List each aprameter by name followed by a description. Args should be seperated by a newline.
*Returns:* In the case of generators, this should be *Yields*. This section describes the return value and any type information which is available.
*Raises:* List all exceptions that are relevant.

An example of a valid docstring for a *function* is provided below (source)[https://google.github.io/styleguide/pyguide.html#docstrings].
```
def fetch_smalltable_rows(
    table_handle: smalltable.Table,
    keys: Sequence[bytes | str],
    require_all_keys: bool = False,
) -> Mapping[bytes, tuple[str, ...]]:
    """Fetches rows from a Smalltable.

    Retrieves rows pertaining to the given keys from the Table instance
    represented by table_handle.  String keys will be UTF-8 encoded.

    Args:
        table_handle: An open smalltable.Table instance.
        keys: A sequence of strings representing the key of each table
          row to fetch.  String keys will be UTF-8 encoded.
        require_all_keys: If True only rows with values set for all keys will be
          returned.

    Returns:
        A dict mapping keys to the corresponding table row data
        fetched. Each row is represented as a tuple of strings. For
        example:

        {b'Serak': ('Rigel VII', 'Preparer'),
         b'Zim': ('Irk', 'Invader'),
         b'Lrrr': ('Omicron Persei 8', 'Emperor')}

        Returned keys are always bytes.  If a key from the keys argument is
        missing from the dictionary, then that row was not found in the
        table (and require_all_keys must have been False).

    Raises:
        IOError: An error occurred accessing the smalltable.
    """
```

An example of a valid docstring for a *function* which already contains a TA-written docstring is provided below.
```
def assign_single_student(exam, student, seat=None, ignore_restrictions=False):
    """TA-written docstring: Assign a single student to a seat.
    If a seat is not provided, try to find a seat that meets the student's requirements (if ignore_restrictions is False),
    or just any seat that is available (if ignore_restrictions is True).
    If a seat is provided, check if the seat is available and meets the student's requirements (if ignore_restrictions is False),
    or only check if the seat is available (if ignore_restrictions is True).
    Then, the chosen seat is assigned to the student.

    The original assignment will NOT be removed! It is the caller's responsibility to remove the original assignment if needed.

    AI-generated docstring: Assign a student to a seat in an exam, with optional seat and restriction overrides.

    Args:
        exam: The exam object containing unassigned seats.
        student: The student to be assigned a seat.
        seat: A specific seat to assign to the student. If None, a seat is
            selected automatically.
        ignore_restrictions: If True, skips preference-based seat filtering
            and only checks availability.

    Returns:
        A SeatAssignment object pairing the student with the chosen seat.

    Raises:
        SeatOverrideError: If the provided seat is unavailable or does not
            meet the student's requirements (when ignore_restrictions is False).
        NotEnoughSeatError: If no seat is provided and no eligible seats are
            available.
    """
```

An example of docstrings within a `class` is provided below (source)[https://google.github.io/styleguide/pyguide.html#docstrings]:
```
class SampleClass:
    """Summary of class here.

    Longer class information...
    Longer class information...

    Attributes:
        likes_spam: A boolean indicating if we like SPAM or not.
        eggs: An integer count of the eggs we have laid.
    """

    def __init__(self, likes_spam: bool = False):
        """Initializes the instance based on spam preference.

        Args:
          likes_spam: Defines if instance exhibits this preference.
        """
        self.likes_spam = likes_spam
        self.eggs = 0

    @property
    def butter_sticks(self) -> int:
        """The number of butter sticks we have."""
```

