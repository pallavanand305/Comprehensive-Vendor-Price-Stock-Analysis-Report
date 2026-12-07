# Comprehensive Vendor Price Stock Analysis Report

A Python project for vendor price/stock analysis and report generation.

## What it does

- Contains scripts and notebooks for analyzing vendor/price/stock-related data.
- Includes report artifacts in `reports/` and supporting data folders (`data/`, `logs/`).
- Includes a `requirements.txt` for the Python environment.

The exact analysis pipeline is implemented across the scripts/notebooks in the repository; use this repo as an analysis/reporting workspace.

## Tech stack

- Python
- Jupyter notebooks
- Data analysis libraries (see `requirements.txt`)

## Project layout

- `notebooks/` – analysis notebooks
- `scripts/` – helper scripts
- `data/` – datasets/inputs
- `reports/` – report outputs/artifacts
- `logs/` – logs
- `dashboard/` – dashboard-related files (if used by the project)

## Setup

### Prerequisites

- Python 3.x

### Install

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Run

Explore notebooks:

```bash
jupyter notebook
```

Or run scripts from the `scripts/` directory as needed for the specific analysis flow.

## Usage example

```bash
ls scripts
ls notebooks
```

Start with the notebooks in `notebooks/` to reproduce the analysis.
