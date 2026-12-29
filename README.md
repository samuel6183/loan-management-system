# CreditLedger | Lending operations and journal controls

CreditLedger is an Apps Script and Sheets-based lending lifecycle application. It brings customer registration, product setup, assessment, maker-checker approvals, disbursement, payments and reversals, collections and journal-derived reporting into a structured workflow.

The project is useful as both an application-development exercise and a business-analysis case study: it shows how operational stages, roles, business rules and controls can be represented in a working system. The public repository contains code and documentation, not company customer records. Deployment and live data approval are installation-specific.

**Business analysis:** [Business Analysis Case Study](docs/BUSINESS_ANALYSIS_CASE_STUDY.md) · [Installation guide](docs/INSTALLATION.md) · [Setup](docs/SETUP.md)

## Learning notebook and production pathway

[Start here: context, theory, method selection and executed examples](notebooks/Project_Context_and_Methods.ipynb) · [Production readiness and release guide](docs/PRODUCTION_READINESS.md) · [Automated notebook checks](https://github.com/samuel6183/creditledger/actions/workflows/learning-notebook.yml)

Open the notebook in GitHub or run it in Jupyter from the repository root. For code-only verification: `python -m pip install -r requirements-learning.txt` then `python scripts/check_learning_notebook.py`. The notebook checks do not certify live production.
