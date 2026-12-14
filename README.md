# Task Manager REST API

A task manager built with **Python, FastAPI and SQLite**. It has a REST API and a small web page that uses it.

<img width="1848" height="867" alt="image" src="https://github.com/user-attachments/assets/1d9cab2c-2252-42ab-8f6c-b9edef608a22" />


## Features

- Task fields: id, title, description, status, priority, created_at
- Create, read, update and delete tasks, with correct status codes (201, 200, 204, 400, 404, 500)
- Data saved in a SQLite file (`tasks.db`), so it survives restarts
- Input validation with clear JSON error messages
- Search by title, filter by status, pagination
- Versioned URLs (`/api/v1`)
- Live API docs at `/docs`

## Project files

```
task-manager/
  main.py            the API (database, validation, endpoints, error handling)
  static/index.html  the web page that calls the API
  requirements.txt   dependencies
  README.md          this file
  tasks.db           created automatically on first run
```

## How to run

Use **Command Prompt** on Windows (PowerShell can block virtual environments).

```
cd C:\dev\task-manager
python -m venv venv
venv\Scripts\python -m pip install -r requirements.txt
venv\Scripts\python -m uvicorn main:app --reload
```

Then open:

- App: http://127.0.0.1:8000
- API docs: http://127.0.0.1:8000/docs

Stop the server with `Ctrl+C`.

## How it was built

1. Created the project folder and a virtual environment, then installed `fastapi`, `uvicorn` and `sqlalchemy`.
2. Created `main.py` with the Task model, validation rules, error handlers and the five endpoints.
3. Created `static/index.html`, a page that calls the API with `fetch` to add, complete, delete and search tasks.
4. Ran the server and tested it in the browser and in `/docs`.
5. Saved the dependencies with `venv\Scripts\python -m pip freeze > requirements.txt`.

## Endpoints

Base URL: `http://127.0.0.1:8000/api/v1`

| Method | Path | Description | Success | Errors |
|---|---|---|---|---|
| POST | `/tasks` | Create a task | 201 | 400 |
| GET | `/tasks` | List or search tasks | 200 | 400, 404 (search with no match) |
| GET | `/tasks/{id}` | Get one task | 200 | 404 |
| PUT | `/tasks/{id}` | Update a task (send all fields) | 200 | 400, 404 |
| DELETE | `/tasks/{id}` | Delete a task | 204 | 404 |

**Task rules:** `title` is required, not blank, max 100 characters. `status` is `pending`, `in_progress` or `done`. `priority` is 1 to 5.

**Query options for `GET /tasks`:** `search` (part of a title), `status`, `page` (default 1), `limit` (default 10, max 100).

**Example:**

```
curl -X POST http://127.0.0.1:8000/api/v1/tasks -H "Content-Type: application/json" -d "{\"title\": \"Write report\", \"priority\": 2}"
```

**Error format:**

```
400: {"error": "Bad Request", "details": [{"field": "title", "message": "Title cannot be empty"}]}
404: {"error": "Task 999 not found"}
500: {"error": "Internal Server Error"}
```

## How to test

In the app:

1. Add a task, mark it done, then delete it.
2. Submit an empty title and see the error message.
3. Search for a word that does not exist and see "Task not found".

In `/docs`:

4. `GET /api/v1/tasks/999` returns 404.
5. `POST /api/v1/tasks` with `"priority": 10` returns 400.

Persistence: stop the server, start it again, refresh. The tasks are still there.

## Common problems

| Problem | Fix |
|---|---|
| "Running scripts is disabled" | Use Command Prompt, or run `venv\Scripts\python -m ...` without activating |
| `Could not import module "main"` | Run from the folder that contains `main.py` |
| `Directory 'static' does not exist` | Create `static` next to `main.py` with `index.html` inside |
| `No module named fastapi` | Install with the venv's Python: `venv\Scripts\python -m pip install -r requirements.txt` |

## Design choices

- **Python + FastAPI:** quick to write, validates input automatically, generates API docs.
- **SQLite:** a real database in one file with no setup. SQLAlchemy lets me switch to PostgreSQL by changing one connection string.
- **Documentation:** Swagger docs at `/docs` are generated from the code, so they stay accurate.
- **Pagination:** `page` and `limit` map to SQL `OFFSET` and `LIMIT`. For very large data I would use cursor-based pagination.
- **Versioning:** the version is in the URL (`/api/v1`), so breaking changes can go into `/api/v2` without affecting existing clients.
- **Testing:** pytest with FastAPI's `TestClient`, covering each operation plus the 400 and 404 cases.
- **Deployment:** Dockerfile, deploy to a cloud service (Render, Azure or AWS), use PostgreSQL in production, and run tests automatically with GitHub Actions before each deploy.
