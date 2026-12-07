# FlightOps Sentinel

**A T−24h departure-delay risk pipeline with cutoff-safe features and governed model promotion.**

FlightOps Sentinel estimates the probability that a scheduled flight will depart more than 15 minutes late. It connects data preparation, chronological evaluation, MLflow model promotion, and batch or API scoring in a local platform.

[Product](#product-overview) · [Demo](#product-demo) · [Architecture](#system-architecture) · [Evaluation](#performance--evaluation) · [Setup](#getting-started)

![Chronological training, validation, and future holdout windows with recorded delay rates](docs/images/evaluation-split.svg)

## Product Overview

### Problem and product hypothesis

Flight operations teams need a signal early enough to decide which departures merit attention. A useful T−24h signal must rely on information that would actually have been available at that point.

The local project tests whether a model can improve on historical route-delay rates for that decision. Operations analysts are the intended users of the risk scores. ML engineers and platform operators can follow the feature cutoff, model version, and prediction lineage.

## Product Experience

1. **Prepare the source.** Restore the Airline Demo Database and refresh project-owned staging and feature tables.
2. **Compare the candidate.** Review the metrics from time-ordered evaluation in MLflow and check the historical route-delay comparator.
3. **Score eligible departures.** Use the approved champion in batch or submit a valid flight ID to FastAPI.
4. **Investigate an output.** Follow the reported model version to its training run and inspect the service's Prometheus metrics.

## Product Decisions & Success Criteria

| Decision | Product rationale | Engineering implication |
| --- | --- | --- |
| Score at a fixed T−24h cutoff | Make the signal meaningful for a specific decision window | Filter features by their availability time |
| Compare with a simple route baseline | Require evidence that a trained model adds value | Gate promotion on future-test ROC-AUC and PR-AUC |
| Return model identity with each score | Let operators trace a prediction later | Persist lineage and load an exact version |
| Surface readiness explicitly | Let consumers tell when an approved model is unavailable | Resolve the MLflow champion alias in the readiness check |

Proposed operational measures include the share of eligible flights scored, alert precision at an agreed review capacity, and the share of predictions traceable to a recorded run. The local evidence below covers model evaluation and a serving check.

## Product Demo

### Serve an approved model

```powershell
docker compose up -d --build api
Invoke-WebRequest http://localhost:8000/health/live
```

The API requires a `champion` model. Once one exists, run the end-to-end check:

```powershell
.\scripts\smoke-test.ps1
```

The prediction endpoint is:

```text
POST /v1/predictions/flight-delay?flight_id={flight_id}
```

It returns the delay probability, risk level, timestamp, model name, and exact model version used for the prediction.

The requested flight must be between its T−24h cutoff and scheduled departure. The exact response and error statuses are in the [API contract](https://github.com/Maull09/flightops-sentinel/blob/main/docs/api-contract.md).

The prediction response exposes a risk band, probability, timestamp, and exact model version. Sample responses and error behavior are documented in the [API contract](https://github.com/Maull09/flightops-sentinel/blob/main/docs/api-contract.md).

## Key Engineering Highlights

- **Cutoff-safe feature mart.** SQL derives predictive features from the read-only source and applies the T−24h eligibility boundary.
- **Chronological evaluation.** Training, validation, and the future holdout preserve departure order.
- **Versioned model serving.** FastAPI and Airflow batch scoring record the exact MLflow model version.
- **Reproducible local operations.** Docker Compose starts the platform. Helm templates and GitHub Actions cover packaged delivery.

## System Architecture

```mermaid
flowchart LR
    Source[(Read-only bookings schema)] --> Staging[Staging flight records]
    Staging --> Features[Features as of T-24h]
    Features --> Train[Chronological training and evaluation]
    Train --> Gate{Beats configured baseline?}
    Gate -->|Yes, after lineage is saved| Registry[MLflow champion alias]
    Gate -->|No| Retained[Tracked candidate]
    Registry --> API[FastAPI scoring]
    Registry --> Batch[Airflow batch scoring]
    Features --> API
    Features --> Batch
    API --> Metrics[Prometheus and Grafana]
```

Training records its data, model, and metrics in MLflow. Scoring resolves the approved model version once and records it with each prediction. See the [system design](https://github.com/Maull09/flightops-sentinel/blob/main/architecture.md) and [feature contract](https://github.com/Maull09/flightops-sentinel/blob/main/docs/feature-contract.md).

## Training & Promotion Workflow

```mermaid
flowchart LR
    Features[Cutoff-safe feature mart] --> Split[Chronological split]
    Split --> Candidate[Train and evaluate candidate]
    Split --> Baseline[Evaluate historical route baseline]
    Candidate --> Gate{Future-test metrics pass?}
    Baseline --> Gate
    Gate -->|Yes| Lineage[Save PostgreSQL lineage]
    Lineage --> Promote[Assign MLflow champion alias]
    Gate -->|No| Log[Retain tracked candidate]
```

A candidate can be tracked in MLflow without becoming eligible for serving. The API readiness check verifies that the champion alias resolves. The smoke test separately exercises the model artifact and database.

## Engineering Decisions

- Timestamps are timezone-aware.
- Training uses chronological splits, never random splits.
- Actual timestamps and final flight status never enter model features.
- The operational `bookings` schema remains read-only.
- API and batch scoring resolve the MLflow alias once and record the exact model version loaded.

Model promotion is gated by future-test ROC-AUC and PR-AUC. The API reports that it is unready when the champion alias cannot be resolved. See [MLflow lifecycle](https://github.com/Maull09/flightops-sentinel/blob/main/docs/mlflow-lifecycle.md) and [leakage audit](https://github.com/Maull09/flightops-sentinel/blob/main/docs/leakage-audit.md).

## Performance & Evaluation

### Future holdout

The recorded experiment split flights by scheduled departure. The historical route-delay rate led the logistic regression candidate on all three holdout metrics.

![Three holdout metric panels comparing logistic regression with the historical route-delay baseline](docs/images/baseline-comparison.svg)

| Candidate | ROC-AUC ↑ | PR-AUC ↑ | Brier score ↓ |
| --- | ---: | ---: | ---: |
| Logistic regression | 0.4836 | 0.0503 | 0.0514 |
| Historical route delay rate | 0.5437 | 0.0642 | 0.0494 |

The 0.06 alert threshold yielded 4.87% precision, 53.64% recall, and 8.93% F1. This logistic candidate was rejected for promotion. [Baseline report](https://github.com/Maull09/flightops-sentinel/blob/main/docs/baseline-results.md)

### Historical local serving check

A separate pre-refactor run sent 120 requests at concurrency 8 using champion version 24. It recorded 106 expected successes, 14 intentional unknown-flight responses, zero server errors, and a 2.38-second p95. This measures the documented local setup. [Serving evidence and environment](https://github.com/Maull09/flightops-sentinel/blob/main/docs/production-readiness.md)

## Technology Stack

| Layer | Tools |
| --- | --- |
| Data and features | PostgreSQL, SQL, pandas, psycopg |
| Training | Python 3.12, scikit-learn, XGBoost, LightGBM, Optuna |
| Registry and artifacts | MLflow, MinIO |
| Serving and scheduling | FastAPI, Uvicorn, Airflow |
| Infrastructure and telemetry | Docker Compose, Helm, Kubernetes, Prometheus, Grafana |
| Quality | pytest, Ruff, mypy, GitHub Actions, Trivy |

## Getting Started

- Python 3.12.10
- Docker Desktop
- At least 7 GB free disk space for the local source database and service volumes
- PowerShell on Windows

The source dataset is downloaded separately. It is about 558 MB compressed and remains Git-ignored under `data/`.

### Local setup

```powershell
git clone https://github.com/Maull09/flightops-sentinel.git
Set-Location flightops-sentinel
```

Run these commands from the repository root.

### 1. Configure Python and local secrets

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"

Copy-Item .env.example .env
```

Replace every `change-me` and `replace-with-*` value in `.env`. Never commit `.env`; it is ignored by Git.

### 2. Start infrastructure and restore the source database

```powershell
docker compose up -d postgres minio minio-init mlflow
.\scripts\download-demo-database.ps1
.\scripts\restore-demo-database.ps1
```

The restore script stops if a `demo` database already exists, avoiding an accidental overwrite of local data.

### 3. Create derived tables and features

```powershell
.\scripts\apply-migrations.ps1
.\scripts\refresh-staging.ps1
.\scripts\refresh-features.ps1
.\scripts\run-data-contracts.ps1
```

This creates and refreshes only the project-owned `staging`, `analytics`, and `ml` schemas.

### 4. Train a candidate

```powershell
.\.venv\Scripts\python.exe scripts\validate-training-data.py configs\training\logistic.yaml
.\.venv\Scripts\python.exe scripts\train-candidates.py configs\training\logistic.yaml
```

Available model configurations are `logistic`, `xgboost`, `lightgbm`, `random-forest`, and `extra-trees-balanced`. Each run logs to MLflow. An eligible run is registered and assigned the `champion` alias only after its PostgreSQL lineage record is saved.

See the [source restore runbook](https://github.com/Maull09/flightops-sentinel/blob/main/docs/runbooks/local-source-database.md) for setup details.

### Local services

| Service | Local address | Purpose |
| --- | --- | --- |
| PostgreSQL | `localhost:15432` | Source and project-owned relational data |
| MLflow | `http://localhost:5000` | Experiment tracking and model registry |
| FastAPI | `http://localhost:8000` | On-demand prediction and `/metrics` |
| Airflow | `http://localhost:8080` | Validation, feature, training, and batch DAGs |
| MinIO console | `http://localhost:9001` | Local MLflow artifact store |
| Grafana | `http://localhost:3300` | API observability dashboard |

Start Airflow after the source database, migrations, and feature mart are ready:

```powershell
docker compose up -d --build airflow-init airflow-api-server airflow-scheduler airflow-dag-processor
```

Use `docker compose down` to stop services while preserving volumes. Do not run `docker compose down -v` unless you intend to delete local data.

## Repository Structure

```text
src/flightops/       Application, training, scoring, and pipeline code
sql/                 Migrations, feature SQL, and data-contract checks
airflow/dags/        Thin orchestration DAGs
configs/training/    Versioned model-family configurations
scripts/             Local setup, refresh, training, and smoke-test commands
docker/              Service images and observability configuration
deploy/              Helm chart and environment values
docs/                Contracts, runbooks, architecture, and decisions
tests/               Unit and regression tests
```

## Testing & Validation

```powershell
.\.venv\Scripts\python.exe -m ruff format --check .
.\.venv\Scripts\python.exe -m ruff check .
.\.venv\Scripts\python.exe -m mypy src
.\.venv\Scripts\python.exe -m pytest
```

GitHub Actions runs the same Python checks, Docker Compose/Helm validation, and Trivy scans. Merges to `main` build and scan immutable API, pipeline, and Airflow images for GHCR.

The [delivery workflow](https://github.com/Maull09/flightops-sentinel/blob/main/docs/ci-cd.md) publishes commit-tagged images and deploys with Helm when the required cluster credentials and GitHub environments are configured.

## Limitations

The demo source is a historical snapshot. It does not include real-time weather, air-traffic control, crew, maintenance, or aircraft-rotation information. Schedule-congestion features assume schedules were published by the feature cutoff. The validation window is currently shared by tuning, calibration, and threshold selection; do not compare many candidate families against the same future test set without reserving a new holdout.

## Technical Documentation

- [System design](https://github.com/Maull09/flightops-sentinel/blob/main/architecture.md)
- [Feature contract](https://github.com/Maull09/flightops-sentinel/blob/main/docs/feature-contract.md)
- [Training pipeline](https://github.com/Maull09/flightops-sentinel/blob/main/docs/training-pipeline.md)
- [MLflow lifecycle](https://github.com/Maull09/flightops-sentinel/blob/main/docs/mlflow-lifecycle.md)
- [CI/CD and deployment](https://github.com/Maull09/flightops-sentinel/blob/main/docs/ci-cd.md)

## Contributions

Maull09 [built the MVP covering data, training, scoring, and operations](https://github.com/Maull09/flightops-sentinel/commit/22e2253), [updated CI scanning and documented local setup](https://github.com/Maull09/flightops-sentinel/commit/43d3dae), and [reduced the Airflow runtime dependencies](https://github.com/Maull09/flightops-sentinel/commit/438821f).

## License

The project code and documentation are available under the [MIT License](LICENSE).

The Python package uses the same MIT declaration in [pyproject.toml](pyproject.toml). The external [Airline Demo Database](https://postgrespro.com/community/demodb) is distributed by Postgres Professional under its own MIT license.

## Author

**Mohamad Maulana Firdaus Ramadhan**

[Portfolio](https://maulanafirdaus.tech) · [GitHub](https://github.com/Maull09) · [LinkedIn](https://id.linkedin.com/in/mohamad-maulana-firdaus-ramadhan)
