# Copilot instructions

## Project context

This is a GitHub Skills exercise for getting started with GitHub Copilot. Lesson steps are under `.github/steps/` and GitHub Actions workflows use `skills/exercise-toolkit`. The example application is a FastAPI activity-signup API in `src/app.py`, with static frontend assets under `src/static/`; `quickstarts/` contains an API interactions notebook. The sample API stores activity and participant data in memory.

## Setup and validation

Install the app dependencies with `python -m pip install -r requirements.txt`, then run from the repository root with `python -m uvicorn src.app:app --reload`. Inspect the API at `http://localhost:8000/docs`; manually verify `GET /activities` and `POST /activities/{activity_name}/signup` as needed.

There is no automated test suite or test command configured. `pytest.ini` only adds the repository root to Python's import path; do not imply that pytest tests exist or are configured.

## Working guidance

- Keep the lesson steps and exercise-toolkit workflow integration intact unless the task is specifically about the exercise.
- Preserve the sample app's FastAPI structure and in-memory data model unless requirements call for a deliberate change.
- Make focused changes and report manual/API checks separately from automated tests.
- Never expose credentials or other secrets.
