# Expense Tracker API

A backend service for recording personal expenses and summarising spending by category and month. It exposes a REST API and a command-line interface that share the same underlying logic.

## Features

- Create, read, update, and delete expenses
- Filter expenses by category and date range
- Monthly summary of spending per category, computed in SQL
- Input validation with consistent JSON error responses
- Database migrations with Alembic
- Automated tests with pytest
- CLI commands: `add`, `list`, `summary`
- Continuous integration with GitHub Actions

## Scope

This project is intentionally limited to backend engineering. It does not include:

- Authentication or multiple users
- A frontend
- Budgets or currency conversion

## Design decisions

**Money is stored as integers.** Amounts are kept in minor units (kobo), so `1500` means ₦15.00. Floating-point numbers cause rounding errors in money calculations, so integers avoid that class of bug.

**Summaries are computed in the database.** The monthly totals use a SQL `GROUP BY` rather than loading every row into Python, so the work stays with the database as the data grows.

**The CLI wraps the same functions as the API.** Both call the same service layer, so the business rules live in one place and are tested once.

## Data model

| Field        | Type      | Notes                                                       |
| ------------ | --------- | ----------------------------------------------------------- |
| `id`         | integer   | Primary key                                                 |
| `amount`     | integer   | Minor units (kobo). Must be greater than zero.              |
| `category`   | string    | One of `food`, `transport`, `bills`, `entertainment`, `other` |
| `description`| string    | Optional                                                    |
| `spent_on`   | date      | Date the expense occurred                                   |
| `created_at` | timestamp | Set when the record is created                              |

## API

| Method   | Path                          | Description                                      |
| -------- | ----------------------------- | ------------------------------------------------ |
| `POST`   | `/expenses`                   | Create an expense. Returns `201`.                |
| `GET`    | `/expenses`                   | List expenses. Filters: `category`, `from`, `to`.|
| `GET`    | `/expenses/{id}`              | Get one expense. Returns `404` if missing.       |
| `PATCH`  | `/expenses/{id}`              | Update an expense.                               |
| `DELETE` | `/expenses/{id}`              | Delete an expense.                               |
| `GET`    | `/expenses/summary?month=YYYY-MM` | Total per category for the given month.      |

### Error responses

Invalid input returns `422` with a field-level message. Missing records return `404`. All errors share one JSON shape.

## CLI

```bash
expense-tracker add --amount 1500 --category food --date 2026-12-01 --description "lunch"
expense-tracker list --category food --from 2026-12-01 --to 2026-12-31
expense-tracker summary --month 2026-12
```

## Setup

Requires Python 3.11 or later.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Run migrations

```bash
alembic upgrade head
```

### Run the API

```bash
uvicorn app.main:app --reload
```

### Run the tests

```bash
pytest
```

## Project structure

```
app/
  models.py       # SQLAlchemy models
  schemas.py      # Pydantic validation
  services.py     # Business logic shared by the API and CLI
  routes.py       # FastAPI endpoints
  cli.py          # Command-line interface
  main.py         # App entry point
migrations/       # Alembic migrations
tests/            # pytest suite
```

## Status

In development. Built as a two-week backend project.

## Deployment

Live URL: _to be added once deployed_# expense_tracker
