<div align="center">

# 🚗 Vehicle Data MLOps Pipeline

### An end-to-end, production-style machine learning system: from raw data in MongoDB to a live, auto-deployed web app on AWS.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-S3%20%7C%20ECR%20%7C%20EC2-FF9900?logo=amazonaws&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Status](https://img.shields.io/badge/Status-Deployed-brightgreen)

[Overview](#-overview) •
[Architecture](#-architecture) •
[Features](#-key-features) •
[Tech Stack](#-tech-stack) •
[Project Structure](#-project-structure) •
[Getting Started](#-getting-started) •
[Deployment](#-cicd--deployment)

</div>

---

## 📌 Overview

This project demonstrates how to take a machine learning model **beyond a notebook** and ship it the way real teams do: modular code, reproducible environments, automated validation, a cloud model registry, containerization, and **fully automated CI/CD**.

Every stage of the ML lifecycle is its own component with typed configs and artifacts, so each step is testable, traceable, and replaceable.

> **What this showcases:** MLOps design patterns, cloud engineering (AWS), data engineering (MongoDB), containerization (Docker), and CI/CD automation, in a single repository.

---

## 🏗 Architecture

```mermaid
flowchart LR
    A[(MongoDB Atlas)] --> B[Data Ingestion]
    B --> C[Data Validation]
    C --> D[Data Transformation]
    D --> E[Model Trainer]
    E --> F[Model Evaluation]
    F -->|better than production by threshold| G[Model Pusher]
    G --> H[(AWS S3 Model Registry)]
    H --> I[Prediction Pipeline]
    I --> J[Web App :5080]

    subgraph CICD [CI/CD]
        K[GitHub Push] --> L[GitHub Actions Self-Hosted Runner]
        L --> M[Docker Build]
        M --> N[(AWS ECR)]
        N --> O[AWS EC2 Deployment]
    end

    O --> J
```

### Development workflow used for every component

```
constants → config_entity → artifact_entity → component → pipeline → app.py / demo.py
```

---

## ✨ Key Features

| Area | What's implemented |
|---|---|
| 🧱 **Modular architecture** | Config-driven components with separate `config_entity` and `artifact_entity` classes for clean, traceable data flow |
| 🗄 **Cloud data source** | Data stored in **MongoDB Atlas**, fetched via a dedicated data-access layer and converted to DataFrames |
| ✅ **Data validation** | Schema-driven checks using `schema.yaml` to catch data issues before training |
| 🔄 **Data transformation** | Reproducible preprocessing and feature engineering, packaged with the model |
| 🤖 **Model training** | Training component wrapped in a custom estimator class for consistent save/load/predict |
| 📊 **Model evaluation gate** | New model is promoted **only if** it beats the production model by a configurable threshold (`0.02`) |
| ☁️ **Model registry** | Models pushed to and pulled from **AWS S3** (`model-registry`) |
| 🔮 **Prediction pipeline** | Flask-style web app with HTML templates and static assets for real-time inference |
| 🔁 **Retraining on demand** | Trigger a full training run from the `/training` route |
| 📝 **Custom logging & exceptions** | Centralized logger and exception handling for debuggable pipelines |
| 🐳 **Containerized** | Dockerfile and `.dockerignore` for portable, consistent builds |
| 🚀 **Automated CI/CD** | Every push builds the image, stores it in ECR, and redeploys on EC2 |
| 🔐 **Secrets management** | Credentials via environment variables and GitHub Secrets, never committed |

---

## 🛠 Tech Stack

| Layer | Tools |
|---|---|
| **Language** | Python 3.10 |
| **Data Storage** | MongoDB Atlas (M0 cluster) |
| **ML / Data** | pandas, NumPy, scikit-learn *(update with your exact libraries)* |
| **Config & Schema** | YAML (`schema.yaml`), Python constants |
| **Cloud** | AWS S3, AWS ECR, AWS EC2 (Ubuntu 24.04), AWS IAM |
| **Containerization** | Docker |
| **CI/CD** | GitHub Actions with a self-hosted runner on EC2 |
| **Packaging** | `setup.py`, `pyproject.toml` (local package imports) |
| **Environment** | Conda virtual environment |
| **Web App** | Python web app with HTML templates and static assets, served on port 5080 |

---

## 📂 Project Structure

```
├── .github/workflows/aws.yaml     # CI/CD pipeline definition
├── notebook/                      # MongoDB demo, EDA & feature engineering
├── src/
│   ├── components/                # data_ingestion, data_validation,
│   │                              # data_transformation, model_trainer,
│   │                              # model_evaluation, model_pusher
│   ├── configuration/             # MongoDB & AWS connection logic
│   ├── constants/                 # Project-wide constants
│   ├── data_access/               # Fetch data from MongoDB → DataFrame
│   ├── entity/                    # config_entity, artifact_entity,
│   │                              # estimator, s3_estimator
│   ├── aws_storage/               # Push/pull models to/from S3
│   ├── pipeline/                  # Training & prediction pipelines
│   ├── logger/                    # Custom logging
│   ├── exception/                 # Custom exception handling
│   └── utils/                     # Shared helper functions
├── config/schema.yaml             # Dataset schema for validation
├── static/ & templates/           # Web UI assets
├── app.py                         # Application entry point
├── demo.py                        # Pipeline test runner
├── template.py                    # Project scaffolding script
├── Dockerfile
├── requirements.txt
├── setup.py
└── pyproject.toml
```

---

## 🚀 Getting Started

### 1. Clone and set up the environment

```bash
git clone <your-repo-url>
cd <your-repo-name>

conda create -n vehicle python=3.10 -y
conda activate vehicle
pip install -r requirements.txt
pip list   # confirm local packages are installed
```

### 2. Configure MongoDB Atlas

1. Create a free **M0** cluster on [MongoDB Atlas](https://www.mongodb.com/atlas).
2. Create a database user and allow network access.
3. Copy your connection string (Driver: Python 3.6 or later).
4. Push the dataset from `notebook/mongoDB_demo.ipynb` into your cluster.

### 3. Set environment variables

**Bash**
```bash
export MONGODB_URL="mongodb+srv://<username>:<password>@<cluster>..."
export AWS_ACCESS_KEY_ID="<your-access-key>"
export AWS_SECRET_ACCESS_KEY="<your-secret-key>"
```

**PowerShell**
```powershell
$env:MONGODB_URL = "mongodb+srv://<username>:<password>@<cluster>..."
$env:AWS_ACCESS_KEY_ID = "<your-access-key>"
$env:AWS_SECRET_ACCESS_KEY = "<your-secret-key>"
```

> ⚠️ Never commit credentials. The `artifact/` directory is also listed in `.gitignore`.

### 4. Run the pipeline

```bash
python demo.py     # run the training pipeline end to end
python app.py      # start the web application
```

---

## ☁️ AWS Setup

| Service | Purpose | Notes |
|---|---|---|
| **IAM** | Programmatic access for the app and for CI/CD | Use separate users and apply least privilege |
| **S3** | Model registry | Public access blocked; models stored under `model-registry` |
| **ECR** | Docker image storage | Repository: `vehicleproj` |
| **EC2** | Application hosting | Ubuntu 24.04, T2 Medium, Docker installed |

---

## 🔁 CI/CD & Deployment

Every `git push` triggers an automated pipeline:

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub
    participant R as Self-Hosted Runner (EC2)
    participant ECR as AWS ECR
    participant App as Live App

    Dev->>GH: git push
    GH->>R: Trigger workflow
    R->>R: Build Docker image
    R->>ECR: Push image
    R->>App: Pull image and restart container
    App-->>Dev: Updated app live on :5080
```

**One-time setup**

1. Add the Dockerfile, `.dockerignore`, and `.github/workflows/aws.yaml`.
2. Create the ECR repository and launch the EC2 instance.
3. Install Docker on EC2:
   ```bash
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh
   sudo usermod -aG docker ubuntu
   newgrp docker
   ```
4. Register EC2 as a **GitHub self-hosted runner** (Settings → Actions → Runners).
5. Add GitHub Secrets: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`, `ECR_REPO`.
6. Open **port 5080** in the EC2 security group inbound rules.

**Access the app:** `http://<EC2-public-ip>:5080`
**Retrain the model:** `http://<EC2-public-ip>:5080/training`

---

## 📈 Results

<!-- Replace with your real numbers and screenshots to make this section shine -->

| Metric | Value |
|---|---|
| Model | `<your model>` |
| Accuracy / F1 / ROC-AUC | `<add your metrics>` |
| Dataset size | `<rows × columns>` |

![App Screenshot](static/screenshot.png)

---

## 🔭 Roadmap

- [ ] Add experiment tracking (e.g., MLflow)
- [ ] Add unit and integration tests in CI
- [ ] Add data and model drift monitoring
- [ ] Replace broad IAM permissions with least-privilege policies
- [ ] Add HTTPS with a load balancer or reverse proxy

---

## 👤 Author

**Dhiraj**
Quantitative finance and machine learning enthusiast.

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?logo=github)](https://github.com/<your-username>)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/<your-profile>)

---

<div align="center">

⭐ If you found this project useful, consider giving it a star!

</div>
