# Local Development and Validation

This guide describes a repeatable workflow for working on the Music Trend Analysis project locally.

## 1. Create an isolated environment

Python 3.10 or newer is recommended.

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 2. Run the Streamlit dashboard

From the repository root:

```bash
streamlit run streamlit_app.py
```

Streamlit prints a local address in the terminal. Open that address in a browser. Stop the server with Ctrl+C.

## 3. Run automated tests

```bash
python -m pytest
```

If pytest is not available in the active environment, install the project's test dependencies before running the suite.

## 4. Validate generated analytics

The project includes scripts under `src/` for preparing data, building visual outputs, and checking analytics. Review each script's command-line help or module entry point before running it. Keep generated outputs in the project's designated data or reports directories rather than adding temporary files to the repository root.

## 5. Before opening a change

- Confirm the dashboard starts from a clean environment.
- Run the automated test suite.
- Check that generated charts and reports use the expected input data.
- Avoid committing virtual environments, credentials, caches, or temporary exports.
- Describe any new assumptions about the dataset in the relevant documentation.

## Troubleshooting

### Streamlit command is not found

Activate the virtual environment and reinstall dependencies:

```bash
python -m pip install -r requirements.txt
```

### A file cannot be found

Make sure the terminal's current directory is the repository root (the directory containing this file and `streamlit_app.py`).

### Tests fail after a dependency update

Record the failing test and dependency version, then verify whether the failure is caused by an application change or an environment mismatch before changing expected results.
