# AI Infrastructure Resilience & Digital Twin Control Room

A full-stack project exploring infrastructure monitoring, digital-twin visualisation and AI/ML-assisted risk analysis.

This folder is a project copy nested inside the codepipeline workspace. Review its source, environment files and deployment configuration before treating any listed integration as operational.

## Project areas

| Area | Purpose |
|---|---|
| Frontend | Web dashboard and visualisation |
| Backend | API services |
| AI engine | Model and training experiments |
| Digital twin | Infrastructure simulation modules |
| Database | Data and geospatial persistence |
| Deployment | Container and cloud deployment configuration |

## Technology references

The project files reference React, Vite, Tailwind CSS, FastAPI, Python, XGBoost, PyTorch, scikit-learn, PostgreSQL/PostGIS, Firebase and Docker. Verify actual usage in the source and dependency files.

## Run locally

Review package.json, backend dependency files and .env.example first. Then install dependencies and start the frontend/backend using the scripts documented in those files.

Do not assume that a single root command starts every service.

## Deployment configuration

Inspect the build and deployment files before use:
- buildspec.yml
- appspec.yml
- deployment/
- docs/

## Data and model integrity

Document the dataset source, licence, collection date, train/test split and evaluation metrics. Synthetic or demonstration data must be labelled. Model outputs should be treated as decision support and not as certified engineering assessments.

## Security

Never commit API keys, Firebase service credentials, passwords or production tokens. Use environment variables and a secrets manager.
