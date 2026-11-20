# Expense Tracking System

A small full-stack app to **record daily expenses** and **analyse spending by category**: a **Streamlit** frontend talks to a **FastAPI** backend, which stores the data in **MySQL**.

![Add / update expenses](app_frontend_ui.png)

## Features

- **Add / Update tab:** pick a date, see the expenses already recorded, and edit up to 5 lines (amount, category, notes). Saving replaces the expenses of that date.
- **Analytics tab:** choose a date range to get the total and the percentage of spending per category (Rent, Food, Shopping, Entertainment, Other), as a bar chart and a table.

| Analytics | |
|---|---|
| ![Analytics 1](analytics_ui_demo1.png) | ![Analytics 2](analytics_ui_demo2.png) |

## Architecture

```
Streamlit frontend  ──HTTP──▶  FastAPI backend  ──SQL──▶  MySQL (expense_manager)
 frontend/app.py               backend/server.py           table: expenses
```

| Endpoint | Method | Description |
|---|---|---|
| `/expenses/{expense_date}` | GET | Expenses of a given date |
| `/expenses/{expense_date}` | POST | Replace the expenses of a date with the list sent |
| `/analytics/` | POST | Total and percentage per category between `start_date` and `end_date` |

`backend/db_helper.py` handles the database access (parameterized queries, logging through `logging_setup.py`).

## Setup

**1. Install the dependencies**
```bash
git clone https://github.com/SitaKaba/Expense-Tracking-System.git
cd Expense-Tracking-System
pip install -r requirements.txt
```

**2. Create the database.** A minimal schema matching the queries:
```sql
CREATE DATABASE expense_manager;
USE expense_manager;
CREATE TABLE expenses (
    id INT AUTO_INCREMENT PRIMARY KEY,
    expense_date DATE NOT NULL,
    amount FLOAT NOT NULL,
    category VARCHAR(255) NOT NULL,
    notes TEXT
);
```
The connection settings (host, user, password, database) are in `backend/db_helper.py`; adapt them to your MySQL installation.

**3. Start the backend** (from the `backend/` folder)
```bash
cd backend
uvicorn server:app --reload
```
The API runs on http://localhost:8000 (interactive docs at http://localhost:8000/docs).

**4. Start the frontend** (in another terminal, from the project root)
```bash
streamlit run frontend/app.py
```

## Tests

`tests/backend/test_db_helper.py` contains pytest tests for the database layer. They expect a database filled with the sample data used during development (for example an expense of 10.0, "Shopping", "Bought potatoes" on 2024-08-15).

## Structure

```
backend/     # FastAPI server, database helper, logging setup
frontend/    # Streamlit app: Add/Update and Analytics tabs
tests/       # pytest tests for the backend
requirements.txt
```
