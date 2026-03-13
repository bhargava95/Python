# CLAUDE.md — AI Assistant Guide for Python Scripts Repository

## Overview

This repository is a small collection of standalone Python utility scripts for
Excel/data processing tasks. There is no application framework, no test suite,
and no package structure. Each script is self-contained and designed to be run
directly.

---

## Repository Structure

```
Python/
├── ExceltoDBRW.py         # Read Excel/CSV files and write to a SQL database
├── Excellogextraction.py  # Extract structured log data from Excel files
└── README.md              # Minimal project description
```

---

## Scripts

### `ExceltoDBRW.py`

**Purpose:** Loads tabular data from `.xls` or `.csv` files into a database
table, and reads data back from that table.

**Key functions:**
- `load_data_to_database(file_path, table_name, if_exists)` — reads a file with
  pandas, connects to a database, and writes the DataFrame via SQLAlchemy's
  `to_sql`. `if_exists` accepts `'fail'`, `'replace'`, or `'append'`.
- `read_data_from_database(table_name)` — reads a table back into a DataFrame
  using `pd.read_sql`.

**Dependencies:** `pandas`, `sqlalchemy`, `pyodbc`

**Known quirks / technical debt to be aware of:**
- The script creates both a `pyodbc` connection (targeting a named Windows SQL
  Server instance: `DESKTOP-3U1VJ9P / TestDB`) **and** a separate SQLAlchemy
  engine pointing at `sqlite:///:memory:`. The actual data operations use the
  in-memory SQLite engine, so the `pyodbc` connection is effectively unused.
- The bottom of the file contains top-level execution code (not guarded by
  `if __name__ == '__main__':`), so importing this module will immediately
  attempt to load `data/iris.csv` and print results.
- Hardcoded server name and database mean this will not run outside the
  original development machine without modification.

---

### `Excellogextraction.py`

**Purpose:** Scans the **current working directory** for all `.xlsx` files,
parses each sheet for log-like entries (date, time, user, computer,
description), and writes a new `<filename>_log.xlsx` output file for each.

**How it works:**
1. Iterates `os.listdir('.')` filtering for `.xlsx` files.
2. Opens each workbook and reads only the active sheet, column A.
3. Uses regex to find `DD/MM/YYYY` dates and `HH:MM:SS` times in cell values.
4. Looks for `User:`, `Computer:`, and `Description:` prefixes to extract
   those fields.
5. Writes extracted fields to a new workbook with headers: Date, Time, User,
   Computer, Description.

**Dependencies:** `openpyxl`

**Known quirks / technical debt to be aware of:**
- Assumes all relevant data is in column A of the active sheet.
- The output row index mirrors the source row index exactly (not sequential
  from row 1 after the header), which can leave blank rows in the output.
- No null-check before calling `.search(cellValue)` — if any cell in column A
  is `None`, the script will raise `TypeError`. Callers should ensure input
  files have no empty cells in column A.
- Run from the directory containing the target `.xlsx` files; it does not
  accept a path argument.

---

## Dependencies

| Library      | Used in              | Install via           |
|--------------|----------------------|-----------------------|
| `pandas`     | ExceltoDBRW.py       | `pip install pandas`  |
| `sqlalchemy` | ExceltoDBRW.py       | `pip install sqlalchemy` |
| `pyodbc`     | ExceltoDBRW.py       | `pip install pyodbc`  |
| `openpyxl`   | Excellogextraction.py| `pip install openpyxl`|

No `requirements.txt` or `pyproject.toml` exists. If adding one, capture the
above packages.

---

## Development Conventions

- **Python version:** Not pinned. Scripts use standard f-strings and type hints
  (`: str`), so Python 3.6+ is assumed.
- **Style:** No enforced linter or formatter. Follow PEP 8 for any new code.
- **Script entry points:** Use `if __name__ == '__main__':` guards for any
  top-level execution code so scripts can be imported safely.
- **Naming:** Files use PascalCase (`ExceltoDBRW.py`). Functions use
  `snake_case`. Keep the same conventions when adding new scripts.
- **No tests:** There is no test framework configured. When adding tests,
  `pytest` is the recommended choice.

---

## Common Tasks

### Run `Excellogextraction.py` against a folder of Excel files
```bash
cd /path/to/excel/files
python /path/to/Python/Excellogextraction.py
```

### Run `ExceltoDBRW.py` (after updating the connection string and file path)
```bash
python ExceltoDBRW.py
```

---

## Git Workflow

- The default branch is `master`; `main` also exists on the remote.
- Feature/AI work branches follow the pattern `claude/<description>-<id>`.
- Commit messages are plain English, no enforced format.
- There are no CI/CD pipelines or pre-commit hooks configured.

---

## Things to Avoid

- Do not change the hardcoded SQL Server connection strings without confirming
  the target environment — they are environment-specific.
- Do not add top-level side-effectful code (file I/O, network calls, prints)
  outside of `if __name__ == '__main__':` blocks.
- Do not introduce new heavyweight frameworks (Django, FastAPI, etc.) — this
  repo is intentionally a collection of simple standalone scripts.
