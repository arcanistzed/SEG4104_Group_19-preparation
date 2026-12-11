# ShiftSync

Constraint-based employee scheduling prototype. SEG4105 term project, Group 19.

## Overview

ShiftSync uses Google OR-Tools CP-SAT to generate a schedule for one store and one week. The repository contains an HR CSV importer, a SQLite schema, the scheduling solver and its tests, architecture diagrams, and a project-duration simulation.

The fictional sample roster has 60 employees across three stores. The scheduler checks availability, approved time off, roles, licences, staffing requirements, weekly hours, rest, and consecutive-day limits. It prints a schedule to the terminal. A manager interface, employee portal, authentication, and notifications are planned features, not implemented in this prototype.

## Project Objectives

- Reduce schedule creation time from approximately six hours to under one hour per store per week.
- Eliminate hard-rule violations in published schedules.
- Reduce overtime costs by 15%.

## Implemented capabilities

- Validate an HR CSV and load accepted records into SQLite with import audit records.
- Generate a weekly schedule subject to the supported hard constraints.
- Report infeasible schedules and invalid inputs explicitly.
- Test the importer and scheduler and simulate project completion risk.

## Repository Structure

```text
data/                  Database schema, dictionary, ERD, and generators
dfd/                   Context and level-0 data-flow diagrams
import/                HR importer, fictional samples, and importer tests
pipeline/              Data-pipeline diagram and generator
scheduler/             Input loading, demo fixtures, CP-SAT solver, and CLI
tests/                 Scheduling and integration tests
reports/               Earlier Phase 2 verification results
S12_3_Simulation/       Project-duration simulation and its saved results
```

## Linux and macOS quick start

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-solver.txt
python import/hr_import.py --init --db demo.db --file import/hr_export_clean.csv
python -m scheduler --db demo.db --store "Downtown Pharmacy" --week 2026-12-07 --demo
python -m pytest -q
```

Use a fresh database path for `--init`. The CSV contains fictional demonstration data. The demo covers same-day shifts within one week and does not validate overnight or cross-week scheduling.

## Lab 8 provenance

This lab copy preserves the history of [the Group 19 repository](https://github.com/FdaaENG/seg4105-shiftsync). The Lab 8 changes document and package that existing work. They do not claim authorship of the team's earlier implementation.

## Phase 2 scheduling prototype

From the repository root, with Python 3.14 (the version used for verification):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-solver.txt
python import/hr_import.py --init --db import/solver-demo.db --file import/hr_export_clean.csv
python -m scheduler --db import/solver-demo.db --store "Downtown Pharmacy" --week 2026-12-07 --demo
```

Use a fresh database path for `--init`. The demo prints a Monday-to-Sunday schedule
and three timings using the fictional HR roster. The solver opens SQLite read-only.
`--demo` replaces scheduling inputs for Downtown Pharmacy on a disposable in-memory
copy. It creates one 09:00–17:00 shift per day, with eight paid hours and exactly one
Pharmacist, Cashier, and Stock Clerk per shift. Demo availability covers those shift
hours every day except for E1002, who is available on Monday only. E1003 has approved
Monday time off for the sample week. The fixture uses the sample HR roles, licences,
employment status, and hour limits as imported.

Omit `--demo` when using a database with populated `SHIFT_DEFINITION`,
`STAFFING_REQUIREMENT`, `AVAILABILITY`, and any applicable `TIME_OFF_REQUEST` rows.
Week-specific staffing overrides matching recurring requirements. A shift needs full
coverage by effective AVAILABLE/PREFERRED windows, and overlapping UNAVAILABLE
windows and approved time off block assignment. Employees with no positive
availability are ineligible. Licences must be valid through the local shift date.

The prototype enforces minimum and optional maximum staffing, prevents overlapping
assignments, and applies employee weekly limits and applicable hard rules for weekly
hours, rest, and consecutive working days. It uses same-day shifts and local wall
times. Rest and consecutive-day checks apply within the requested week. Contract
hours and soft rules are outside the model. The objective minimizes assignment
count subject to coverage. The CLI returns 0 for a solution, 1 for proven
infeasibility, 2 for an input error, and 3 for other solver outcomes.

```powershell
python -m pylint --persistent=n scheduler tests/test_solver.py
python -m pytest -q import/test_hr_import.py
python -m pytest -q --cov=scheduler --cov=hr_import --cov-branch --cov-report=term-missing
```

See [Sections 11.1 and 11.2](reports/sections-11.1-11.2.md) for the verification
commands, results, and benchmark scope.
