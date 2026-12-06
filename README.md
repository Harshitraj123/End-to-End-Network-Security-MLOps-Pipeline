<div align="center">

# Network Security MLOps Pipeline

**Phishing-related classification · Modular ML training · Model serving**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Data-47A248?logo=mongodb&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-Tracking-0194E2?logo=mlflow&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Serving-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Container-2496ED?logo=docker&logoColor=white)

[Architecture](#architecture) · [Quick start](#quick-start) · [API](#api-reference) · [Validation](#validation-and-limitations)

</div>

---

## Overview

An end-to-end machine learning engineering project for classifying phishing-related tabular network data. Instead of treating model training as a standalone notebook, the repository separates ingestion, validation, preprocessing, training, tracking and inference into reusable components.

The project demonstrates how to move a supervised classification workflow toward reproducible MLOps. The API, container and cloud integration code are present; a successful production deployment is not asserted.

## Capabilities

| Component | Implementation |
| --- | --- |
| Ingestion | CSV-to-MongoDB ingestion, feature store, 80/20 train-test split |
| Validation | Schema checks and numerical drift reports using the two-sample KS test |
| Transformation | KNN missing-value imputation, reusable preprocessing, NumPy artifacts |
| Training | Multiple classifiers and GridSearchCV hyperparameter search |
| Evaluation | Precision, recall and F1-score; MLflow experiment logging |
| Serving | FastAPI training trigger and CSV prediction endpoint |
| Infrastructure | Docker image, S3 synchronization helpers, CI workflow scaffold |

## Architecture

```mermaid
flowchart TD
    A[Phishing dataset] --> B[(MongoDB)]
    B --> C[Data ingestion]
    C --> D[Schema validation and drift detection]
    D --> E[KNN imputation and transformation]
    E --> F[Model training and comparison]
    F --> G[Model and preprocessor artifacts]
    F --> H[MLflow tracking]
    G --> I[FastAPI prediction]
    G -. Cloud integration .-> J[(Amazon S3)]
    K[CSV upload] --> I
    I --> L[Prediction output]
```

The training pipeline uses configuration and artifact entities to pass outputs between stages. The target column is `Result`, with feature definitions in [schema.yaml](data_schema/schema.yaml).

## Repository structure

```text
.
├── Network_Data/phisingData.csv
├── data_schema/schema.yaml
├── networksecurity/
│   ├── components/       # Ingestion, validation, transformation, training
│   ├── constant/         # Pipeline settings
│   ├── entity/           # Configuration and artifact definitions
│   ├── pipeline/         # Training and prediction orchestration
│   ├── cloud/            # S3 synchronization
│   ├── utils/            # Serialization, metrics and estimator
│   ├── exception/
│   └── logging/
├── templates/table.html
├── .github/workflows/main.yml
├── app.py                # FastAPI application
├── main.py               # Local component execution
├── push_data.py           # Populate MongoDB
├── Dockerfile
├── requirements.txt
└── setup.py
```

## Quick start

**Requirements:** Python 3.12 (matching the Docker image), Git, and a MongoDB instance or Atlas cluster. Use a dedicated development database.

```bash
git clone https://github.com/Harshitraj123/End-to-End-Network-Security-MLOps-Pipeline.git
cd End-to-End-Network-Security-MLOps-Pipeline
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Create a private `.env` in the repository root:

```dotenv
MONGO_DB_URL=mongodb://localhost:27017
```

For Atlas, substitute your own connection string. Check the database and collection constants in [training_pipeline](networksecurity/constant/training_pipeline/__init__.py) before inserting records.

### Ingest and train

```bash
python push_data.py
python main.py
```

Run ingestion only when the collection needs populating; repeated insertion may duplicate records. Inspect logs, the drift report, transformed arrays and model artifacts after training.

### Run the API

```bash
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

Open [Swagger UI](http://localhost:8000/docs). Prediction expects a compatible CSV and the saved `final_model/model.pkl` and `final_model/preprocessor.pkl` artifacts. Verify both exist and can be loaded.

## API reference

| Method | Route | Description |
| --- | --- | --- |
| GET | `/` | Redirect to API documentation |
| GET | `/train` | Run the training pipeline, including configured artifact synchronization |
| POST | `/predict` | Upload a CSV in the multipart field `file` and generate predictions |

Example after successful training:

```bash
curl -X POST http://localhost:8000/predict -F "file=@sample.csv"
```

Use a CSV with the expected feature columns, without the target label. The prediction route adds a `predicted_column` and writes an output file.

## Experiment tracking

MLflow records classification metrics and model information. For reproducible comparison, record the dataset version, split, parameters and actual validation/test metrics for each run. A benchmark table is intentionally omitted until results are measured.

## Containerization

```bash
docker build -t network-security .
docker run --rm --env-file .env -p 127.0.0.1:8000:8000 network-security
```

Configure database connectivity from the container and provide authorized cloud configuration only if required. A MongoDB address of localhost inside a container refers to that container, not the host.

## Validation and limitations

- The current model-selection utility uses R² on the test set. Replace this with classification-based cross-validation selection and reserve an untouched test set before reporting model quality.
- Verify that the serialized artifact is a fitted model instance and that training and inference use the same preprocessing.
- The GitHub Actions workflow currently echoes lint/test commands; it is a CI scaffold, not evidence of passing automated tests.
- S3 synchronization requires configured AWS access and a suitable bucket. Cloud deployment and container execution need environment-specific verification.
- The API is intended for controlled local development. Add authentication, request limits, robust validation and safe concurrency before exposing training or prediction publicly.
- Review source and Git history for credentials; rotate any exposed secrets and keep database/cloud credentials outside version control.

## Roadmap

- [ ] Correct model selection and artifact serialization
- [ ] Add unit, integration and inference regression tests
- [ ] Record measured classification metrics
- [ ] Configure real CI checks and reproducible builds
- [ ] Harden API security and deployment configuration

## Author

**Harshit Raj** — Computer Science & Engineering · Data Science · AI/ML · MLOps

[GitHub](https://github.com/Harshitraj123) · [LinkedIn](https://www.linkedin.com/in/harshitraj010204)

No formal open-source license is currently included.
