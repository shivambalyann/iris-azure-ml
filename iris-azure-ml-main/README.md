# Iris Azure ML Classification Project

A practical machine learning project that trains and exports two versioned Random Forest models for Iris flower classification. The project supports local training and execution as an Azure Machine Learning command job.

## Project Overview

The training script:

- Loads the built-in Iris dataset from scikit-learn.
- Renames feature columns to descriptive names.
- Creates a stratified 80/20 train-test split.
- Trains one model with 50 estimators and another with 100 estimators.
- Reports test accuracy for each model.
- Saves both models in MLflow's scikit-learn format.

## Features

- Two reproducible model versions
- MLflow model packaging with signatures and input examples
- Local training with pinned Python dependencies
- Azure Machine Learning job configuration
- Sample data and inference request payload

## Model Versions

| Version | Estimator count | Output directory |
| --- | ---: | --- |
| v1 | 50 | `outputs/model-v1/` |
| v2 | 100 | `outputs/model-v2/` |

Both models predict one of three Iris species:

| Class ID | Species |
| ---: | --- |
| 0 | Setosa |
| 1 | Versicolor |
| 2 | Virginica |

## Input Features

The model expects four numeric measurements:

| Feature | Description |
| --- | --- |
| `sepal_length` | Sepal length in centimeters |
| `sepal_width` | Sepal width in centimeters |
| `petal_length` | Petal length in centimeters |
| `petal_width` | Petal width in centimeters |

## Project Structure

```text
.
├── train.py          # Loads data, trains models, and saves MLflow artifacts
├── train-job.yml     # Azure Machine Learning command job definition
├── conda.yml         # Conda environment for Azure ML
├── requirements.txt  # Python dependencies for local execution
├── flowers.csv       # Example input records
├── request.json      # Example Azure-style inference payload
├── .gitignore        # Excludes virtual environments and generated output
└── outputs/          # Generated model directories (created during training)
```

## Prerequisites

### Local Training

- Python 3.11
- `pip`
- A virtual environment is recommended

### Azure Machine Learning

- An Azure subscription
- Azure CLI
- The Azure Machine Learning CLI extension (`ml`)
- An Azure Machine Learning workspace
- A compute cluster named `iris-cpu`
- Permission to create command jobs in the workspace

## Local Setup and Training

1. Clone the repository:

   ```bash
   git clone https://github.com/LOKESHBOOTU/iris-azure-ml.git
   cd iris-azure-ml
   ```

2. Create and activate a virtual environment:

   ```bash
   python3.11 -m venv .venv
   source .venv/bin/activate
   ```

   On Windows PowerShell, activate the environment with:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

3. Install dependencies:

   ```bash
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```

4. Train the models:

   ```bash
   python train.py
   ```

The command prints the test accuracy for each model and creates:

```text
outputs/model-v1/
outputs/model-v2/
```

The `outputs/` directory is ignored by Git.

## Run in Azure Machine Learning

First, install and authenticate the Azure CLI:

```bash
az extension add --name ml
az login
```

Set the Azure subscription used for the workspace:

```bash
az account set --subscription "<subscription-id-or-name>"
```

Submit the command job from the repository root:

```bash
az ml job create \
  --file train-job.yml \
  --resource-group "<resource-group>" \
  --workspace-name "<workspace-name>"
```

The job definition:

- Runs `python train.py` from the repository directory.
- Uses the `iris-classroom` Conda environment.
- Runs on the Azure ML compute target named `iris-cpu`.
- Writes experiment results to `iris-ci-training`.

Before submitting the job, confirm that a compute cluster or instance named `iris-cpu` exists in the target workspace and update `train-job.yml` if it uses a different name.

## Sample Inference Input

`request.json` contains a sample payload with three Iris records:

```json
{
  "input_data": {
    "columns": ["sepal_length", "sepal_width", "petal_length", "petal_width"],
    "index": [0, 1, 2],
    "data": [[5.1, 3.5, 1.4, 0.2], [7.0, 3.2, 4.7, 1.4], [6.3, 3.3, 6.0, 2.5]]
  }
}
```

`flowers.csv` provides the same example measurements in CSV format.

## Generated Model Format

Each model directory is an MLflow model package and includes the serialized scikit-learn model, model metadata, an MLflow signature, an input example, and dependency requirements. When registering or deploying a model, use the appropriate `outputs/model-v1/` or `outputs/model-v2/` directory as the model source.

## Dependencies

| Package | Version |
| --- | --- |
| Python | 3.11 |
| MLflow | 2.17.2 |
| scikit-learn | 1.5.2 |
| pandas | 2.2.3 |
| NumPy | 1.26.4 |

## Troubleshooting

- **No module named `mlflow`**: Activate the virtual environment and run `python -m pip install -r requirements.txt`.
- **Azure compute `iris-cpu` not found**: Create or attach a compute cluster with that name, or update `train-job.yml`.
- **Azure CLI cannot find `ml` commands**: Run `az extension add --name ml` and verify it with `az ml -h`.
- **A previous model version remains**: `train.py` removes and recreates each existing model directory before saving it.
