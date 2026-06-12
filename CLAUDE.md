# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## Repository Overview

This is the exercise-files repository for the LinkedIn Learning course **"SQL
for Data Analysis"** (instructor Nikiya Simpson). It is primarily a collection
of standalone `.sql` files organized by course chapter/topic, plus a small
Python/Jupyter "dashboard" exercise in Chapter 5. There is no application code
to build — this repo exists to be opened in a devcontainer/Codespace with a
MariaDB database preloaded, so each `.sql` file can be run individually against
that database.

## Repository Structure

```
Chapter 1/                                  Basic SELECT + JOIN
Chapter 2/
  Finding Duplicate Rows/                   Detect duplicate Customer rows
  Finding Inaccurate Data Values/           Validate order totals, search by date
  Finding Missing Values/                   NULL/blank handling, ALTER TABLE, INSERT
  Using Data Types/                         Aggregations on orders/customers
Chapter 3/
  Filtering By Dates/                       Date comparisons, BETWEEN, CURRENT_DATE
  WorkingWithDates/                         Extracting/formatting date parts
Chapter 4/
  Common SQL Aggregate Functions/           AVG/MIN/MAX/COUNT, CREATE VIEW
  Common SQL String Functions/              CONCAT, UPPER, REPLACE, TRIM
  Introduction to Data Manipulation Operations/  INSERT/UPDATE/DELETE examples
Chapter 5/
  Create View V_Orders.sql                  View required before running the dashboard
  Dashboard.ipynb / Create A Dashboard.ipynb  Plotly Dash dashboard over the DB
  TotalSales.png                            Reference output image

.devcontainer/                              Codespaces/devcontainer config
  Dockerfile, docker-compose.yml            Python 3 (bullseye) + MariaDB containers
  H_Plus_Sports_MySQL.sql                   Full HPlusSport DB dump (schema + seed data)
  setup-mariadb.sql                         Grants for the `mariadb` user
  startup.sh                                postCreateCommand: loads both SQL files into MariaDB

requirements.txt                            Python deps for Chapter 5
```

Each chapter folder maps 1:1 to a video/topic in the course; files are small,
self-contained `.sql` scripts meant to be run individually (not as a build).

## Database: HPlusSport

All exercises run against a MariaDB database called **`hplussport`**, loaded
from `.devcontainer/H_Plus_Sports_MySQL.sql` on container creation.

### Schema (core tables)

- **Customer** — `CustomerID` (PK), FirstName, LastName, Email, Phone, Address, City, State, Zipcode
- **Salesperson** — `SalespersonID` (PK), FirstName, LastName, Email, Phone, Address, City, State, Zipcode
- **Product** — `ProductID` (PK), ProductCode, ProductName, Size, Variety, Price, Status
- **Orders** — `OrderID` (PK), CreationDate, TotalDue, Status, `CustomerID` (FK → Customer), `SalespersonID` (FK → Salesperson)
- **OrderItem** — `OrderItemID` (PK), `OrderID` (FK → Orders), `ProductID` (FK → Product), Quantity

### Connection details (devcontainer)

- Host: `127.0.0.1` (db container shares the app container's network)
- Port: `3306`
- Database: `hplussport`
- User / Password: `mariadb` / `mariadb`
- SQLAlchemy URL used in Chapter 5 notebooks:
  `mysql+pymysql://mariadb:mariadb@localhost/hplussport?charset=utf8mb4`
- Pre-configured connection also exists in `.vscode/settings.json` under
  `sqltools.connections` (name: "H+ Sport") for the SQLTools VS Code extension.

## Development Environment

- Defined in `.devcontainer/devcontainer.json` + `docker-compose.yml`: a Python
  3 (bullseye) `app` container plus a `mariadb:latest` `db` container.
- `postCreateCommand` runs `.devcontainer/startup.sh`, which (after a short
  sleep for MariaDB to start) loads `setup-mariadb.sql` (grants) and then
  `H_Plus_Sports_MySQL.sql` (full schema + seed data) into MariaDB.
- VS Code extensions auto-installed: Python, Pylance, SQLTools + SQLTools
  MySQL/MariaDB driver.
- Python dependencies (`requirements.txt`): `mysql-connector-python`,
  `sqlalchemy`, `pandas`, `plotly`, `pymysql`, `nbformat`, `dash`.

### Running Chapter 5 (dashboard)

1. Run `Chapter 5/Create View V_Orders.sql` first — it creates the `V_Orders`
   view that the dashboard notebooks query.
2. Open `Dashboard.ipynb` or `Create A Dashboard.ipynb`, select the
   recommended Python 3.11.4 kernel, and run cells top to bottom.
3. The Dash app binds to port `8050`. Restart the Jupyter kernel to stop the
   dashboard server when done (otherwise the port stays occupied).

## Conventions When Editing This Repo

- New exercises should follow the existing pattern: one small, focused `.sql`
  file per concept, placed in the relevant `Chapter N/<Topic>/` folder.
- SQL keywords are typically uppercase; table aliases are single letters
  (e.g., `C` for Customer, `O` for Orders, `S` for Salesperson), matching the
  style in existing files like `Chapter 4/Common SQL Aggregate Functions/Create View.sql`.
- Views created for later chapters (e.g., `V_Orders`) must be created via a
  dedicated `.sql` file before notebooks that depend on them are run.
- This is course material — prefer minimal, illustrative SQL over
  production-grade abstractions (no migrations framework, no ORM models
  beyond the ad-hoc SQLAlchemy engine used in Chapter 5).

## CI

`.github/workflows/main.yml` is a manually-triggered (`workflow_dispatch`)
"Copy To Branches" workflow that propagates `main` to other branches via the
`planetoftheweb/copy-to-branches` action. There is no automated test suite.
