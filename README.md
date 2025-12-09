# MLOps Pipeline: Medicare Fraud Detection

End-to-end MLOps pipeline demonstrating CI/CD, IaC, and cloud-native data engineering.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           GitHub Actions (CI/CD)                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │    Lint      │→ │    Test      │→ │   Deploy     │→ │   Monitor    │    │
│  │ (ruff/black) │  │  (pytest)    │  │ (Terraform)  │  │ (Alerts)     │    │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Terraform (Infrastructure)                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │  S3 Buckets  │  │  IAM Roles   │  │  Databricks  │  │    Glue      │    │
│  │  (Data Lake) │  │  (Security)  │  │  (Compute)   │  │  (Catalog)   │    │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            Data Pipeline                                     │
│                                                                              │
│   ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐              │
│   │  S3     │ ──▶ │ Bronze  │ ──▶ │ Silver  │ ──▶ │  Gold   │              │
│   │ (Raw)   │     │ (Clean) │     │(Feature)│     │ (Model) │              │
│   └─────────┘     └─────────┘     └─────────┘     └─────────┘              │
│                                                                              │
│                    Databricks (Medallion Architecture)                       │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              ML Pipeline                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │   Feature    │→ │    Train     │→ │   MLflow     │→ │   Serve      │    │
│  │   Store      │  │   Model      │  │   Registry   │  │   (API)      │    │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 📁 Project Structure

```
mlops-pipeline/
├── .github/workflows/      # CI/CD pipelines
│   ├── ci.yml              # Lint, test on PR
│   ├── cd-dev.yml          # Deploy to dev
│   └── cd-prod.yml         # Deploy to prod
├── terraform/              # Infrastructure as Code
│   ├── modules/            # Reusable modules
│   │   └── databricks/     # Databricks resources
│   └── environments/       # Environment configs
│       ├── dev/
│       └── prod/
├── src/                    # Application code
│   ├── ingestion/          # Data ingestion
│   ├── transformation/     # ETL transformations
│   ├── ml/                 # ML training & inference
│   └── tests/              # Unit & integration tests
├── notebooks/              # Databricks notebooks
└── configs/                # Configuration files
```

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| CI/CD | GitHub Actions |
| IaC | Terraform |
| Cloud | AWS (S3, Glue, IAM) |
| Compute | Databricks |
| Processing | PySpark |
| ML | MLflow, scikit-learn, XGBoost |
| Testing | pytest, chispa |
| Linting | ruff, black, sqlfluff |

## 🚀 Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run tests locally
pytest src/tests/ -v

# 3. Deploy to dev (requires AWS + Databricks credentials)
cd terraform/environments/dev
terraform init
terraform plan
terraform apply
```

## 📚 Learning Objectives

1. **CI/CD**: Automated testing and deployment with GitHub Actions
2. **IaC**: Infrastructure provisioning with Terraform
3. **AWS**: S3, IAM, Glue integration
4. **Databricks**: Medallion architecture, Unity Catalog
5. **MLOps**: Model versioning, registry, serving
