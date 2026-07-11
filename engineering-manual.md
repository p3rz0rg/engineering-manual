# The Practical Software Engineering Manual

*From writing a function to shipping it through a pipeline — the whole path, done properly.*

This manual teaches you how professionals build software: how to write clean code, structure a project, use Git, write tests, containerise with Docker, run CI/CD pipelines on **both GitHub Actions and Azure DevOps**, provision cloud infrastructure with Terraform, and run it on Azure — up to a full Kubernetes cluster. It's built around one small but real Python app that we grow from a single file into a fully deployed, tested, automated project.

Read it front to back the first time. After that, it's a reference — jump to the section you need.

---

## Table of contents

1. [How to think about "good" code](#1-how-to-think-about-good-code)
2. [Setting up a Python project the right way](#2-setting-up-a-python-project-the-right-way)
3. [The example app: `tasks-api`](#3-the-example-app-tasks-api)
4. [Clean code, in practice](#4-clean-code-in-practice)
5. [Version control with Git](#5-version-control-with-git)
6. [Storing the codebase on GitHub](#6-storing-the-codebase-on-github)
7. [Testing](#7-testing)
8. [Docker and containerisation](#8-docker-and-containerisation)
9. [CI/CD with GitHub Actions](#9-cicd-with-github-actions)
10. [CI/CD with Azure DevOps](#10-cicd-with-azure-devops)
11. [The wider DevOps picture](#11-the-wider-devops-picture)
12. [Infrastructure as Code with Terraform on Azure](#12-infrastructure-as-code-with-terraform-on-azure)
13. [Running containers at scale: Kubernetes on Azure (AKS)](#13-running-containers-at-scale-kubernetes-on-azure-aks)
14. [Writing tests that scale: testing as a DevOps practice](#14-writing-tests-that-scale-testing-as-a-devops-practice)
15. [A daily workflow checklist](#15-a-daily-workflow-checklist)

---

## A note on how to use this

Don't just read — build. Create the `tasks-api` project as you go. By section 10 you'll have a real repository with tests, a Docker image, and two working pipelines. That muscle memory is the point; the concepts stick only once you've typed the commands and watched a pipeline go green (or red, and fixed it).

Every command block is copy-pasteable. Where a file has a specific path in the project, it's shown as a comment on the first line, like `# path: src/tasks_api/main.py`.

---

## 1. How to think about "good" code

Before any tool, get the mindset right. Beginners optimise for "it works." Professionals optimise for "it works, and the next person — including future me — can understand and change it safely." Almost every practice in this manual exists to serve that second goal.

Three ideas underpin everything:

**Code is read far more than it's written.** You'll write a function once and read it fifty times over its life. Optimise for the reader. Clarity beats cleverness every single time.

**Complexity is the enemy.** Bugs hide in complexity. Every abstraction, every clever trick, every "just in case" feature is a place for bugs to live. The best engineers are relentless about keeping things simple and deleting code.

**Feedback loops should be fast and automated.** The faster you learn something is broken, the cheaper it is to fix. A typo caught by your editor costs seconds. The same typo caught in production costs hours and trust. Tests, linters, type checkers, and CI pipelines all exist to shorten that loop and make the machine catch mistakes instead of your users.

Keep these in mind and the specific practices below stop feeling like arbitrary rules and start feeling like obvious consequences.

---

## 2. Setting up a Python project the right way

### 2.1 Isolate your environment

Never install project dependencies into your system Python. Each project gets its own isolated environment so their dependencies can't clash.

```bash
# Create a project folder and enter it
mkdir tasks-api && cd tasks-api

# Create a virtual environment
python3 -m venv .venv

# Activate it (Linux/macOS)
source .venv/bin/activate
# On Windows PowerShell:  .venv\Scripts\Activate.ps1

# Your prompt now shows (.venv). Everything you pip install stays local.
```

The modern, faster alternative to the `venv` + `pip` combo is [`uv`](https://github.com/astral-sh/uv) — a single tool that manages environments and installs packages an order of magnitude faster. If you want it:

```bash
# Install uv once (see its docs for your OS), then per project:
uv venv
source .venv/bin/activate
uv pip install fastapi
```

This manual uses plain `pip`/`venv` in commands so nothing is assumed, but everything works identically under `uv`.

### 2.2 Declare dependencies in `pyproject.toml`

Don't scatter dependencies in your head or a loose `requirements.txt`. The modern standard is `pyproject.toml` — a single file that describes your project, its dependencies, and your tool configuration.

```toml
# path: pyproject.toml
[project]
name = "tasks-api"
version = "0.1.0"
description = "A small task-tracking API used to teach engineering practice."
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.110",
    "uvicorn[standard]>=0.29",
    "pydantic>=2.6",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.0",
    "pytest-cov>=5.0",
    "httpx>=0.27",       # test client for FastAPI
    "ruff>=0.4",         # linter + formatter
    "mypy>=1.10",        # static type checker
]

[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

# --- Tool configuration lives here too, so there's one source of truth ---

[tool.ruff]
line-length = 100
target-version = "py311"

[tool.ruff.lint]
# Enable a sensible, strict-ish set of rules.
select = ["E", "F", "I", "N", "UP", "B", "SIM"]

[tool.mypy]
python_version = "3.11"
strict = true

[tool.pytest.ini_options]
addopts = "-q --cov=tasks_api --cov-report=term-missing"
testpaths = ["tests"]
```

Install everything, including the dev tools, with:

```bash
pip install -e ".[dev]"
```

The `-e` flag installs your project in "editable" mode so code changes take effect without reinstalling. The `.[dev]` part means "this project, plus its `dev` extras."

### 2.3 The standard project layout

Structure signals intent. This is the widely used "src layout," which prevents a whole class of import bugs by keeping your package physically separate from your tests and config.

```
tasks-api/
├── src/
│   └── tasks_api/
│       ├── __init__.py
│       ├── main.py          # app entrypoint / API routes
│       ├── models.py        # data shapes
│       ├── repository.py    # storage logic
│       └── service.py       # business logic
├── tests/
│   ├── __init__.py
│   ├── test_service.py
│   └── test_api.py
├── .github/
│   └── workflows/
│       └── ci.yml           # GitHub Actions pipeline
├── .gitignore
├── .dockerignore
├── Dockerfile
├── docker-compose.yml
├── azure-pipelines.yml      # Azure DevOps pipeline
├── pyproject.toml
└── README.md
```

The separation of concerns inside `tasks_api/` matters: routes (`main.py`) don't contain business rules; business rules (`service.py`) don't know about storage details; storage (`repository.py`) doesn't know about HTTP. Each layer can be understood, tested, and changed on its own. This is the single most valuable habit for keeping larger apps maintainable.

---

## 3. The example app: `tasks-api`

A small HTTP API for tracking tasks. Small enough to read in one sitting, real enough to demonstrate every practice in this manual. Here's the whole thing, layer by layer. Create these files in the layout above.

### 3.1 Models — the shape of the data

```python
# path: src/tasks_api/models.py
"""Data models for the tasks API.

Pydantic models give us validation and clear, self-documenting shapes.
The API layer speaks in these; nothing here knows about HTTP or storage.
"""
from __future__ import annotations

from datetime import datetime, timezone
from enum import Enum

from pydantic import BaseModel, Field


class Status(str, Enum):
    TODO = "todo"
    IN_PROGRESS = "in_progress"
    DONE = "done"


class TaskCreate(BaseModel):
    """What a client sends to create a task."""

    title: str = Field(min_length=1, max_length=200)
    description: str = Field(default="", max_length=2000)


class Task(BaseModel):
    """A stored task, returned to clients."""

    id: int
    title: str
    description: str
    status: Status = Status.TODO
    created_at: datetime = Field(
        default_factory=lambda: datetime.now(timezone.utc)
    )
```

### 3.2 Repository — where data lives

We hide storage behind a small interface. Today it's an in-memory dict; swapping it for a real database later means changing only this file. Everything above it stays untouched.

```python
# path: src/tasks_api/repository.py
"""Storage layer. The rest of the app depends on this interface,
not on how storage actually works."""
from __future__ import annotations

from itertools import count

from tasks_api.models import Task


class TaskNotFoundError(Exception):
    """Raised when a task ID does not exist."""


class InMemoryTaskRepository:
    def __init__(self) -> None:
        self._tasks: dict[int, Task] = {}
        self._ids = count(start=1)

    def add(self, task_data: dict) -> Task:
        task_id = next(self._ids)
        task = Task(id=task_id, **task_data)
        self._tasks[task_id] = task
        return task

    def get(self, task_id: int) -> Task:
        try:
            return self._tasks[task_id]
        except KeyError as exc:
            raise TaskNotFoundError(task_id) from exc

    def list_all(self) -> list[Task]:
        return list(self._tasks.values())

    def delete(self, task_id: int) -> None:
        if task_id not in self._tasks:
            raise TaskNotFoundError(task_id)
        del self._tasks[task_id]
```

### 3.3 Service — the business rules

The service is where decisions live. It's plain Python with no framework in sight, which makes it trivial to test.

```python
# path: src/tasks_api/service.py
"""Business logic. Depends on a repository; knows nothing about HTTP."""
from __future__ import annotations

from tasks_api.models import Status, Task, TaskCreate
from tasks_api.repository import InMemoryTaskRepository


class TaskService:
    def __init__(self, repository: InMemoryTaskRepository) -> None:
        self._repo = repository

    def create_task(self, payload: TaskCreate) -> Task:
        # Title is validated by the model, but we normalise it here —
        # a business rule, so it belongs in the service.
        cleaned = payload.model_copy(update={"title": payload.title.strip()})
        return self._repo.add(cleaned.model_dump())

    def get_task(self, task_id: int) -> Task:
        return self._repo.get(task_id)

    def list_tasks(self) -> list[Task]:
        return self._repo.list_all()

    def advance_status(self, task_id: int) -> Task:
        """Move a task to its next status: todo -> in_progress -> done."""
        task = self._repo.get(task_id)
        order = [Status.TODO, Status.IN_PROGRESS, Status.DONE]
        current = order.index(task.status)
        if current < len(order) - 1:
            task.status = order[current + 1]
        return task

    def delete_task(self, task_id: int) -> None:
        self._repo.delete(task_id)
```

### 3.4 API — the HTTP layer

Finally, the thin layer that turns HTTP requests into service calls and back. Notice how little logic is here: it wires things together and translates errors into status codes. That's all an API layer should do.

```python
# path: src/tasks_api/main.py
"""HTTP entrypoint. Translates requests into service calls."""
from __future__ import annotations

from fastapi import FastAPI, HTTPException

from tasks_api.models import Task, TaskCreate
from tasks_api.repository import InMemoryTaskRepository, TaskNotFoundError
from tasks_api.service import TaskService

app = FastAPI(title="Tasks API", version="0.1.0")

# For a teaching app, a module-level service is fine. In a larger app you'd
# use FastAPI's dependency injection so tests can swap the repository.
_service = TaskService(InMemoryTaskRepository())


@app.get("/health")
def health() -> dict[str, str]:
    return {"status": "ok"}


@app.post("/tasks", response_model=Task, status_code=201)
def create_task(payload: TaskCreate) -> Task:
    return _service.create_task(payload)


@app.get("/tasks", response_model=list[Task])
def list_tasks() -> list[Task]:
    return _service.list_tasks()


@app.get("/tasks/{task_id}", response_model=Task)
def get_task(task_id: int) -> Task:
    try:
        return _service.get_task(task_id)
    except TaskNotFoundError:
        raise HTTPException(status_code=404, detail="Task not found") from None


@app.post("/tasks/{task_id}/advance", response_model=Task)
def advance_task(task_id: int) -> Task:
    try:
        return _service.advance_status(task_id)
    except TaskNotFoundError:
        raise HTTPException(status_code=404, detail="Task not found") from None


@app.delete("/tasks/{task_id}", status_code=204)
def delete_task(task_id: int) -> None:
    try:
        _service.delete_task(task_id)
    except TaskNotFoundError:
        raise HTTPException(status_code=404, detail="Task not found") from None
```

`src/tasks_api/__init__.py` can be empty. Run it locally:

```bash
uvicorn tasks_api.main:app --reload
# Open http://127.0.0.1:8000/docs — FastAPI generates interactive docs for free.
```

You now have a working app. The rest of the manual is about doing everything *around* the code that turns it from a script into engineering.

---

## 4. Clean code, in practice

The example app already demonstrates most of these; here they are stated explicitly so you can apply them everywhere.

**Name things for what they mean.** `advance_status`, `TaskNotFoundError`, `list_tasks` — you can guess what each does without reading the body. Avoid `data`, `tmp`, `x`, `do_stuff`. A good name is documentation that can't go stale.

**Keep functions small and single-purpose.** Each function in the app does one thing. If you can't describe a function without saying "and," it probably wants splitting. Small functions are easier to name, test, and reuse.

**Use type hints everywhere.** `def get_task(task_id: int) -> Task:` tells the reader and the type checker exactly what goes in and comes out. `mypy` then catches whole categories of bugs before you run anything. Types are the cheapest tests you'll ever write.

**Comment the *why*, not the *what*.** The code already says what it does. Comments earn their place by explaining reasoning that isn't obvious from the code — like the note in `create_task` explaining *why* normalisation lives in the service. Delete comments that merely restate the line below them.

**Handle errors deliberately.** Notice we defined `TaskNotFoundError` in the repository and translated it to a 404 only at the HTTP edge. Errors should be specific, raised close to where the problem is detected, and handled where there's enough context to decide what to do. Never silently swallow an exception with a bare `except: pass`.

**Don't repeat yourself — but don't over-abstract either.** Duplication is a smell, but the wrong abstraction is worse than duplication because it couples unrelated things. A good rule: tolerate duplication until you've seen the same thing three times, then extract. Premature abstraction is a common and expensive beginner mistake.

**Automate style so you never argue about it.** Formatting and lint rules are settled by tools, not opinions. Run these before every commit:

```bash
ruff format .        # auto-formats the whole project
ruff check . --fix   # lints and auto-fixes what it safely can
mypy src             # type-checks
```

Configure your editor to run `ruff format` on save and you'll never think about formatting again. In section 9 we make CI enforce all three so nothing unformatted or untyped can be merged.

**Manage configuration and secrets from the environment.** Never hardcode passwords, API keys, or connection strings in source. Read them from environment variables (e.g. `os.environ["DATABASE_URL"]`), keep a `.env` file for local development, and **never commit that file** — which is exactly why `.env` appears in `.gitignore` below. Secrets in production come from your CI/CD platform's secret store, covered in sections 9 and 10.

---

## 5. Version control with Git

Git is the system that records the history of your code, lets you work on changes in isolation, and lets multiple people (or multiple machines) collaborate without overwriting each other. It is non-negotiable infrastructure — every professional project uses it.

### 5.1 The mental model

Git tracks *snapshots* of your project called **commits**. Each commit records what changed, when, by whom, and why. Commits form a chain, so you can see the entire history and return to any past state. A **branch** is just a movable pointer to a commit, letting you build a feature in isolation and merge it back when it's ready.

There are three "places" a change can be:

- **Working directory** — your files as they are right now on disk.
- **Staging area (index)** — changes you've marked to go into the next commit (`git add`).
- **Repository** — the permanent history of commits (`git commit`).

This staging step feels like extra ceremony at first, but it's what lets you craft clean, focused commits instead of dumping every unrelated change together.

### 5.2 First-time setup

Do this once per machine:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase true   # keeps history linear; see 5.5
```

### 5.3 Starting the repo

Before the first commit, add a `.gitignore` so you never commit junk, secrets, or generated files:

```gitignore
# path: .gitignore
# Python
__pycache__/
*.py[cod]
.venv/
*.egg-info/
.mypy_cache/
.pytest_cache/
.ruff_cache/
.coverage
htmlcov/

# Secrets & local config — NEVER commit these
.env
*.local

# OS / editor noise
.DS_Store
.idea/
.vscode/
```

Then initialise and make the first commit:

```bash
git init
git add .
git commit -m "chore: initial project scaffold"
```

### 5.4 The everyday cycle

This is the loop you'll run dozens of times a day:

```bash
git status                    # what's changed? run this constantly
git diff                      # see the exact changes, line by line
git add src/tasks_api/service.py   # stage specific files (preferred)
git add .                     # or stage everything
git commit -m "feat: add advance_status to move tasks through states"
git push                      # send commits to the remote (GitHub etc.)
```

### 5.5 Branching and a sane workflow

Never build features directly on `main`. Create a branch, do the work, open a Pull Request, get it reviewed, merge. This is **trunk-based development** with short-lived feature branches — the workflow most modern teams use because it keeps `main` always releasable and avoids painful long-lived branches.

```bash
# Start a feature from an up-to-date main
git switch main
git pull
git switch -c feat/task-priorities   # create and switch to a new branch

# ...make changes, commit them...
git add .
git commit -m "feat: add priority field to tasks"

# Push the branch and open a PR
git push -u origin feat/task-priorities
```

Keep branches small and short-lived — hours or a couple of days, not weeks. Big branches are hard to review and prone to painful merge conflicts. If a feature is large, ship it in small, independently-mergeable slices behind a feature flag if needed.

### 5.6 Writing good commit messages

A commit message is a note to your future self and your teammates. Follow the **Conventional Commits** style — a `type: summary` format that's readable and machine-parseable (tools can auto-generate changelogs from it):

```
feat: add endpoint to advance a task's status
fix: return 404 instead of 500 for unknown task id
docs: document the local dev setup in the README
test: cover the advance_status edge case at final state
refactor: extract storage into a repository class
chore: bump ruff to 0.4 and fix new lint warnings
ci: run mypy in the pipeline
```

Rules that make messages genuinely useful: keep the summary under ~72 characters and in the imperative mood ("add," not "added"); if more explanation is needed, add a blank line then a body describing *why* the change was made, not *what* (the diff already shows the what).

### 5.7 Merge conflicts, calmly

A conflict happens when two branches change the same lines. Git pauses and marks the spots:

```
<<<<<<< HEAD
status: Status = Status.TODO
=======
status: Status = Status.IN_PROGRESS
>>>>>>> feat/task-priorities
```

Edit the file to the correct final result, delete the `<<<<`, `====`, `>>>>` markers, then:

```bash
git add the_conflicted_file.py
git commit          # completes the merge
```

Conflicts are normal, not a sign you did something wrong. The best defence is small, frequently-merged branches so conflicts stay tiny.

### 5.8 Undoing things (the commands that save you)

```bash
git restore file.py            # discard unstaged changes to a file
git restore --staged file.py   # unstage a file (keep the changes)
git commit --amend             # fix the most recent commit / its message
git revert <commit-hash>       # make a NEW commit that undoes an old one (safe on shared history)
git reset --hard <commit-hash> # move branch back, DISCARDING changes (dangerous; local only)
git reflog                     # your safety net: shows where HEAD has been, to recover "lost" commits
```

The golden rule: `revert` is safe on shared branches because it adds history; `reset --hard` rewrites history and should never be used on anything you've already pushed and shared.

---

## 6. Storing the codebase on GitHub

GitHub is where your repository lives remotely: a backup, a collaboration hub, and the home for your CI/CD pipelines. "Storing the codebase" properly means more than pushing files — it means setting the repo up so quality is enforced automatically.

### 6.1 Create the remote and push

Create an empty repository on GitHub (no README, since you already have local files), then connect and push:

```bash
git remote add origin https://github.com/<your-username>/tasks-api.git
git push -u origin main
```

Prefer authenticating over SSH or with the GitHub CLI (`gh auth login`) rather than typing passwords.

### 6.2 A README that earns its place

The README is the front door. At minimum it should let a stranger run your project. Cover: what the project is, how to set it up, how to run it, and how to run the tests.

```markdown
# path: README.md
# Tasks API

A small task-tracking HTTP API, built as a reference for engineering practice.

## Setup
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
```

## Run
```bash
uvicorn tasks_api.main:app --reload
# Docs at http://127.0.0.1:8000/docs
```

## Test & checks
```bash
pytest
ruff check . && mypy src
```
```

### 6.3 Protect `main` with branch protection rules

This is what turns a personal folder into a professional repository. In **Settings → Branches → Add branch ruleset**, protect `main` so that:

- Direct pushes to `main` are blocked — all changes arrive via Pull Request.
- Pull Requests require the CI checks (from section 9) to pass before merging.
- Optionally, PRs require at least one approving review.

Now it's *impossible* to merge code that fails the tests or the linter. Quality stops depending on anyone remembering to check — the machine enforces it.

### 6.4 Pull Requests and code review

A Pull Request proposes merging your branch into `main`. It's where review happens and where CI runs. A good PR is small, has a clear title and description explaining *why*, and links any related issue.

When reviewing (or being reviewed), focus on substance: correctness, readability, missing tests, and edge cases — not formatting, which the linter already handles. Review is how knowledge spreads through a team and how bugs get caught before they ship. Treat comments as help, not criticism.

---

## 7. Testing

Tests are code that checks your code. They're what let you change things fearlessly: make an edit, run the tests, and know in seconds whether you broke anything. Without them, every change is a gamble. With them, refactoring becomes safe and routine.

### 7.1 The testing pyramid

Think in three layers, with most of your tests at the bottom:

- **Unit tests** (many, fast): test one function or class in isolation. Our `service` and `repository` tests are unit tests. They run in milliseconds and pinpoint exactly what broke.
- **Integration tests** (some): test that pieces work together — e.g. the API layer calling the real service and repository. Our API tests are these.
- **End-to-end tests** (few, slow): drive the whole running system like a user would. Valuable but slow and brittle, so keep them few.

The shape is a pyramid because fast, focused tests give you the best feedback per second. If you only ever write one kind, write unit tests.

### 7.2 Testing the service (unit tests)

Because the service has no framework dependencies, testing it is pure, simple Python.

```python
# path: tests/test_service.py
import pytest

from tasks_api.models import Status, TaskCreate
from tasks_api.repository import InMemoryTaskRepository, TaskNotFoundError
from tasks_api.service import TaskService


@pytest.fixture
def service() -> TaskService:
    """A fresh service (and empty repo) for every test.

    Fixtures give each test isolated state, so tests never leak into
    each other and can run in any order.
    """
    return TaskService(InMemoryTaskRepository())


def test_create_task_returns_task_with_id(service: TaskService) -> None:
    task = service.create_task(TaskCreate(title="Write tests"))
    assert task.id == 1
    assert task.title == "Write tests"
    assert task.status is Status.TODO


def test_create_task_strips_whitespace(service: TaskService) -> None:
    task = service.create_task(TaskCreate(title="  padded  "))
    assert task.title == "padded"


def test_advance_status_moves_through_states(service: TaskService) -> None:
    task = service.create_task(TaskCreate(title="Ship it"))
    assert service.advance_status(task.id).status is Status.IN_PROGRESS
    assert service.advance_status(task.id).status is Status.DONE
    # Advancing a done task is a no-op, not an error.
    assert service.advance_status(task.id).status is Status.DONE


def test_get_missing_task_raises(service: TaskService) -> None:
    with pytest.raises(TaskNotFoundError):
        service.get_task(999)
```

Notice the pattern each test follows — **Arrange, Act, Assert**: set up the situation, do the one thing under test, assert the outcome. And notice we test *behaviour and edge cases* (stripping whitespace, advancing past the final state, missing IDs), not just the happy path. The edge cases are where bugs live.

### 7.3 Testing the API (integration tests)

FastAPI ships a test client that runs requests against the app without a real server.

```python
# path: tests/test_api.py
from fastapi.testclient import TestClient

from tasks_api.main import app

client = TestClient(app)


def test_health() -> None:
    resp = client.get("/health")
    assert resp.status_code == 200
    assert resp.json() == {"status": "ok"}


def test_create_and_fetch_task() -> None:
    created = client.post("/tasks", json={"title": "Learn Docker"})
    assert created.status_code == 201
    task_id = created.json()["id"]

    fetched = client.get(f"/tasks/{task_id}")
    assert fetched.status_code == 200
    assert fetched.json()["title"] == "Learn Docker"


def test_get_unknown_task_returns_404() -> None:
    resp = client.get("/tasks/999999")
    assert resp.status_code == 404


def test_create_task_rejects_empty_title() -> None:
    resp = client.post("/tasks", json={"title": ""})
    assert resp.status_code == 422   # validation error from the model
```

### 7.4 Running tests and reading coverage

```bash
pytest                    # runs everything (config in pyproject.toml)
pytest tests/test_api.py  # just one file
pytest -k advance         # only tests whose name matches "advance"
pytest -x                 # stop at the first failure
```

Because we configured `--cov` in `pyproject.toml`, you'll see a coverage report showing which lines your tests exercised. **Coverage is a guide, not a target.** 100% coverage of trivial code proves nothing; 80% coverage that hits the tricky logic and edge cases is far more valuable. Use the report to find untested branches, not to chase a number.

### 7.5 A word on Test-Driven Development

TDD means writing the test *before* the code: write a failing test, write just enough code to pass it, then refactor. You don't have to work this way always, but trying it teaches a valuable lesson — it forces you to design code that's easy to use and easy to test, which almost always means better-structured code. At minimum, write the test *alongside* the feature, never "later" (later rarely comes). When these fundamentals feel comfortable, section 14 takes testing further — doubles, property-based tests, real-database tests, and how tests power the whole pipeline.

---

## 8. Docker and containerisation

A container packages your app *and everything it needs to run* — the right Python version, the dependencies, the system libraries — into one portable image. That image runs identically on your laptop, a teammate's machine, and production. It's the definitive answer to "but it works on my machine."

### 8.1 The Dockerfile

A Dockerfile is a recipe for building an image. This one uses a **multi-stage build**: one stage installs dependencies, and a second, slimmer stage copies in only what's needed to run. The result is a smaller, more secure final image.

```dockerfile
# path: Dockerfile
# ---- Stage 1: build/install dependencies ----
FROM python:3.11-slim AS builder

WORKDIR /app

# Copy only dependency metadata first. This layer is cached and only
# rebuilds when dependencies change — a big speed win on repeat builds.
COPY pyproject.toml ./
COPY src ./src

# Install into a virtual environment we can copy to the next stage.
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
RUN pip install --no-cache-dir .

# ---- Stage 2: the lean runtime image ----
FROM python:3.11-slim AS runtime

# Run as a non-root user. Never run containers as root in production —
# it limits the damage if the app is ever compromised.
RUN useradd --create-home --uid 1000 appuser
WORKDIR /app

# Copy just the installed environment and source from the builder stage.
COPY --from=builder /opt/venv /opt/venv
COPY --from=builder /app/src ./src
ENV PATH="/opt/venv/bin:$PATH"

USER appuser
EXPOSE 8000

# A health check lets Docker/orchestrators know if the app is alive.
HEALTHCHECK --interval=30s --timeout=3s \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"

CMD ["uvicorn", "tasks_api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 8.2 The `.dockerignore`

Just like `.gitignore`, this keeps junk out of your image — making builds faster and images smaller, and preventing secrets from leaking in.

```dockerignore
# path: .dockerignore
.venv/
__pycache__/
*.pyc
.git/
.github/
tests/
.env
.pytest_cache/
.mypy_cache/
.ruff_cache/
htmlcov/
```

### 8.3 Build and run

```bash
docker build -t tasks-api:latest .
docker run --rm -p 8000:8000 tasks-api:latest
# App is live at http://localhost:8000/health
```

`-p 8000:8000` maps the container's port to your machine; `--rm` cleans up when it stops.

### 8.4 docker-compose for local development

When your app grows to multiple services (an app plus a database, say), `docker-compose` runs them together with one command. Even for a single service it's a convenient, documented way to run things.

```yaml
# path: docker-compose.yml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - LOG_LEVEL=info
    # When you add a database later, it goes here as another service
    # and you list it under `depends_on`.
```

```bash
docker compose up --build   # build and start everything
docker compose down         # stop and remove
```

### 8.5 Image best practices, summarised

Use official **slim** base images pinned to a specific version (`python:3.11-slim`, never `python:latest` — "latest" makes builds unreproducible). Order Dockerfile steps from least- to most-frequently-changing so the cache does more work. Copy dependency files before source so dependency layers stay cached. Run as a non-root user. Keep the final image free of build tools and test code via multi-stage builds. A tidy Dockerfile is faster to build, smaller to ship, and safer to run.

---

## 9. CI/CD with GitHub Actions

**CI (Continuous Integration)** means every push automatically runs your checks — lint, type-check, tests — so problems are caught within minutes of being introduced. **CD (Continuous Delivery/Deployment)** means every change that passes those checks is automatically packaged and, optionally, released. Together they replace slow, error-prone manual steps with a fast, reliable machine.

GitHub Actions runs these pipelines. A pipeline is defined in a YAML file under `.github/workflows/`. It's made of **jobs** (which run in parallel by default), each containing **steps** (which run in order).

### 9.1 The core concepts

- **Workflow**: the whole automated process, triggered by an event.
- **Event / trigger**: what starts it — a `push`, a `pull_request`, a schedule, or a manual click.
- **Job**: a unit of work that runs on a fresh virtual machine ("runner").
- **Step**: a single command or a reusable **action** (a pre-packaged step, like `actions/checkout`).
- **Secret**: a sensitive value (token, password) stored encrypted in repo settings and injected at runtime, never written in the file.

### 9.2 The CI pipeline: lint, type-check, test

This workflow runs on every push and every pull request. It's what your branch protection rule (section 6.3) will require to pass before merging.

```yaml
# path: .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  quality:
    name: Lint, type-check, and test
    runs-on: ubuntu-latest

    steps:
      - name: Check out the code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: pip

      - name: Install dependencies
        run: pip install -e ".[dev]"

      - name: Lint and format check (ruff)
        run: |
          ruff check .
          ruff format --check .

      - name: Type-check (mypy)
        run: mypy src

      - name: Run tests with coverage
        run: pytest
```

Push this file, open a PR, and watch the checks run in the PR's "Checks" tab. If anything fails, the PR shows red and (with branch protection on) can't be merged until it's fixed. That's the whole point: broken code never reaches `main`.

### 9.3 The CD pipeline: build and publish a Docker image

Once tests pass on `main`, we build the Docker image and push it to **GitHub Container Registry (GHCR)** so it's ready to deploy. This job only runs after the quality job succeeds and only on `main`.

```yaml
# path: .github/workflows/release.yml
name: Release

on:
  push:
    branches: [main]

jobs:
  build-and-push:
    name: Build and publish image
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write   # allows pushing to GHCR

    steps:
      - name: Check out the code
        uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}   # provided automatically

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:latest
            ghcr.io/${{ github.repository }}:${{ github.sha }}
```

Two things worth noticing. First, `${{ secrets.GITHUB_TOKEN }}` is a credential GitHub creates automatically for each run — you don't set it up. For pushing to other registries (Docker Hub, Azure, AWS) you'd add your own secret under **Settings → Secrets and variables → Actions** and reference it the same way. Second, we tag the image with both `latest` and the exact commit SHA, so every image is traceable back to the precise code that built it.

### 9.4 Deploying

Where the image goes next depends on your host. The final step of a CD pipeline typically deploys the freshly-pushed image — to a cloud service, a Kubernetes cluster (section 13 covers Azure Kubernetes Service end to end), or a platform like Azure Container Apps (section 12.7), AWS ECS, Fly.io, or Render. That usually means adding a deploy job that authenticates to the platform (via a stored secret) and tells it to pull the new image tag. For a first project, deploying manually from the published image is completely fine; automate the deploy once the manual steps are boring and well-understood.

### 9.5 Environments and gated deploys

For real projects, use GitHub **Environments** (e.g. `staging` and `production`) to add rules: require a manual approval before deploying to production, restrict which branches can deploy, and scope secrets per environment. This gives you a safe promotion path — code flows automatically to staging, then to production only after a human clicks approve.

---

## 10. CI/CD with Azure DevOps

Azure DevOps is Microsoft's end-to-end platform. It covers the same ground as GitHub but organises it differently, and many companies (especially in enterprise and Microsoft-centric shops) use it. Learning both makes you portable. The good news: the *concepts* are identical — the vocabulary and YAML syntax just differ.

### 10.1 How Azure DevOps maps to what you already know

Azure DevOps bundles several services. The ones that matter here:

- **Azure Repos** — Git hosting, equivalent to GitHub repositories. (You can also point Azure Pipelines at a GitHub repo, which is common.)
- **Azure Pipelines** — the CI/CD engine, equivalent to GitHub Actions. Defined in a YAML file, conventionally `azure-pipelines.yml` at the repo root.
- **Azure Boards** — work-item and sprint tracking (issues, on steroids).
- **Azure Artifacts** — a package feed for build outputs and private packages.

The translation table, roughly:

| Concept | GitHub Actions | Azure Pipelines |
|---|---|---|
| Pipeline file location | `.github/workflows/*.yml` | `azure-pipelines.yml` (root) |
| Trigger | `on:` | `trigger:` / `pr:` |
| Job group | job | **stage** → **job** |
| A reusable step | "action" (`uses:`) | "task" (`- task: ...@version`) |
| Runner | `runs-on: ubuntu-latest` | `pool: { vmImage: 'ubuntu-latest' }` |
| Secret store | repo Secrets | **variable groups** / pipeline **secrets** |
| External auth | secret token | **service connection** |

The one genuinely new idea is the **service connection**: a securely-stored, reusable credential that lets a pipeline talk to an external system (a container registry, an Azure subscription, etc.). You create it once in project settings and reference it by name in the pipeline, so credentials never live in the YAML.

Azure Pipelines also introduces an extra grouping level — **stages** — above jobs. A typical pipeline has a `Build` stage and a `Deploy` stage, which makes multi-environment promotion natural.

### 10.2 The CI pipeline in Azure Pipelines

Here's the same lint / type-check / test pipeline as section 9.2, written for Azure DevOps.

```yaml
# path: azure-pipelines.yml
trigger:
  branches:
    include:
      - main

pr:
  branches:
    include:
      - main

pool:
  vmImage: 'ubuntu-latest'

stages:
  - stage: Quality
    displayName: 'Lint, type-check, and test'
    jobs:
      - job: checks
        steps:
          - task: UsePythonVersion@0
            inputs:
              versionSpec: '3.11'
            displayName: 'Use Python 3.11'

          - script: pip install -e ".[dev]"
            displayName: 'Install dependencies'

          - script: |
              ruff check .
              ruff format --check .
            displayName: 'Lint (ruff)'

          - script: mypy src
            displayName: 'Type-check (mypy)'

          - script: |
              pytest --junitxml=junit/test-results.xml \
                     --cov=tasks_api --cov-report=xml
            displayName: 'Run tests'

          # These two tasks surface test results and coverage in the
          # Azure DevOps UI as rich, browsable reports.
          - task: PublishTestResults@2
            condition: succeededOrFailed()
            inputs:
              testResultsFiles: 'junit/test-results.xml'
              testRunTitle: 'pytest results'

          - task: PublishCodeCoverageResults@2
            inputs:
              summaryFileLocation: 'coverage.xml'
```

A nice touch Azure gives you for free: the `PublishTestResults` and `PublishCodeCoverageResults` tasks turn your test output into graphical reports and trend charts in the pipeline UI. GitHub can do this too but needs extra actions; in Azure it's a built-in task.

### 10.3 Adding a build-and-push stage

Now a second stage that builds the Docker image and pushes it to a registry — using a **service connection** for credentials. This stage depends on the `Quality` stage, so it only runs if the checks passed. The `Docker@2` task handles login, build, and push in one.

```yaml
# Append this under `stages:` in azure-pipelines.yml

  - stage: BuildImage
    displayName: 'Build and push Docker image'
    dependsOn: Quality
    condition: succeeded()
    jobs:
      - job: docker
        steps:
          - task: Docker@2
            inputs:
              containerRegistry: 'my-registry-connection'  # a service connection you create
              repository: 'tasks-api'
              command: 'buildAndPush'
              Dockerfile: 'Dockerfile'
              tags: |
                latest
                $(Build.SourceVersion)
```

`$(Build.SourceVersion)` is Azure's built-in variable for the commit SHA — the same "tag every image with its commit" practice from section 9.3. `my-registry-connection` is the name of a service connection you set up under **Project Settings → Service connections** (choose Docker Registry, or Azure Container Registry if you're using Azure's own registry).

### 10.4 Secrets and variables in Azure

Three ways to handle configuration, in increasing security:

- **Pipeline variables** for non-sensitive values, defined in the YAML or the pipeline UI.
- **Secret variables** — mark a pipeline variable as secret in the UI and it's encrypted and masked in logs. Reference it as `$(mySecret)`.
- **Variable groups** (under **Library**) to share a set of variables across pipelines, optionally backed by **Azure Key Vault** so secrets live in a dedicated vault rather than the pipeline. This is the enterprise-grade approach.

Never hardcode a secret in `azure-pipelines.yml`, exactly as with GitHub.

### 10.5 Deployment stages and environments

For deployment, Azure uses **environments** (defined under **Pipelines → Environments**) combined with a special `deployment` job type that records deployment history and supports approval gates. A production deploy stage looks like this:

```yaml
  - stage: DeployProd
    displayName: 'Deploy to production'
    dependsOn: BuildImage
    condition: succeeded()
    jobs:
      - deployment: deploy
        environment: 'production'   # approvals configured on this environment
        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo "Pull ghcr/acr image tag $(Build.SourceVersion) and roll out."
                  displayName: 'Release new version'
```

By attaching an **approval check** to the `production` environment (in its settings), Azure will pause the pipeline and wait for a designated person to approve before the deploy job runs — the same gated-promotion pattern as GitHub Environments in section 9.5.

### 10.6 GitHub Actions vs Azure DevOps — which to use?

Both do CI/CD well; the choice is usually dictated by where you already work. GitHub Actions is lighter to start, has a huge marketplace of community actions, and is the natural fit if your code is on GitHub. Azure DevOps shines in enterprise settings: fine-grained permissions, built-in test/coverage reporting, Boards for project management, and tight integration with the Azure cloud and Active Directory. The skills transfer directly — once you understand triggers, jobs, steps, secrets, and stages, you can read and write either.

---

## 11. The wider DevOps picture

CI/CD is the backbone, but "DevOps" — the practice of building, shipping, and running software as one continuous, automated flow — includes a few more pillars worth knowing. You don't need all of these on day one; treat this as a map of where to grow.

### 11.1 Observability: know what your app is doing in production

Once your app runs somewhere you can't see, you need it to tell you how it's doing. Three complementary signals:

- **Logs** — timestamped records of events. Use Python's `logging` module (not `print`), emit **structured** logs (key-value or JSON) so they're searchable, and never log secrets or personal data. Set the log level from an environment variable so you can turn up detail in production without a redeploy.
- **Metrics** — numbers over time: request rate, error rate, latency, resource use. Tools like Prometheus collect them and Grafana visualises them. Watch the "four golden signals": latency, traffic, errors, saturation.
- **Traces** — the path of a single request across services, invaluable once you have more than one service. OpenTelemetry is the vendor-neutral standard.

The goal is simple: when something breaks at 3am, you want to answer "what's wrong and where?" from your dashboards, not by guessing.

### 11.2 Infrastructure as Code (IaC)

Instead of clicking around a cloud console to create servers and databases, you *describe* your infrastructure in files and let a tool create it. **Terraform** (cloud-agnostic) and **Bicep/ARM** (Azure-native) are the common choices. The payoff mirrors why we use Git for code: your infrastructure becomes version-controlled, reviewable, reproducible, and destroyable/recreatable on demand. A staging environment identical to production stops being a fantasy. Section 12 covers Terraform on Azure in full, hands-on depth.

### 11.3 Security, baked in ("DevSecOps")

Security isn't a final gate; it's woven through the pipeline:

- **Dependency scanning** — tools like GitHub's Dependabot or `pip-audit` flag known vulnerabilities in your dependencies and open PRs to bump them. Add `pip-audit` as a CI step.
- **Secret scanning** — detects credentials accidentally committed. GitHub does this automatically; enable it.
- **Static analysis (SAST)** — scans your own code for security anti-patterns (e.g. `bandit` for Python).
- **Least privilege** — give pipelines, containers, and service connections only the permissions they truly need. Our non-root container and scoped `packages: write` permission are small examples of this principle.

### 11.4 The Twelve-Factor App

If you read one thing beyond this manual, read [The Twelve-Factor App](https://12factor.net/). It's a concise, battle-tested set of principles for building software that deploys and scales cleanly in the cloud: store config in the environment, treat backing services as attached resources, keep processes stateless, and so on. Much of what this manual recommends is a concrete application of those factors.

---

## 12. Infrastructure as Code with Terraform on Azure

Section 11.2 introduced the idea of Infrastructure as Code; this section makes it real. We'll use **Terraform** to describe the Azure infrastructure that runs `tasks-api` — a container registry to hold our Docker image and a Container App to run it — entirely in version-controlled files, and then wire Terraform into the same CI/CD pipelines from sections 9 and 10.

The payoff is the same one Git gives your code: infrastructure that is reviewable in a PR, reproducible on demand, and recoverable when something goes wrong. Clicking around the Azure Portal ("ClickOps") works once; it doesn't scale, can't be reviewed, and can't be repeated identically for a staging environment. Terraform fixes all three.

### 12.1 The mental model

Terraform is **declarative**: you describe the *desired end state* ("one resource group, one registry, one container app with these settings"), and Terraform figures out the create/update/delete operations needed to get there. You never write "create a VM" as an imperative step; you write "a VM exists," and Terraform makes it true.

Three pieces make this work:

- **Configuration** — your `.tf` files, written in HCL (HashiCorp Configuration Language). This is the desired state, and it lives in Git.
- **State** — a file (`terraform.tfstate`) where Terraform records what it actually created, including real resource IDs. State is how Terraform maps "the container app in my config" to "container app `/subscriptions/.../abc123` in Azure." It is precious and often contains secrets — more on handling it properly in 12.6.
- **Providers** — plugins that teach Terraform how to talk to a platform. For Azure, that's the `azurerm` provider, which translates your HCL into Azure Resource Manager API calls.

The workflow is always the same loop: edit config → `terraform plan` (a dry run showing exactly what would change) → review the plan → `terraform apply`. The plan step is the heart of it: like a `git diff` for infrastructure, it means you *see* every change before it happens. Professionals never apply without reading the plan.

### 12.2 Install and authenticate

You need two tools: the **Azure CLI** (`az`) for authentication, and **Terraform** itself.

```bash
# Azure CLI — see https://learn.microsoft.com/cli/azure/install-azure-cli for your OS
# macOS:            brew install azure-cli
# Ubuntu/Debian:    curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Terraform — https://developer.hashicorp.com/terraform/install
# macOS:            brew tap hashicorp/tap && brew install hashicorp/tap/terraform

# Verify
az version
terraform version
```

For local development, authenticate interactively and pick your subscription:

```bash
az login
az account list --output table
az account set --subscription "<your-subscription-id>"
```

Terraform's `azurerm` provider automatically uses your Azure CLI login when you run it locally. In CI, humans can't log in interactively — pipelines authenticate with a **service principal** or (better) **OIDC federated credentials**, covered in 12.8. The rule mirrors section 4's config principle: credentials come from the environment, never from the files.

### 12.3 Project layout

Infrastructure code lives in the same repository as the app, in its own directory. Add this to the `tasks-api` layout from section 2.3:

```
tasks-api/
├── infra/
│   ├── main.tf          # the resources themselves
│   ├── variables.tf     # inputs (environment name, region, ...)
│   ├── outputs.tf       # values to surface after apply (URLs, names)
│   ├── providers.tf     # terraform + provider version pins, backend
│   └── envs/
│       ├── dev.tfvars   # per-environment variable values
│       └── prod.tfvars
└── ... (everything from before)
```

Splitting into these files is convention, not requirement — Terraform reads every `.tf` file in the directory — but the convention makes any Terraform project instantly navigable, exactly like the src layout does for Python.

Add Terraform's junk and secrets to `.gitignore` immediately:

```gitignore
# Append to .gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
crash.log
# local-only variable overrides (may contain secrets)
*.auto.tfvars
override.tf
```

Note that `envs/*.tfvars` above *are* committed — they hold non-sensitive per-environment settings like region and instance size. Anything secret goes through environment variables or a vault, never a committed file.

### 12.4 Providers, versions, and your first resource

Pin everything. An unpinned provider is the `python:latest` mistake from section 8.5 all over again — your infrastructure code should build the same way next year as it does today.

```hcl
# path: infra/providers.tf
terraform {
  required_version = ">= 1.7"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"   # allow 4.x patch/minor updates, never 5.x
    }
  }

  # The backend (remote state) goes here — added in 12.6.
}

provider "azurerm" {
  features {}
  # With azurerm 4.x, set the subscription via the ARM_SUBSCRIPTION_ID
  # environment variable rather than hardcoding it here.
}
```

Now the smallest possible piece of real infrastructure — a resource group, which in Azure is the container that holds and life-cycles everything else:

```hcl
# path: infra/main.tf
resource "azurerm_resource_group" "main" {
  name     = "rg-tasks-api-${var.environment}"
  location = var.location

  tags = local.common_tags
}
```

Read the anatomy: `resource` is the block type; `"azurerm_resource_group"` is *what kind* of thing; `"main"` is *your local name* for referring to it from other blocks (as `azurerm_resource_group.main`). The local name never appears in Azure — only `name` does.

### 12.5 Variables, locals, and outputs

Hardcoded values make config single-use. Variables make it reusable across environments; outputs surface the values you need after creation; locals compute values used in several places.

```hcl
# path: infra/variables.tf
variable "environment" {
  description = "Deployment environment (dev, prod)."
  type        = string

  validation {
    condition     = contains(["dev", "prod"], var.environment)
    error_message = "environment must be 'dev' or 'prod'."
  }
}

variable "location" {
  description = "Azure region for all resources."
  type        = string
  default     = "westeurope"
}

variable "image_tag" {
  description = "Tag of the tasks-api image to deploy (a git SHA, from CD)."
  type        = string
  default     = "latest"
}

locals {
  # One place to define tags every resource gets. Tags are how you
  # answer "who owns this and what does it cost?" six months from now.
  common_tags = {
    project     = "tasks-api"
    environment = var.environment
    managed_by  = "terraform"
  }
}
```

```hcl
# path: infra/outputs.tf
output "app_url" {
  description = "Public URL of the deployed API."
  value       = "https://${azurerm_container_app.api.ingress[0].fqdn}"
}

output "acr_login_server" {
  description = "Registry hostname to push images to."
  value       = azurerm_container_registry.main.login_server
}
```

Per-environment values live in the committed `tfvars` files:

```hcl
# path: infra/envs/dev.tfvars
environment = "dev"
location    = "westeurope"
```

```hcl
# path: infra/envs/prod.tfvars
environment = "prod"
location    = "westeurope"
```

### 12.6 State, done properly: a remote backend in Azure Storage

By default Terraform writes `terraform.tfstate` next to your config. That's fine for five minutes of experimenting and wrong for everything else: state on one laptop means nobody else (including CI) can safely run Terraform, and losing the file means Terraform forgets what it manages. State can also contain secrets, which must never land in Git.

The fix is a **remote backend**: state stored in an Azure Storage container, shared by everyone and by CI, with **locking** (via blob leases) so two `apply` runs can't corrupt it by writing at once.

The backend itself is the one thing you bootstrap manually (or with a separate tiny Terraform config) — a chicken-and-egg necessity:

```bash
# One-time bootstrap of the state storage
az group create --name rg-tfstate --location westeurope

az storage account create \
  --name sttasksapitfstate \
  --resource-group rg-tfstate \
  --location westeurope \
  --sku Standard_LRS \
  --allow-blob-public-access false

az storage container create \
  --name tfstate \
  --account-name sttasksapitfstate
```

Then point Terraform at it inside the `terraform` block in `providers.tf`:

```hcl
# Add inside the terraform { } block in infra/providers.tf
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "sttasksapitfstate"
    container_name       = "tfstate"
    # `key` (the state file name) is deliberately not set here — see below.
  }
```

One wrinkle: backend blocks can't use variables. The standard pattern is therefore to leave `key` out of the file and supply it at init time, giving each environment its own state file:

```bash
terraform init -backend-config="key=tasks-api.dev.tfstate"
```

Rules for state that are never worth breaking: never edit the state file by hand; never commit it; and use `terraform state` subcommands (`list`, `show`, `mv`, `rm`) when you need to inspect or repair it.

### 12.7 The real infrastructure for `tasks-api`

Now the full stack: a container registry (ACR) that the CD pipeline from section 9.3/10.3 pushes to, and an **Azure Container App** that runs the image — a serverless container platform that gives you HTTPS ingress, scaling, and health-check integration without managing servers — and section 13 shows the Kubernetes alternative for when a single managed service isn't enough. Note how the Container App pulls from ACR using a **managed identity** and a role assignment instead of a password: least privilege, no secret to leak or rotate.

```hcl
# path: infra/main.tf  (continuing below the resource group)

resource "azurerm_container_registry" "main" {
  # ACR names must be globally unique, lowercase alphanumeric.
  name                = "acrtasksapi${var.environment}"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  sku                 = "Basic"
  admin_enabled       = false   # we use managed identity, not admin passwords
  tags                = local.common_tags
}

# Container Apps need a Log Analytics workspace — logs and metrics
# from section 11.1 land here for free.
resource "azurerm_log_analytics_workspace" "main" {
  name                = "log-tasks-api-${var.environment}"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  sku                 = "PerGB2018"
  retention_in_days   = 30
  tags                = local.common_tags
}

resource "azurerm_container_app_environment" "main" {
  name                       = "cae-tasks-api-${var.environment}"
  resource_group_name        = azurerm_resource_group.main.name
  location                   = azurerm_resource_group.main.location
  log_analytics_workspace_id = azurerm_log_analytics_workspace.main.id
  tags                       = local.common_tags
}

resource "azurerm_user_assigned_identity" "app" {
  name                = "id-tasks-api-${var.environment}"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  tags                = local.common_tags
}

# Grant the app's identity permission to pull images — and nothing more.
resource "azurerm_role_assignment" "acr_pull" {
  scope                = azurerm_container_registry.main.id
  role_definition_name = "AcrPull"
  principal_id         = azurerm_user_assigned_identity.app.principal_id
}

resource "azurerm_container_app" "api" {
  name                         = "ca-tasks-api-${var.environment}"
  resource_group_name          = azurerm_resource_group.main.name
  container_app_environment_id = azurerm_container_app_environment.main.id
  revision_mode                = "Single"
  tags                         = local.common_tags

  identity {
    type         = "UserAssigned"
    identity_ids = [azurerm_user_assigned_identity.app.id]
  }

  registry {
    server   = azurerm_container_registry.main.login_server
    identity = azurerm_user_assigned_identity.app.id
  }

  ingress {
    external_enabled = true
    target_port      = 8000          # the port our Dockerfile EXPOSEs
    traffic_weight {
      latest_revision = true
      percentage      = 100
    }
  }

  template {
    min_replicas = var.environment == "prod" ? 1 : 0  # dev scales to zero = free when idle
    max_replicas = 3

    container {
      name   = "tasks-api"
      image  = "${azurerm_container_registry.main.login_server}/tasks-api:${var.image_tag}"
      cpu    = 0.25
      memory = "0.5Gi"

      env {
        name  = "LOG_LEVEL"
        value = var.environment == "prod" ? "info" : "debug"
      }

      # Wire Azure's health probing to the /health endpoint from section 3.4.
      liveness_probe {
        transport = "HTTP"
        path      = "/health"
        port      = 8000
      }
    }
  }

  depends_on = [azurerm_role_assignment.acr_pull]
}
```

Two things to internalise from this file. First, **references create the dependency graph**: because the container app references `azurerm_container_registry.main.login_server`, Terraform knows the registry must exist first — you almost never need an explicit `depends_on` (the one above exists because the *role assignment* isn't referenced anywhere, only required). Second, notice how much this resembles the layering of the app itself: each resource does one job and connects to the others through explicit interfaces.

### 12.8 The core workflow, end to end

```bash
cd infra

# One-time per machine/checkout: download providers, connect the backend
terraform init -backend-config="key=tasks-api.dev.tfstate"

# The everyday loop
terraform fmt            # auto-format, like ruff format for HCL
terraform validate       # catch syntax and type errors, like mypy
terraform plan -var-file=envs/dev.tfvars -out=dev.tfplan
# ...READ the plan: it lists every resource to add (+), change (~), destroy (-)...
terraform apply dev.tfplan

# Inspect what exists
terraform state list
terraform output app_url

# Tear an environment down completely (dev/experiments — glorious; prod — career-limiting)
terraform destroy -var-file=envs/dev.tfvars
```

Applying a saved plan file (`-out` then `apply <file>`) rather than a fresh `apply` guarantees that what runs is *exactly* what you reviewed — the same reasoning as tagging images with a commit SHA in section 9.3. Treat plan symbols with appropriate fear: `~` changes in place, but some attribute changes force **destroy-and-recreate** (shown as `-/+`), which for a database means data loss. The plan always tells you; the discipline is reading it.

If a resource already exists in Azure (created by hand before you adopted Terraform), don't recreate it — adopt it with `terraform import`, then write matching config until `plan` shows no changes. And when someone changes something in the Portal behind Terraform's back, the next `plan` reveals the **drift** and offers to put it back — one more reason the config in Git is the single source of truth.

### 12.9 Modules: the functions of infrastructure

When you find yourself copy-pasting the same group of resources (say, the whole "container app + identity + role assignment" cluster for a second service), extract a **module** — a reusable folder of Terraform config with its own variables and outputs, called like a function:

```hcl
module "api" {
  source      = "./modules/container-app"
  name        = "tasks-api"
  environment = var.environment
  image       = "${azurerm_container_registry.main.login_server}/tasks-api:${var.image_tag}"
  port        = 8000
}
```

The Terraform Registry (registry.terraform.io) hosts community modules, including the Microsoft-maintained **Azure Verified Modules** — worth checking before writing something complex yourself. But apply section 4's abstraction rule here too: don't modularise on day one. Tolerate a little duplication until the pattern is clearly repeated, then extract. A premature module is the wrong abstraction with more moving parts.

For environments, prefer the simple mechanism you've already seen — one state file per environment plus `tfvars` files — over Terraform *workspaces*, which hide which environment you're pointed at and make it easy to apply dev changes to prod. Explicit beats clever.

### 12.10 Terraform in the pipeline

Manual `apply` from a laptop has the same problems as manual deploys: it depends on one person's setup and discipline. The professional pattern maps perfectly onto the PR workflow from sections 6 and 9:

- On **pull requests** touching `infra/`: run `fmt -check`, `validate`, and `plan`, so reviewers see the infrastructure diff alongside the code diff.
- On **merge to `main`**: run `apply`, gated by an environment approval for production.

**GitHub Actions**, authenticating with OIDC federated credentials (no long-lived secret stored anywhere — GitHub proves its identity to Azure per-run):

```yaml
# path: .github/workflows/infra.yml
name: Infrastructure

on:
  pull_request:
    paths: ["infra/**"]
  push:
    branches: [main]
    paths: ["infra/**"]

permissions:
  id-token: write   # required for OIDC login to Azure
  contents: read

env:
  ARM_USE_OIDC:         true
  ARM_CLIENT_ID:        ${{ secrets.AZURE_CLIENT_ID }}
  ARM_TENANT_ID:        ${{ secrets.AZURE_TENANT_ID }}
  ARM_SUBSCRIPTION_ID:  ${{ secrets.AZURE_SUBSCRIPTION_ID }}

jobs:
  plan:
    runs-on: ubuntu-latest
    defaults: { run: { working-directory: infra } }
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3

      - name: Init
        run: terraform init -backend-config="key=tasks-api.prod.tfstate"

      - name: Format & validate
        run: |
          terraform fmt -check -recursive
          terraform validate

      - name: Plan
        run: terraform plan -var-file=envs/prod.tfvars -out=tf.plan

      - name: Upload plan
        uses: actions/upload-artifact@v4
        with: { name: tfplan, path: infra/tf.plan }

  apply:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    needs: plan
    runs-on: ubuntu-latest
    environment: production        # approval gate, exactly as in section 9.5
    defaults: { run: { working-directory: infra } }
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - name: Init
        run: terraform init -backend-config="key=tasks-api.prod.tfstate"
      - uses: actions/download-artifact@v4
        with: { name: tfplan, path: infra }
      - name: Apply the reviewed plan
        run: terraform apply tf.plan
```

The `AZURE_CLIENT_ID` here belongs to a Microsoft Entra app registration with a *federated credential* trusting your repo, granted (least privilege again) `Contributor` scoped to only the resource groups it manages.

**Azure Pipelines** achieves the same with a service connection — the credential concept you already met in section 10.1. Using an Azure Resource Manager service connection (ideally with workload identity federation), a stage looks like:

```yaml
# Append under `stages:` in azure-pipelines.yml
  - stage: Infra
    displayName: 'Terraform plan & apply'
    jobs:
      - deployment: terraform
        environment: 'production'      # approval configured on the environment
        pool: { vmImage: 'ubuntu-latest' }
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self
                - task: AzureCLI@2
                  displayName: 'terraform plan & apply'
                  inputs:
                    azureSubscription: 'my-azure-connection'   # the service connection
                    scriptType: 'bash'
                    addSpnToEnvironment: true
                    scriptLocation: 'inlineScript'
                    inlineScript: |
                      export ARM_CLIENT_ID=$servicePrincipalId
                      export ARM_OIDC_TOKEN=$idToken
                      export ARM_USE_OIDC=true
                      export ARM_TENANT_ID=$tenantId
                      export ARM_SUBSCRIPTION_ID=$(az account show --query id -o tsv)
                      cd infra
                      terraform init -backend-config="key=tasks-api.prod.tfstate"
                      terraform plan -var-file=envs/prod.tfvars -out=tf.plan
                      terraform apply tf.plan
```

Finally, connect the two pipelines: the CD workflow from 9.3 pushes `tasks-api:<git-sha>` to ACR, and deploying a new version is simply running the infra pipeline with `image_tag` set to that SHA (a `workflow_dispatch` input or pipeline variable). Code and infrastructure now flow through the same reviewed, automated, approval-gated path.

### 12.11 Terraform best practices, summarised

Most of these are the manual's existing principles wearing infrastructure clothes:

**Everything in Git, everything through PRs.** Infrastructure changes get the same review, CI checks, and history as code. `terraform fmt` and `validate` in CI are ruff and mypy for HCL; add `tflint` and a security scanner like `checkov` or `trivy` as the IaC analogue of section 11.3's SAST.

**Pin versions** — Terraform itself, providers, module sources — and commit the `.terraform.lock.hcl` file Terraform generates, which pins exact provider builds the way a lockfile pins packages.

**Guard the state.** Remote backend with locking, never committed, never hand-edited, backed up (Azure Storage versioning is one checkbox). Restrict who can read it: state contains every attribute of every resource, secrets included.

**No secrets in config or `tfvars`.** Pass them as `TF_VAR_*` environment variables from the pipeline's secret store, or better, have Terraform create resources that read from **Azure Key Vault** at runtime so secrets never transit the pipeline at all. Mark sensitive variables and outputs with `sensitive = true` so they're redacted from logs.

**Small, frequent changes.** A plan touching three resources is reviewable; a plan touching sixty is a gamble. The small-branches rule from section 5.5 applies verbatim.

**Read every plan, fear `-/+`.** Especially before approving a production apply. Protect irreplaceable resources (databases, storage with data) with a `lifecycle { prevent_destroy = true }` block, which makes Terraform refuse to destroy them even if the plan implies it.

**One source of truth.** Once Terraform manages something, nobody changes it in the Portal. Drift detection (a scheduled pipeline running `terraform plan` and alerting on differences) keeps everyone honest.

### 12.12 Where Terraform sits in the DevOps picture

Zoom out and the whole system from this manual clicks together into one flow. Code and infrastructure live in the same repository, both changed through small branches and reviewed PRs (sections 5–6). CI proves the code works (7, 9.2, 10.2); CD packages it into a traceable image (8, 9.3, 10.3); Terraform declares the environment that runs it and is applied through the same gated pipelines (this section); observability tells you how it's behaving once live (11.1); and because every environment is just config plus variables, a production-identical staging environment — or a full disaster-recovery rebuild — is one `apply` away. That is DevOps in practice: not a job title or a toolset, but the point where *everything* about your system is code — reviewed, tested, versioned, and shipped by machines you trust.

---

## 13. Running containers at scale: Kubernetes on Azure (AKS)

In section 12.7 we deployed `tasks-api` to **Azure Container Apps** — a serverless container platform that handles ingress, scaling, and health checks for you. For a single service, that is the right answer, and you should not move off it without a reason. This section is about the next tier up: **Kubernetes**, the industry-standard container orchestrator, run on Azure as a managed service (**AKS**). Crucially, we don't start over — the cluster is provisioned with the same Terraform, the same remote state, and the same ACR from section 12. Kubernetes becomes just another set of resources in `infra/` and another gated pipeline stage.

### 13.1 When to reach for Kubernetes (and when not)

Complexity is the enemy (section 1), and Kubernetes is a large increase in complexity: more moving parts, more concepts, more that can go wrong at 3am. So adopt it deliberately, against real need, not because it's fashionable.

Stay on Container Apps (or App Service, Fly.io, Render) when you're running one service, or a handful with simple needs — you get most of the benefit for a fraction of the operational cost. Reach for Kubernetes when you have *many* services to run together with complex networking between them; when you need fine-grained control over scheduling, rollout strategy, and resource isolation; when you want a portable platform that runs identically across clouds and on-prem; or when your organisation has standardised on it and the ecosystem (service meshes, operators, GitOps tooling) is the point. Learn it regardless — it's the common language of running containers at scale — but let the decision to *run* it be earned.

The good news, and a theme of this whole manual: nothing you already built is wasted. The same image, tagged by commit SHA (section 9.3); the same `/health` endpoint (section 3.4); the same non-root container (section 8.1); the same ACR and Terraform workflow (section 12). Kubernetes is a new *runtime*, not a new project.

### 13.2 The mental model: desired state and reconciliation

One idea makes Kubernetes click, and you've already met it in Terraform: **you declare the state you want, and the system works continuously to make reality match.** You never tell Kubernetes "start a container." You tell it "I want three replicas of this image, reachable on port 8000," and a control loop keeps that true — restarting crashed containers, replacing dead nodes, rescheduling work. Terraform reconciles *infrastructure* to your `.tf` files; Kubernetes reconciles *running workloads* to your manifests. Same philosophy, different layer.

A cluster has two halves:

- **The control plane** — the brain. It holds desired state (in `etcd`), serves the API you talk to, and runs the controllers and scheduler that do the reconciling. On AKS, Microsoft runs and manages this for you; you never touch it directly.
- **The nodes** — the worker VMs where your containers actually run, grouped into **node pools**. Each node runs a `kubelet` (the agent talking to the control plane) and a container runtime.

You interact with the cluster almost entirely by sending declarative YAML to the API server with `kubectl`. Your job is good manifests, kept in Git; the reconciler does the rest.

### 13.3 The objects you'll actually use

Kubernetes has dozens of object types; a handful gets you a long way. Here are the ones this section uses and how each maps onto `tasks-api`:

| Object | What it is | For `tasks-api` |
|---|---|---|
| **Pod** | The smallest unit — one or more containers sharing a network/storage context. You rarely create these directly. | One running instance of the container. |
| **Deployment** | Declares *how many* Pods of an image you want; manages rollouts and self-healing. | Keeps N replicas alive; does zero-downtime updates. |
| **Service** | A stable network identity and load balancer in front of a changing set of Pods. | Routes traffic to healthy Pods. |
| **Ingress** | HTTP(S) routing from outside the cluster to Services, with one entry point and TLS. | Exposes the API at a hostname. |
| **Namespace** | A logical partition of the cluster, for isolation and per-environment separation. | The app gets its own namespace. |
| **ConfigMap** | Non-secret configuration injected as env vars or files. | `LOG_LEVEL` and similar. |
| **Secret** | Like a ConfigMap, but for sensitive values — ideally sourced from a vault. | Connection strings, keys — never hardcoded. |
| **HorizontalPodAutoscaler** | Adjusts the replica count automatically based on load. | Scales up under CPU pressure, back down when idle. |

The pattern to internalise: a **Deployment** supervises **Pods**; a **Service** gives those Pods a stable address; an **Ingress** exposes the Service publicly. Every one of them is a YAML file kept in Git next to the code — the same "everything is reviewed config" discipline as Terraform.

### 13.4 Provisioning the cluster with Terraform

Rather than teach Terraform again, we extend the `infra/` project from section 12. The provider pins (12.4), the remote state backend (12.6), the resource group, ACR, and Log Analytics workspace (12.7), the variables and `local.common_tags` (12.5), and the `plan -out` / `apply` workflow (12.8) are all reused unchanged. We add one file for the cluster.

```
tasks-api/
└── infra/
    ├── main.tf          # resource group, ACR, Log Analytics (from §12.7)
    ├── aks.tf           # NEW: the AKS cluster + ACR pull permission
    ├── variables.tf     # + node pool sizing (below)
    ├── outputs.tf       # + cluster name (below)
    ├── providers.tf
    └── envs/
```

First, a few new inputs. Add to `variables.tf`:

```hcl
# Append to infra/variables.tf
variable "aks_node_vm_size" {
  description = "VM size for the AKS node pool."
  type        = string
  default     = "Standard_B2s"   # cheap; fine for learning. Size up for real load.
}

variable "aks_node_min_count" {
  type    = number
  default = 1
}

variable "aks_node_max_count" {
  type    = number
  default = 3
}
```

Now the cluster itself. Note how little of this is new: it references the **existing** resource group and Log Analytics workspace, tags itself with the **existing** `local.common_tags`, and — the key line — grants its **kubelet identity** the `AcrPull` role on the **existing** ACR, so nodes pull images with a managed identity and no password. This is the exact least-privilege pattern the Container App used in 12.7, applied to the cluster.

```hcl
# path: infra/aks.tf
resource "azurerm_kubernetes_cluster" "main" {
  name                = "aks-tasks-api-${var.environment}"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  dns_prefix          = "tasksapi-${var.environment}"
  tags                = local.common_tags

  default_node_pool {
    name                   = "system"
    vm_size                = var.aks_node_vm_size
    auto_scaling_enabled   = true     # azurerm 4.x name (was enable_auto_scaling)
    min_count              = var.aks_node_min_count
    max_count              = var.aks_node_max_count
    node_public_ip_enabled = false
    # With autoscaling on, don't manage node_count here — the autoscaler owns it.

    upgrade_settings {
      max_surge = "10%"
    }
  }

  # System-assigned managed identity: Azure creates and rotates it. No secrets.
  identity {
    type = "SystemAssigned"
  }

  # Ship cluster and container logs/metrics to the Log Analytics workspace
  # created in 12.7 — the observability sink from section 11.1, reused.
  oms_agent {
    log_analytics_workspace_id = azurerm_log_analytics_workspace.main.id
  }
}

# Let the cluster pull from ACR: grant its kubelet identity AcrPull.
# This replaces `az aks update --attach-acr` entirely — it's just config.
resource "azurerm_role_assignment" "aks_acr_pull" {
  scope                            = azurerm_container_registry.main.id
  role_definition_name             = "AcrPull"
  principal_id                     = azurerm_kubernetes_cluster.main.kubelet_identity[0].object_id
  skip_service_principal_aad_check = true   # avoids a replication race on a fresh identity
}
```

Surface the cluster name for later commands and the pipeline. Add to `outputs.tf` (the `acr_login_server` output from 12.5 already gives you the registry):

```hcl
# Append to infra/outputs.tf
output "aks_cluster_name" {
  description = "Name of the AKS cluster."
  value       = azurerm_kubernetes_cluster.main.name
}
```

Apply it through the identical workflow from 12.8 — same backend, same plan-then-apply discipline:

```bash
cd infra
terraform init -backend-config="key=tasks-api.dev.tfstate"   # same remote state
terraform fmt && terraform validate
terraform plan -var-file=envs/dev.tfvars -out=dev.tfplan     # READ the plan
terraform apply dev.tfplan                                   # cluster: a few minutes
```

> **Two honest notes.** First, you almost certainly wouldn't run *both* the Container App (12.7) and AKS for the same service — pick one runtime, and delete or comment out the other, or gate them behind a variable. Second, unlike a Git repo, a running cluster **costs money every hour**: you pay for the node VMs (the AKS control plane is free on the default tier). Provision it to learn, then `terraform destroy` (13.13). The identity running `apply` needs rights to create role assignments (Owner, or User Access Administrator plus Contributor).

### 13.5 Connecting to the cluster

`kubectl` needs credentials, which Azure merges into your local `~/.kube/config` in one command, using the outputs you just created:

```bash
az login
az aks get-credentials \
  --resource-group "$(terraform -chdir=infra output -raw resource_group_name)" \
  --name "$(terraform -chdir=infra output -raw aks_cluster_name)"

kubectl config current-context     # confirm you're pointed at the right cluster
kubectl get nodes                  # nodes should show Ready
```

`Ready` nodes mean you're in. Every command below talks to this cluster.

### 13.6 Deploying `tasks-api`

The app's manifests live in a `k8s/` directory in the repo — as much a part of the project as the Dockerfile and the `infra/` folder:

```
tasks-api/
└── k8s/
    ├── namespace.yaml
    ├── configmap.yaml
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    └── hpa.yaml
```

**Namespace** — a little isolation from day one:

```yaml
# path: k8s/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: tasks-api
```

**The Deployment** is the important one, and notice how much of it is practices from earlier sections made concrete: it pulls the image **tagged by commit SHA** (section 9.3); runs as the **non-root `appuser`** baked into the image (section 8.1); and its **liveness and readiness probes hit `/health`** (section 3.4) — the same endpoint the Docker `HEALTHCHECK` and the Container App liveness probe used. Good design keeps paying out.

```yaml
# path: k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tasks-api
  namespace: tasks-api
  labels:
    app: tasks-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: tasks-api
  template:
    metadata:
      labels:
        app: tasks-api
    spec:
      containers:
        - name: tasks-api
          # <acr-login-server> comes from the terraform output; <sha> is the
          # git SHA from CD. The pipeline substitutes both (13.12).
          image: <acr-login-server>/tasks-api:<sha>
          ports:
            - containerPort: 8000
          envFrom:
            - configMapRef:
                name: tasks-api-config
          # requests = what the scheduler reserves; limits = the hard ceiling.
          # Always set both, or one noisy Pod can starve its neighbours — and
          # the autoscaler (13.9) can't work without a request to measure against.
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          # Liveness: is it alive? On failure, Kubernetes restarts the Pod.
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 15
          # Readiness: ready for traffic? On failure it's pulled from the
          # Service until it recovers — no restart, no dropped requests.
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 3
            periodSeconds: 10
          securityContext:
            runAsNonRoot: true
            runAsUser: 1000              # the appuser from our Dockerfile
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
```

**The Service** gives those ephemeral Pods one stable internal address:

```yaml
# path: k8s/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: tasks-api
  namespace: tasks-api
spec:
  type: ClusterIP          # internal only; the Ingress exposes it publicly (13.8)
  selector:
    app: tasks-api         # matches the Pod labels in the Deployment
  ports:
    - port: 80
      targetPort: 8000     # the container's port
```

Apply everything and watch the cluster converge on your desired state:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

kubectl get pods -n tasks-api -w     # watch Pending -> ContainerCreating -> Running
```

Three Pods reaching `Running` and passing readiness means you're live on Kubernetes.

### 13.7 Configuration and secrets

Configuration comes from the environment, never hardcoded (section 4) — the twelve-factor rule from 11.4. In Kubernetes that's **ConfigMaps** for plain settings and **Secrets** for sensitive ones, both injected as env vars:

```yaml
# path: k8s/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: tasks-api-config
  namespace: tasks-api
data:
  LOG_LEVEL: "info"
```

For secrets, **do not** commit a `Secret` manifest with real values — base64 is encoding, not encryption. Two better paths, mirroring the guidance in 12.11:

- **Simple:** create the Secret imperatively so the value never touches Git, then reference it with `envFrom` alongside the ConfigMap:
  ```bash
  kubectl create secret generic tasks-api-secrets \
    --namespace tasks-api \
    --from-literal=DATABASE_URL='postgresql://...'
  ```
- **Production-grade:** keep secrets in **Azure Key Vault** and mount them with the **Secrets Store CSI driver**, so Pods read them at runtime and nothing sensitive lives in a manifest or in `etcd`. This is the cluster-side twin of the Key Vault-backed approach for Terraform in 12.11.

### 13.8 Exposing the app to the world

Inside the cluster the Service is enough. To reach `tasks-api` from the internet, two options:

- **Quick:** set the Service `type: LoadBalancer`. Azure provisions a public IP pointing at your Pods. Fine for a demo; wasteful at scale (one IP per service).
- **Proper:** an **Ingress** — a single public entry point that routes by host/path to many Services and terminates TLS in one place. Install an ingress controller once (`ingress-nginx` is the common choice; AKS also offers a managed application-routing add-on), then declare routes:

```yaml
# path: k8s/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: tasks-api
  namespace: tasks-api
spec:
  ingressClassName: nginx
  rules:
    - host: tasks.example.com       # a DNS name pointed at the ingress public IP
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: tasks-api
                port:
                  number: 80
```

For real traffic, pair the Ingress with **cert-manager** to issue and auto-renew Let's Encrypt TLS certificates — HTTPS that never expires on you at 3am.

### 13.9 Scaling

Two independent axes, and Kubernetes handles both:

- **Pods** scale with a **HorizontalPodAutoscaler**, watching a metric (usually CPU) and adjusting the replica count. AKS ships the metrics-server it needs, so this works out of the box.
- **Nodes** scale with the **cluster autoscaler** — which you already enabled in Terraform (`auto_scaling_enabled`, `min_count`, `max_count`). When Pods can't be scheduled for lack of capacity, Azure adds a node; when nodes sit idle, it removes them.

```yaml
# path: k8s/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: tasks-api
  namespace: tasks-api
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: tasks-api
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70    # add Pods when average CPU crosses 70%
```

The HPA only works because the Deployment sets a CPU **request** — the percentage is measured against it. That's why setting requests (13.6) isn't optional busywork.

### 13.10 Rolling updates and rollbacks

Because a Deployment manages Pods declaratively, shipping a new version is just telling it about a new image. Kubernetes does a **rolling update** by default: bring up new Pods, wait for them to pass readiness, then retire the old ones — no downtime, and if the new Pods never become ready, the rollout stalls instead of taking the app down.

```bash
# Point the Deployment at the new image (the pipeline usually does this)
kubectl set image deployment/tasks-api \
  tasks-api=<acr-login-server>/tasks-api:<new-sha> \
  -n tasks-api

kubectl rollout status deployment/tasks-api -n tasks-api   # blocks until done/failed

# Something wrong? Roll back to the previous revision instantly.
kubectl rollout undo deployment/tasks-api -n tasks-api
```

Because every image is tagged with its commit SHA (section 9.3), a rollback is unambiguous — you know *exactly* which code each revision runs. That traceability is the whole reason we tag by SHA instead of reusing `latest`, the same argument as applying a saved Terraform plan in 12.8.

### 13.11 Seeing what the cluster is doing

When a Pod misbehaves, these are the cluster's equivalent of `git status` — reach for them constantly:

```bash
kubectl get pods -n tasks-api                  # status of every Pod
kubectl describe pod <pod-name> -n tasks-api   # events, probe failures, restart counts
kubectl logs <pod-name> -n tasks-api           # the app's own stdout/stderr
kubectl logs -f deployment/tasks-api -n tasks-api   # follow logs across all Pods
kubectl get events -n tasks-api --sort-by=.lastTimestamp
```

Because the Terraform enabled the OMS agent, all of this also flows into **Container Insights / Log Analytics** in the Azure Portal — the same workspace from 12.7 — where you query logs with KQL and chart the four golden signals from section 11.1. The rules from earlier hold: emit **structured** logs and never log secrets, because in a cluster those logs are aggregated and searchable by many people. And this is exactly where the **smoke tests** from section 14.7 earn their keep — run them against the live Service right after a rollout to catch environment and config failures the pipeline never could.

### 13.12 Deploying from the pipeline

Manual `kubectl apply` is fine while learning; the goal, as everywhere in this manual, is to let the machine do it. This reuses the OIDC authentication you set up for Terraform in 12.10 — the same Entra app registration and federated credential, no stored passwords. Add a deploy stage after the image is built and pushed (sections 9.3 / 10.3).

**GitHub Actions** — log in with OIDC, fetch cluster credentials, substitute the image tag, apply, and wait for the rollout:

```yaml
# Add to .github/workflows/release.yml, after the build-and-push job.
  deploy:
    name: Deploy to AKS
    needs: build-and-push
    runs-on: ubuntu-latest
    environment: production        # approval gate, exactly as in section 9.5
    permissions:
      id-token: write              # OIDC login to Azure (same as 12.10)
      contents: read
    steps:
      - uses: actions/checkout@v4

      - name: Azure login (OIDC)
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Get AKS credentials
        uses: azure/aks-set-context@v4
        with:
          resource-group: rg-tasks-api-prod
          cluster-name: aks-tasks-api-prod

      - name: Deploy the reviewed image
        run: |
          sed -i "s|<acr-login-server>/tasks-api:<sha>|acrtasksapiprod.azurecr.io/tasks-api:${{ github.sha }}|" k8s/deployment.yaml
          kubectl apply -f k8s/
          kubectl rollout status deployment/tasks-api -n tasks-api
```

**Azure Pipelines** — the equivalent stage uses a Kubernetes **service connection** (the credential concept from 10.1) and a `deployment` job against a gated `production` environment, mirroring 10.5 and the Terraform stage in 12.10:

```yaml
# Append under `stages:` in azure-pipelines.yml, after the image build stage.
  - stage: DeployAKS
    displayName: 'Deploy to AKS'
    dependsOn: BuildImage
    condition: succeeded()
    jobs:
      - deployment: deploy
        environment: 'production'      # attach an approval check here
        strategy:
          runOnce:
            deploy:
              steps:
                - task: KubernetesManifest@1
                  inputs:
                    action: 'deploy'
                    connectionType: 'kubernetesServiceConnection'
                    kubernetesServiceConnection: 'tasksapi-aks-connection'
                    namespace: 'tasks-api'
                    manifests: 'k8s/*.yaml'
                    containers: '$(acrLoginServer)/tasks-api:$(Build.SourceVersion)'
```

Either way the principle from 9.5 / 10.5 carries over unchanged: promote automatically to staging, then to production **only after a human approves** the environment. The cluster is powerful; the guardrails stay.

### 13.13 Tearing it down

A cluster you're done with should be destroyed — the cheapest way to control cost, and rebuilding from Terraform takes minutes. Because the cluster is part of the same `infra/` project, teardown is the ordinary workflow from 12.8:

```bash
kubectl delete namespace tasks-api                 # optional: remove the app first
cd infra
terraform plan -destroy -var-file=envs/dev.tfvars  # read exactly what will go
terraform destroy -var-file=envs/dev.tfvars
```

Because the whole platform is code, throwing it away carries no fear: `terraform apply` brings back an identical cluster whenever you need it. That reproducibility — not any single command — is the real prize of Infrastructure as Code, and the reason 12.12's "everything is code" claim holds even for something as large as a Kubernetes cluster.

### 13.14 Best practices, and where Kubernetes sits

Everything above distilled into habits, most of them the manual's existing principles wearing an orchestration hat:

**Keep manifests in Git, applied through the pipeline.** The cluster's state should be reviewable and reproducible, not the product of someone typing `kubectl edit` in production. Teams formalise this as **GitOps** — tools like Argo CD or Flux continuously reconcile the cluster to a Git repo, which is the same reconciliation idea as Terraform (12.1) and as Kubernetes itself (13.2), applied to deployment.

**Always set resource requests and limits, and liveness/readiness probes.** Requests make scheduling and autoscaling possible; probes are what let the cluster self-heal and do zero-downtime rollouts. Reuse the `/health` endpoint you already have.

**Least privilege everywhere** — non-root Pods, dropped capabilities, read-only root filesystem, and a kubelet identity scoped to `AcrPull` and nothing more. The same principle as the scoped pipeline permissions and managed identities in sections 11.3 and 12.7.

**Pin images by commit SHA, never `latest`** — reproducible, traceable deploys and unambiguous rollbacks.

**One namespace per environment**, secrets from a vault (Key Vault + CSI driver), never committed.

**Add IaC-style scanning** — a manifest linter and a policy/security scanner (`kubeconform`, `checkov`, `trivy`) as a CI step, the Kubernetes analogue of the Terraform scanning in 12.11 and the SAST in 11.3.

And the meta-rule, worth repeating: **don't run Kubernetes until you need it.** In section 12.12 we said DevOps is the point where everything about your system is code — reviewed, tested, versioned, shipped by machines you trust. Kubernetes doesn't change that claim; it's one more runtime brought under the same discipline. The best cluster is often the one you were disciplined enough not to build.

---

## 14. Writing tests that scale: testing as a DevOps practice

Section 7 taught the fundamentals — the pyramid, unit and integration tests, Arrange-Act-Assert. This section is the level above: the techniques that keep a test suite trustworthy as it grows, and the way tests plug into every stage of the DevOps flow. It's worth the depth, because tests aren't a side quest in DevOps — they're the engine. Every automated promise the pipeline makes ("this merge is safe," "this image is deployable," "this release works") is only as good as the tests behind it. A CD pipeline without a serious test suite is just a very fast way to ship bugs.

The guiding idea is **shift-left**: move the discovery of problems as early (as far "left" on the timeline) as possible, because cost grows brutally with distance. The same bug costs seconds when your editor flags it, minutes when a unit test catches it on your machine, an hour when CI catches it in a PR, and a bad day when a customer catches it in production. Everything in this section is a mechanism for catching a class of problem at the cheapest possible stage.

### 14.1 What makes a test *good*

Before more techniques, the quality bar. A good test is:

**Fast.** The whole unit suite should run in seconds. Speed isn't a luxury — it decides whether people actually run the tests before pushing. A ten-minute suite gets skipped; a ten-second suite gets run after every change.

**Deterministic.** Same code, same result, every time. Tests that depend on real time, network, ordering, or randomness will eventually flake — more on the damage that does in 14.8.

**Independent.** Any test can run alone or in any order. Shared mutable state between tests (a module-level list, a reused database row) is the classic cause of "passes alone, fails in the suite." Our fixture-per-test pattern from section 7.2 exists precisely to prevent this.

**Testing behaviour, not implementation.** Assert on *what* the code does (inputs → outputs, observable effects), not *how* it does it internally. `test_advance_status_moves_through_states` doesn't care whether the service uses a list or a state machine inside — so you can refactor the internals freely and the test still guards the behaviour. Tests welded to implementation details break on every refactor, which trains people to delete or ignore them.

**Failing loudly and specifically.** When it goes red, the name plus the assertion message should tell you what broke without opening a debugger. `test_create_task_strips_whitespace` failing tells you the bug's address.

A useful smell test: if you're afraid to refactor, your tests are too coupled to implementation. If you're afraid to deploy, you don't have enough of them.

### 14.2 Parametrize: one test, many cases

When several inputs exercise the same behaviour, don't copy-paste the test — parametrize it. Each parameter set runs and reports as its own test, so one bad case doesn't hide the others.

```python
# path: tests/test_validation.py
import pytest

from tasks_api.models import TaskCreate


@pytest.mark.parametrize(
    ("raw_title", "expected"),
    [
        ("plain", "plain"),
        ("  leading", "leading"),
        ("trailing  ", "trailing"),
        ("\tboth\n", "both"),
    ],
)
def test_title_normalisation(service, raw_title: str, expected: str) -> None:
    task = service.create_task(TaskCreate(title=raw_title))
    assert task.title == expected


@pytest.mark.parametrize("bad_title", ["", " " * 5, "x" * 201])
def test_rejected_titles(client, bad_title: str) -> None:
    resp = client.post("/tasks", json={"title": bad_title})
    assert resp.status_code == 422
```

Wait — `" " * 5`? A title of only spaces passes the model's `min_length=1` check but becomes empty after the service strips it. Writing the parametrized table is exactly how you *find* gaps like this: enumerating cases forces you to think about the input space, and the fix (reject whitespace-only titles in the service) arrives with its test already written. That's TDD from section 7.5 happening naturally.

### 14.3 Shared fixtures and `conftest.py`

The `service` and `client` fixtures above didn't come from the test file — once several test files need the same setup, it moves to `tests/conftest.py`, which pytest discovers automatically and makes available to every test in the directory:

```python
# path: tests/conftest.py
"""Shared fixtures. pytest finds this file automatically —
never import from it directly."""
import pytest
from fastapi.testclient import TestClient

from tasks_api.main import app
from tasks_api.repository import InMemoryTaskRepository
from tasks_api.service import TaskService


@pytest.fixture
def service() -> TaskService:
    return TaskService(InMemoryTaskRepository())


@pytest.fixture
def client() -> TestClient:
    return TestClient(app)
```

Fixtures have **scopes**. The default, `function`, builds fresh state per test — the safe choice. `scope="session"` builds once for the whole run — reserve it for genuinely expensive, genuinely read-only setup (starting a container, loading a large dataset). The trade is speed against isolation; when in doubt, choose isolation, because a fast suite that lies is worse than a slower one that doesn't.

### 14.4 Test doubles: fakes, stubs, and mocks

Real dependencies — databases, payment providers, email services, clocks — make tests slow, flaky, or dangerous. A **test double** stands in for the real thing. Three kinds matter, and knowing which to reach for is the skill:

- A **fake** is a working, lightweight implementation. Our `InMemoryTaskRepository` *is* a fake — it genuinely stores and retrieves tasks, just without a database. Fakes are the best doubles: tests read naturally and don't know they're not talking to the real thing.
- A **stub** returns canned answers ("when asked for the exchange rate, say 1.1"). Use it to force a specific situation, especially error paths that are hard to trigger for real.
- A **mock** additionally *records calls* so you can assert an interaction happened ("the email service was called exactly once, with this address"). Use it when the interaction *is* the behaviour under test — a sent email has no return value to assert on.

Suppose `tasks-api` grows a notifier that emails when a task completes. We don't want tests sending mail, and we *do* want to know the service tried to:

```python
# path: tests/test_notifications.py
from unittest.mock import Mock

from tasks_api.models import TaskCreate
from tasks_api.repository import InMemoryTaskRepository
from tasks_api.service import TaskService


def test_completing_a_task_sends_one_notification() -> None:
    notifier = Mock()                      # stands in for the real EmailNotifier
    service = TaskService(InMemoryTaskRepository(), notifier=notifier)
    task = service.create_task(TaskCreate(title="Ship it"))

    service.advance_status(task.id)        # -> in_progress: no email yet
    notifier.task_completed.assert_not_called()

    service.advance_status(task.id)        # -> done: exactly one email
    notifier.task_completed.assert_called_once_with(task)
```

Notice what made this easy: the service receives its dependencies through the constructor (**dependency injection**) rather than creating them internally. That's not a testing trick — it's the layered design from section 2.3 paying rent again. Code that's hard to test is almost always code with hidden dependencies, and the fix improves the design, not just the test.

One warning: mock at your own boundaries (your repository, your notifier interface), not deep inside third-party libraries. A test that mocks five layers of someone else's internals verifies your assumptions about their code, not your code — and passes happily while production burns.

### 14.5 Testing against the real thing: containers in tests

The pyramid's middle layer eventually needs *real* dependencies — a fake repository can't prove your SQL is right. The modern answer is **Testcontainers**: your test suite starts a genuine, throwaway database in Docker, runs against it, and destroys it. Real behaviour, zero installed-on-my-machine state — the same "works everywhere" property Docker gave the app in section 8.

```python
# path: tests/test_repository_postgres.py
"""Integration tests against a real PostgreSQL, for when the in-memory
repository is replaced by a database-backed one (see 'Where to go next')."""
import pytest
from testcontainers.postgres import PostgresContainer

# pip install testcontainers  (add to the dev extras in pyproject.toml)


@pytest.fixture(scope="session")
def postgres_url():
    with PostgresContainer("postgres:16-alpine") as pg:
        yield pg.get_connection_url()


def test_tasks_survive_a_round_trip(postgres_url: str) -> None:
    repo = PostgresTaskRepository(postgres_url)   # the future real repository
    created = repo.add({"title": "Persist me", "description": ""})
    assert repo.get(created.id).title == "Persist me"
```

The `session` scope is the deliberate exception to 14.3's rule: one container per run (expensive setup, ~seconds), with each test keeping isolation at the data level instead — creating its own rows or truncating tables between tests. Mark these tests (`@pytest.mark.integration`) so the everyday inner loop can skip them (`pytest -m "not integration"`) while CI runs everything.

### 14.6 Property-based testing: let the machine invent the cases

Example-based tests check inputs *you thought of*. **Property-based testing** flips it: you state a rule that must hold for *all* inputs, and the library (**Hypothesis**, for Python) generates hundreds of adversarial inputs trying to break it — then shrinks any failure to the smallest reproducing case.

```python
# path: tests/test_properties.py
from hypothesis import given, strategies as st

from tasks_api.models import Status, TaskCreate


@given(title=st.text(min_size=1, max_size=200).filter(lambda s: s.strip()))
def test_created_tasks_always_start_as_todo(service, title: str) -> None:
    """Property: whatever the title, a new task begins in TODO
    with a normalised (stripped) title."""
    task = service.create_task(TaskCreate(title=title))
    assert task.status is Status.TODO
    assert task.title == task.title.strip()
```

Hypothesis will feed this emoji, right-to-left text, control characters, and pathological whitespace you'd never have typed. Properties shine wherever there's an invariant: round-trips (`decode(encode(x)) == x`), ordering rules, "output never exceeds input." A handful of property tests alongside your example tests catches a whole species of bug the examples can't.

### 14.7 Tests after the code ships: smoke and load

The pyramid doesn't end when the pipeline deploys. Two kinds of testing live *after* the build:

**Smoke tests** run against the freshly deployed environment and answer one question: is it actually alive and sane? Minutes after the Container App from section 12.7 rolls out, the pipeline should prove it serves traffic — and fail the deployment loudly if not:

```yaml
# Append as a final step of the deploy job (GitHub Actions flavour)
      - name: Smoke test the live deployment
        run: |
          URL="${{ steps.terraform.outputs.app_url }}"
          # Retry: a fresh revision can take a few seconds to become ready.
          for i in $(seq 1 10); do
            if curl --fail --silent "$URL/health"; then exit 0; fi
            sleep 5
          done
          echo "Deployment is not responding" && exit 1
```

Keep smoke tests tiny — the health endpoint, one real read, maybe one write in staging. Their job is a fast verdict, not coverage. Paired with an automated rollback (redeploy the previous image tag — which you have, because section 9.3 tagged every image with its commit SHA), a failed smoke test means production self-heals in minutes.

**Load tests** answer "what happens under pressure?" — where the latency cliff is, what breaks first, whether yesterday's change made everything 30% slower. **Locust** is the approachable Python option:

```python
# path: loadtest/locustfile.py
from locust import HttpUser, task, between


class ApiUser(HttpUser):
    wait_time = between(0.5, 2)

    @task(3)
    def browse(self) -> None:
        self.client.get("/tasks")

    @task(1)
    def create(self) -> None:
        self.client.post("/tasks", json={"title": "load-test task"})
```

```bash
pip install locust
locust -f loadtest/locustfile.py --host http://localhost:8000
# Open the UI at http://localhost:8089, choose users + spawn rate, watch the graphs.
```

Run load tests against staging (never production, and never a laptop measurement you'll mistake for reality), on a schedule or before major releases rather than every commit. Record the numbers; a performance *trend* is worth far more than any single run.

### 14.8 Flaky tests: the suite's rust

A **flaky** test passes and fails without the code changing. One flaky test seems harmless; left alone, it destroys the suite's entire value, because the moment "it's red" stops meaning "something is broken," people start re-running pipelines until they go green — and real failures sail through with the noise. Treat red-means-broken as sacred.

The usual culprits, and their fixes:

- **Real time** (`sleep`, timeouts, "created within the last second") → inject a clock or freeze time (`freezegun`), and replace sleeps with explicit waits on conditions.
- **Hidden ordering** — test B depends on state test A left behind → enforce isolation; run the suite in random order (`pytest-randomly`) so ordering bugs surface immediately instead of years later.
- **Real network** in unit tests → that's an integration test wearing the wrong badge; double the dependency (14.4) or mark and move it (14.5).
- **Concurrency and shared resources** — fixed port numbers, shared temp paths → randomise them per test.

Policy matters as much as technique: when a flake appears, either fix it now or quarantine it (skip with a linked ticket) — never let it sit red-green-red in the main suite. And keep the suite fast as it grows: `pytest-xdist` (`pytest -n auto`) runs tests on all CPU cores, and `pytest -x` (stop at first failure) plus `pytest --lf` (re-run last failures) keep the local loop tight.

### 14.9 Don't forget the pipeline is code too

Everything in this manual that isn't application code — Dockerfiles, workflows, Terraform — deserves verification with the same seriousness:

- **Terraform**: `fmt -check`, `validate`, and a reviewed `plan` are its test suite (section 12.10); `tflint` and `checkov` add lint and security checks; for genuinely critical modules, **Terratest** can apply real infrastructure, assert against it, and destroy it.
- **Docker images**: the smoke-test idea applies at build time — start the freshly built image in CI, curl `/health`, then push. Add `trivy image` to scan it for known CVEs before it ships.
- **Workflows themselves**: `actionlint` (GitHub Actions) and yaml linters catch broken pipelines before you discover them by pushing.

The principle is uniform: if it can break the path to production, something automated should be trying to break it first.

### 14.10 What runs where: the full quality ladder

Pulling the whole manual's checks into one view — each rung catches what the previous one can't, and each is slower and later than the one before, which is exactly why the earlier rungs must stay fast:

| Stage | What runs | Catches | Time to feedback |
|---|---|---|---|
| Editor / on save | formatter, type hints, linter | typos, obvious errors | instant |
| Local, constantly | `ruff check`, `mypy`, unit tests | logic bugs, regressions | seconds |
| Local, before push | full suite incl. integration marks | wiring mistakes | a minute |
| CI on every PR | everything above, fresh machine + coverage, `terraform plan`, image build | "works on my machine," infra diffs | minutes |
| CI on `main` | all of it + image push, `terraform apply` (gated) | release problems | minutes |
| Post-deploy | smoke tests, health probes | environment/config failures | ~1 minute after deploy |
| Scheduled | load tests, dependency & CVE scans, drift detection | slow rot | daily/weekly |

When every rung is automated, deploying stops being an event and becomes a non-event — which is the whole ambition of DevOps. The confidence to ship on a Friday afternoon isn't bravado; it's the accumulated output of this ladder.

---

## 15. A daily workflow checklist

Once the setup exists, your day-to-day loop is small and repeatable. This is the whole manual compressed into a routine:

**Starting a piece of work**
1. `git switch main && git pull` — start from the latest code.
2. `git switch -c feat/short-description` — branch for the task.

**While working**
3. Write a failing test, then the code to pass it (or at least write both together).
4. Run the local checks often: `ruff check . --fix && mypy src && pytest`.
5. Commit in small, logical chunks with Conventional Commit messages.

**Shipping it**
6. `git push -u origin feat/short-description`.
7. Open a Pull Request; write *why* in the description.
8. Watch CI go green. If it's red, fix it before asking for review — never hand reviewers broken code.
9. Get a review, address comments, merge.
10. The CD pipeline builds and publishes the image, then rolls it out to your runtime — Container Apps or the AKS cluster; approve the production deploy when ready (sections 12–13).
11. Delete the merged branch. Back to step 1.

**The mindset to keep**
- Optimise for the reader. Prefer clarity over cleverness.
- Let machines catch mistakes — linters, types, tests, pipelines — so humans can focus on judgement.
- Keep everything small: small functions, small commits, small branches, small PRs. Small things are easy to understand, review, test, and revert.
- Automate anything you do more than twice.

---

## Where to go next

You now have the full path from a blank folder to an automatically-tested, containerised, continuously-deployed application on two major platforms. The best way to cement it is to build the `tasks-api` for real, then extend it: add a `priority` field (feature branch, test, PR, watch CI), swap the in-memory repository for a real database (see how little else changes — that's good design paying off), and run it on a real Kubernetes cluster on Azure (section 13).

Every large, professional codebase is just these same practices applied consistently over time. There's no secret beyond that — clear code, small changes, good tests, and automation you trust. Build the habits on a small project now and they'll scale with you to any size.

*End of manual.*
