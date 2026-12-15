# EXAMPLES

In this folder, you will find use cases that illustrate specific ML lifecycle topics. These examples are based on public datasets and, while they may not always reflect real-world scenarios, they are designed to demonstrate particular aspects of the ML lifecycle.

**Notebooks**

Notebooks under `mlflow_for_ml_dev/notebooks/local_model_serving/` are used to demonstrate how to make API requests interactively, while `examples/titanic/notebook/General_ML_Workflow.ipynb` demonstrates a complete self-contained MLflow multimodel workflow on the Titanic dataset.

## Prerequisites

Before running any script or notebook below, ensure you have either:

1. **Local environment:** installed dependencies and the repository package from the project root:
   ```bash
   pip install -r requirements.txt
   pip install -e .
   ```
2. **Docker container:** built and started the container using the root [Dockerfile](/Dockerfile) (see the main [README.md](/README.md)).

## How to run the examples

All example entry points are executable directly from the command line, thanks to the `if __name__ == "__main__":` blocks in each script. The general form is:

```bash
python path/to/script.py [arguments]
```

For files that contain more than one entry point (e.g. `examples/*/entrypoint.py`, `examples/iris_classifier/online_inference.py`), the **first argument selects the function**, and subsequent arguments are passed to it:

```bash
python examples/multi_model/entrypoint.py train_multi_model
python examples/multi_model/entrypoint.py inference_multimodel
python examples/student_performance/entrypoint.py log_sklearn_pipeline decision_tree
python examples/iris_classifier/online_inference.py mlflow_endpoints ping
```

For files with a single `main()` function (`train.py`, `inference.py`, `online_inference.py` in the other packages), simply run the file:

```bash
python examples/iris_classifier/train.py
python examples/iris_classifier/inference.py
```

> **Note:** For `online_inference.py` scripts, start the MLflow model server first (see the docstring at the top of each file), then run the script. The server ports used in these examples are:
>
> - **5000** for `iris_classifier`, `walmart_sales_regression`, and `diabetes_prediction`
> - **5001** for `digit_recognition`

---

## Titanic Multimodel Workflow

This example provides a self-contained Jupyter notebook ([General_ML_Workflow.ipynb](/examples/titanic/notebook/General_ML_Workflow.ipynb)) demonstrating an end-to-end classification workflow on the Titanic dataset using **Random Forest** and **Decision Tree** with MLflow.

- directory: `examples/titanic`
- dataset: `examples/titanic/datasets/Titanic.csv`
- notebook: [General_ML_Workflow.ipynb](/examples/titanic/notebook/General_ML_Workflow.ipynb)
- key MLflow features covered:
  - Local tracking URI (`examples/titanic/mlruns`) and `try / except` experiment creation & activation
  - **Parent, Child, and Grandchild Runs** (`nested=True`) for multimodel comparison and `GridSearchCV` hyperparameter tuning trials
  - Model evaluation using `mlflow.evaluate()` (`model_type="classifier"`), custom `EvaluationMetric` (`pr_auc`), and custom artifacts (`custom_pr_auc_curve.png`)
  - Custom `MultiTitanicClassifier` (`mlflow.pyfunc.PythonModel`) wrapping both tuned models
  - Saved evaluation summaries (`examples/titanic/evaluation/`) and model pipelines (`examples/titanic/model/`)

To inspect the tracked runs in the MLflow UI:

```bash
mlflow ui --backend-store-uri examples/titanic/mlruns
```

---

## Multi Model

This example wraps both `RandomForestClassifier` and `DecisionTreeClassifier` in a single `mlflow.pyfunc.PythonModel` (`MultiClassifier`), logs and evaluates it with `mlflow.evaluate()`, and assigns `champion` / `challenger` model aliases.

- package: `examples/multi_model`

### Available commands

| Command | Description |
|---|---|
| `python examples/multi_model/entrypoint.py train_multi_model [algo]` | Trains the multimodel, logs & evaluates it in MLflow, and sets `champion` / `challenger` aliases (`algo` defaults to `random_forest`, or `decision_tree`). |
| `python examples/multi_model/entrypoint.py inference_multimodel [algo]` | Loads `models:/multi_model@champion` and runs predictions. |

---

## Student Performance

This example trains a scikit-learn preprocessing + classification pipeline (`random_forest` or `decision_tree`) on the Student Performance dataset, logs the pipeline with signature & input example, and evaluates it using `mlflow.evaluate()`.

- package: `examples/student_performance`

### Available commands

| Command | Description |
|---|---|
| `python examples/student_performance/entrypoint.py log_sklearn_pipeline [algo]` | Trains, logs, and evaluates the pipeline (`algo`: `random_forest` or `decision_tree`, default `random_forest`). |
| `python examples/student_performance/entrypoint.py student_performance_inference [algo]` | Searches MLflow runs for the best `eval_f1_score` and runs inference. |

---

## Iris Classifier

This example uses the classic Iris dataset, which is included in the scikit-learn package. The dataset provides a simple, well-known classification problem, making it ideal for demonstrating machine learning workflows.

- package: `examples/iris_classifier`
- dataset source: [sklearn load_iris method](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html)
- associated inference notebook: [deploying_local_iris_model.ipynb](/mlflow_for_ml_dev/notebooks/local_model_serving/deploying_local_iris_model.ipynb)

### Available commands

| Command | Description |
|---|---|
| `python examples/iris_classifier/train.py` | Trains the model and registers it as **Iris_Classifier_Model**. The model is set with alias **production**. |
| `python examples/iris_classifier/inference.py` | Performs batch inference. |
| `python examples/iris_classifier/online_inference.py mlflow_endpoints [endpoint]` | Calls a serving endpoint (`ping`, `health`, `version`). |
| `python examples/iris_classifier/online_inference.py invocation_csv` | Performs online inference using a `text/csv` payload. |
| `python examples/iris_classifier/online_inference.py invocation_json` | Performs online inference using an `application/json` payload. |

Before running any of the `online_inference.py` commands, ensure that the model has been trained and registered (using `train.py`) and that a local serving process is running:

```bash
mlflow models serve -m models:/Iris_Classifier_Model@production -p 5000 --env-manager local
```

### Local Inference Server for Iris Model

This folder includes a lightweight FastAPI application that loads the Iris classifier model via MLflow. It exposes a single endpoint for performing online inference, allowing you to send prediction requests and receive results in real time.

**To run the local inference server:**

```bash
fastapi dev examples/iris_inference_server
```

**To use the local endpoint, run the following Python code:**

```python
import json
import requests

headers = {"Content-Type": "application/json"}
url = "http://127.0.0.1:8000/predict"  # 8000 corresponds with the port
data = {"features": [1.4, 3.2, 1.3, 2.5]}
response = requests.post(url=url, headers=headers, data=json.dumps(data))
if response.status_code == 200:
    print(response.json())
else:
    print(response.text)
```

---

## Digit Recognition

This example uses a public dataset from Kaggle. For more details about the dataset, click [here](https://www.kaggle.com/datasets/bhavikjikadara/handwritten-digit-recognition).

- package: `examples/digit_recognition`
- dataset source: [kaggle dataset](https://www.kaggle.com/datasets/bhavikjikadara/handwritten-digit-recognition)
- associated inference notebook: [deploying_local_digit_recognizer.ipynb](/mlflow_for_ml_dev/notebooks/local_model_serving/deploying_local_digit_recognizer.ipynb)

### Available commands

| Command | Description |
|---|---|
| `python examples/digit_recognition/train.py` | Trains the model and registers it as **Digit_Recognition_Model**. The model is set with alias **production**. |
| `python examples/digit_recognition/inference.py` | Performs batch inference. |
| `python examples/digit_recognition/online_inference.py` | Performs online inference. |

Before running `online_inference.py`, ensure that the model has been trained and registered (using `train.py`) and that a local serving process is running **on port 5001**:

```bash
mlflow models serve -m models:/Digit_Recognition_Model@production -p 5001 --env-manager local
```

---

## Diabetes Prediction

This example uses a publicly available dataset from Kaggle and demonstrates the importance of packaging all necessary code dependencies with your model to ensure reproducibility and smooth deployment. It also introduces the MLflow command for building a Docker image tailored to a specific model, enabling consistent and portable deployments.

- package: `examples/diabetes_prediction`
- dataset source: [Kaggle Dataset](https://www.kaggle.com/datasets/iammustafatz/diabetes-prediction-dataset)
- associated inference notebook: [deploying_local_diabetes_prediction.ipynb](/mlflow_for_ml_dev/notebooks/local_model_serving/deploying_local_diabetes_prediction.ipynb)

### Available commands

| Command | Description |
|---|---|
| `python examples/diabetes_prediction/train.py` | Trains the model and registers two variants: **Diabetes_Prediction_Model** (without code paths) and **Diabetes_Prediction_Model_code** (with `infer_code_paths=True`). Both are set with alias **production**. |
| `python examples/diabetes_prediction/inference.py` | Performs batch inference. |
| `python examples/diabetes_prediction/online_inference.py` | Performs online inference. |

Before running `online_inference.py`, ensure that the model has been trained and registered (using `train.py`) and that a local serving process is running **on port 5000**:

```bash
mlflow models serve -m models:/Diabetes_Prediction_Model_code@production -p 5000 --env-manager local
```

> **Note:** the example uses the `_code` variant of the model, because the custom pyfunc class is packaged together with its code path.

### Generating a Docker image

You can easily build a Docker image for your model using MLflow. The following command generates the image, assuming Docker is installed and running on your machine:

```bash
mlflow models build-docker --model-uri <MODEL URI> -n IMAGE_NAME
```

For example, to generate a Docker image for the Diabetes Prediction model:

```bash
mlflow models build-docker \
  --model-uri models:/Diabetes_Prediction_Model_code@production \
  -n diabetes_prediction_model
```

---

## Walmart Sales

This example utilizes a public dataset containing Walmart sales data over a defined period. The main objective is to showcase how to deploy multiple models through a single serving endpoint. In this scenario, a separate model is trained for each store, and all store-specific models are saved as artifacts when registering the final model. This approach enables flexible and scalable deployment for store-level predictions.

- package: `examples/walmart_sales_regression`
- dataset source: [Kaggle Dataset](https://www.kaggle.com/datasets/mikhail1681/walmart-sales)
- associated inference notebook: [deploying_local_sales_regressor.ipynb](/mlflow_for_ml_dev/notebooks/local_model_serving/deploying_local_sales_regressor.ipynb)

### Available commands

| Command | Description |
|---|---|
| `python examples/walmart_sales_regression/train.py` | Trains the model and registers it under the name configured in `configs.yaml`. The model is set with alias **production**. |
| `python examples/walmart_sales_regression/inference.py` | Performs batch inference. |
| `python examples/walmart_sales_regression/online_inference.py` | Performs online inference. |

> **Before running any of these commands**, open the corresponding script and update the hardcoded `data_path` to point to the location of `Walmart_Sales.csv` on your machine. The default in the code (`Downloads/sales-walmart/Walmart_Sales.csv`) will almost certainly not exist on your system.

Before running `online_inference.py`, ensure that the model has been trained and registered and that a local serving process is running **on port 5000**. Note that the registered model name in `configs.yaml` must match the `--model-uri` you pass to `mlflow models serve` (for example `walmart-store-sales-regressor`):

```bash
mlflow models serve -m models:/walmart-store-sales-regressor@production -p 5000 --env-manager local
```