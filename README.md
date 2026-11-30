# Playwright with Python - a hands-on learning course

Notes and practice code from learning browser test automation with Playwright,
Python and pytest: from a first test, through page objects, mocking and
authentication, to a suite that runs automatically on GitHub Actions.

Each module has a notes file with explanations, traps, a hands-on exercise and a
quiz with detailed answers, plus practice code you can run. All of it runs
against public demo sites, so no account or special access is needed.

155 tests across 14 modules.


## Modules at a glance

| #  | Topic                                  | Notes                                                                | Code                                                   |
|----|----------------------------------------|----------------------------------------------------------------------|--------------------------------------------------------|
| 00 | Git and GitHub (reference)             | [00-git-github.md](docs/00-git-github.md)                             | -                                                       |
| 01 | Setup                                  | [01-setup.md](docs/01-setup.md)                                       | `tests/test_01_setup.py`                                |
| 02 | Locators and strictness                | [02-locators.md](docs/02-locators.md)                                 | `tests/test_02_locators.py`                             |
| 03 | Assertions and auto-waiting            | [03-assertions.md](docs/03-assertions.md)                             | `tests/test_03_assertions.py`                           |
| 04 | Debugging and command-line options     | [04-debugging.md](docs/04-debugging.md)                               | `tests/test_04_debugging.py`                            |
| 05 | Actions and input                      | [05-actions-input.md](docs/05-actions-input.md)                       | `tests/test_05_actions_input.py`                        |
| 06 | Complex interactions                   | [06-complex-interactions.md](docs/06-complex-interactions.md)         | `tests/test_06_complex_interactions.py`                 |
| 07 | Fixtures, page objects and devices     | [07-fixtures-pom.md](docs/07-fixtures-pom.md)                         | `tests/test_07_fixtures_pom.py`, `src/pw_learn/pages/`  |
| 08 | Data-driven tests and organisation     | [08-data-driven.md](docs/08-data-driven.md)                           | `tests/test_08_data_driven.py`, `tests/data/`           |
| 09 | Parallel runs, retries and flaky tests | [09-parallel-retries.md](docs/09-parallel-retries.md)                 | `tests/test_09_parallel_retries.py`                     |
| 10 | API testing and network mocking        | [10-api-mocking.md](docs/10-api-mocking.md)                           | `tests/test_10_api_mocking.py`                          |
| 11 | Authentication and saved login state   | [11-auth-state.md](docs/11-auth-state.md)                             | `tests/test_11_auth_state.py`                           |
| 12 | CI/CD and reporting                    | [12-ci-cd-reporting.md](docs/12-ci-cd-reporting.md)                   | `tests/test_12_ci_reporting.py`, `.github/workflows/`   |
| 13 | Visual and accessibility testing       | [13-visual-a11y.md](docs/13-visual-a11y.md)                           | `tests/test_13_visual_a11y.py`, `__snapshots__/`        |
| 14 | Capstone                               | [14-capstone.md](docs/14-capstone.md)                                 | `tests/test_14_capstone.py`, `src/pw_learn/pages/`      |
| A  | Quick reference                        | [appendix-a-reference.md](docs/appendix-a-reference.md)               | -                                                       |
| B  | Troubleshooting                        | [appendix-b-troubleshooting.md](docs/appendix-b-troubleshooting.md)   | -                                                       |

Appendix A is the condensed version: every command and pattern on one page, for
when you know the material and want the syntax. Appendix B lists the errors you
are most likely to meet and what they mean.


## Who it is for

- Testers and developers new to Playwright.
- Some basic Python helps: variables, functions, `if` statements, loops.
- You should be comfortable typing commands in a terminal.

The course was written on a Mac, so the commands are for macOS (zsh). On Linux
they are mostly the same. For Windows, [docs/01-setup.md](docs/01-setup.md) has a
PowerShell cheat sheet (section 12).


## Quick start

You need Python 3.10 or later and Git.

macOS or Linux:

```
git clone https://github.com/vicvv/pw-learn.git
cd pw-learn
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
playwright install chromium
pytest
```

Windows (PowerShell):

```
git clone https://github.com/vicvv/pw-learn.git
cd pw-learn
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
playwright install chromium
pytest
```

Expect 153 passed, 1 xfailed and 1 rerun. The expected failure and the rerun are
deliberate, and Modules 08 and 09 explain them.

Notes:

- `pip install -r requirements.txt` installs pinned versions of Playwright,
  pytest and the plugins used by later modules, and this repo's own package
  (`pw_learn`), because the last line of the file is `-e .`
- `playwright install chromium` downloads the browser. Browsers are not stored
  in the repo. Modules 04 and 12 also use Firefox and WebKit:
  `playwright install firefox webkit`
- Behind a network that inspects HTTPS traffic, `playwright install` can fail
  with a certificate error. See section 4 of [docs/01-setup.md](docs/01-setup.md).
- Module 13's visual tests compare against reference images generated on macOS.
  On another platform they will fail until you regenerate them with
  `pytest --update-snapshots`, which the module explains.


## Running tests

```
pytest                        # everything
pytest -v                     # one line per test
pytest -m smoke               # the quick set CI runs on every push
pytest -n auto                # in parallel
pytest --headed --slowmo 500  # watch it happen
pytest tests/test_05_actions_input.py -v
```

Appendix A has the full list.


## Repo layout

```
pw-learn/
    src/
        pw_learn/              the package: code the tests import
            __init__.py
            settings.py        values that change between environments
            pages/             page objects
    tests/                     test files
        conftest.py            shared fixtures
        data/                  CSV and JSON test data (Module 08)
    docs/                      notes for each module
    __snapshots__/             reference images for Module 13
    .github/workflows/         the GitHub Actions workflow (Module 12)
    pyproject.toml             describes the package, so pip can install it
    pytest.ini                 pytest settings and registered markers
    requirements.txt           pinned versions, plus the package itself
    .env.example               the settings that exist, as a template
    .gitignore                 files Git must never commit
```

- Tests live in `tests/`. Reusable code (page objects, settings) lives in a real
  Python package under `src/`, installed in editable mode.
- Tests import from the package, for example:
  `from pw_learn.pages import TodoPage`
- The repo is called `pw-learn`, but the package is `pw_learn`, with an
  underscore, because Python cannot import a name containing a dash.

Kept out of Git by `.gitignore`: `.venv/`, `*.egg-info/`, `test-results/`
(screenshots, videos and traces), reports, `.env`, and `auth/` (saved login
state). The reference images in `__snapshots__/` *are* committed, because they
are the approved state that tests compare against.


## Installing the package

`pyproject.toml` describes `pw_learn` as an installable package. Three ways:

```
pip install -e .          # editable: Python reads src/ directly (the normal way)
pip install .             # a fixed copy; later edits need another install
pip install "git+https://github.com/vicvv/pw-learn.git"    # into another project
```

`pip install -r requirements.txt` already does the first one, so you rarely need
to run it yourself. Only the `pw_learn` package is installed; the tests, docs and
settings files stay in the repo.

Installing `pw_learn` also installs pytest-playwright, and with it pytest and
Playwright, because `pyproject.toml` lists it as a dependency. The pinned
versions in `requirements.txt` are what you actually want for the course,
though: `pyproject.toml` names the dependency without pinning it.

Module 01 explains why the `src/` layout is used and what the editable install
changes.

Module 01 explains why the `src/` layout is used and what the editable install
changes.


## Practice sites

- [TodoMVC](https://demo.playwright.dev/todomvc/) - Modules 02 to 09
- [saucedemo.com](https://www.saucedemo.com/) - Modules 11 and 14, for login and
  checkout. Its credentials are printed on its own login page.
- [httpbin.org](https://httpbin.org) - Module 10, for API requests
- Local pages built with `page.set_content()`, wherever a test should not depend
  on an outside site

Demo sites change. Where a module's tests depend on one, its notes end with a
section on what to do if a locator stops working.
