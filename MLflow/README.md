# MLflow for Machine Learning Development

This repository contains code examples and notebooks for the **MLflow for Machine Learning Development** course. It covers experiment tracking fundamentals, traditional ML model evaluation, and local model serving use cases.

---

## Notebooks

A series of notebooks is provided to follow along the course. There are two folders with notebooks addressing two main topics.

### Experiment Tracking Fundamentals

The fundamentals of experiment tracking and machine learning development with MLflow are explored in the notebooks under this topic. It addresses the concepts of Experiment and Run, and the metadata involved during ML model development, such as metrics, artifacts, parameters, and tags. Additionally, it covers tracking ML models using MLflow flavors, including how to provide signatures, input examples, and other metadata with the model.

Custom model creation is also addressed in this section, demonstrating how to use the Pyfunc Flavor to define your custom model using a Python function or Python class. Finally, it covers concepts associated with the Model Registry, including Model objects, Model versions, aliases, and Model Registry operations.

### Traditional ML Model Evaluation

This section focuses on evaluating traditional machine learning models using the `mlflow.evaluate` method. It provides an overview of model evaluation fundamentals, including how to assess model performance. Additionally, it demonstrates how to define custom metrics to tailor evaluations to specific use cases and create custom artifacts to enhance the evaluation process. These concepts are essential for gaining deeper insights into model behavior and improving the overall quality of machine learning workflows.

---

## Package: `mlflow_for_ml_dev`

To run the notebooks, it is important to create the virtual environment with the required libraries, such as jupyter and the respective kernel. In addition, you need packages such as `sklearn`, `mlflow` and `pandas`.

---

## Setup

You can run this repository either **locally using a Python virtual environment** or **inside a Docker container**.

### Option A: Local Virtual Environment

#### 1. Create a virtual environment

```bash
python -m venv .venv
```

#### 2. Activate the environment

Depending on the terminal / OS you are using:

- **Command Prompt (`cmd`):**

  ```cmd
  .venv\Scripts\activate
  ```

- **PowerShell:**

  ```powershell
  .venv\Scripts\Activate.ps1
  ```

- **Git Bash (Windows):**

  ```bash
  source .venv/Scripts/activate
  ```

- **Linux / macOS:**

  ```bash
  source .venv/bin/activate
  ```

#### 3. Install requirements & local package (`setup.py`)

```bash
pip install -r requirements.txt
pip install -e .
```

> **Important:** `pip install -e .` installs `mlflow_for_ml_dev` and `examples` in editable mode so imports across notebooks and example scripts work from any directory.

---

### Option B: Run with Docker

A [Dockerfile](/Dockerfile) is included so anyone forking or cloning the repository can immediately build the image and run the container with all dependencies (`requirements.txt` and `pip install -e .`) pre-installed.

#### 1. Build the Docker image

```bash
docker build -t mlflow-for-ml-dev .
```

#### 2. Run the container

- **Start Jupyter Lab (default command, exposes Jupyter `8888`, MLflow UI/serving `5000`, `5001`, and FastAPI `8000`):**

  - **Linux / macOS / Git Bash:**
    ```bash
    docker run -it --rm -p 8888:8888 -p 5000:5000 -p 5001:5001 -p 8000:8000 -v "$(pwd):/app" mlflow-for-ml-dev
    ```
  - **Windows PowerShell:**
    ```powershell
    docker run -it --rm -p 8888:8888 -p 5000:5000 -p 5001:5001 -p 8000:8000 -v "${PWD}:/app" mlflow-for-ml-dev
    ```
  - **Windows Command Prompt (`cmd`):**
    ```cmd
    docker run -it --rm -p 8888:8888 -p 5000:5000 -p 5001:5001 -p 8000:8000 -v "%cd%:/app" mlflow-for-ml-dev
    ```

  > **Note:** `${PWD}` only works in PowerShell. If you're using Command Prompt (`cmd`), use `%cd%` instead. Using `${PWD}` in `cmd` will cause Docker to treat it as a literal volume name and fail with `invalid characters for a local volume name`.

- **Open an interactive shell inside the container** (to run example scripts or start `mlflow ui`):

  - **Linux / macOS / Git Bash:**
    ```bash
    docker run -it --rm -p 5000:5000 -p 5001:5001 -p 8000:8000 -v "$(pwd):/app" mlflow-for-ml-dev bash
    ```
  - **Windows PowerShell:**
    ```powershell
    docker run -it --rm -p 5000:5000 -p 5001:5001 -p 8000:8000 -v "${PWD}:/app" mlflow-for-ml-dev bash
    ```
  - **Windows Command Prompt (`cmd`):**
    ```cmd
    docker run -it --rm -p 5000:5000 -p 5001:5001 -p 8000:8000 -v "%cd%:/app" mlflow-for-ml-dev bash
    ```

- **Launch MLflow UI directly:**

  - **Linux / macOS / Git Bash:**
    ```bash
    docker run -it --rm -p 5000:5000 -v "$(pwd):/app" mlflow-for-ml-dev mlflow ui --host 0.0.0.0 --port 5000
    ```
  - **Windows PowerShell:**
    ```powershell
    docker run -it --rm -p 5000:5000 -v "${PWD}:/app" mlflow-for-ml-dev mlflow ui --host 0.0.0.0 --port 5000
    ```
  - **Windows Command Prompt (`cmd`):**
    ```cmd
    docker run -it --rm -p 5000:5000 -v "%cd%:/app" mlflow-for-ml-dev mlflow ui --host 0.0.0.0 --port 5000
    ```

  For the Titanic example (whose local tracking store is in `examples/titanic/mlruns`), run:

  ```bash
  mlflow ui --host 0.0.0.0 --port 5000 --backend-store-uri examples/titanic/mlruns
  ```

---

### Running the example scripts

See [examples/README.md](/examples/README.md) for detailed instructions on every example. All example entry points are executable directly from the command line, thanks to the `if __name__ == "__main__":` blocks in each file. Run any script with:

```bash
python path/to/script.py [arguments]
```

Examples:

```bash
# Student performance: train (default algo = random_forest) or inference
python examples/student_performance/entrypoint.py log_sklearn_pipeline
python examples/student_performance/entrypoint.py log_sklearn_pipeline decision_tree
python examples/student_performance/entrypoint.py student_performance_inference

# Multi model
python examples/multi_model/entrypoint.py train_multi_model
python examples/multi_model/entrypoint.py inference_multimodel

# Iris classifier
python examples/iris_classifier/train.py
python examples/iris_classifier/inference.py
python examples/iris_classifier/online_inference.py mlflow_endpoints ping
python examples/iris_classifier/online_inference.py invocation_csv
python examples/iris_classifier/online_inference.py invocation_json

# Digit recognition
python examples/digit_recognition/train.py
python examples/digit_recognition/inference.py
python examples/digit_recognition/online_inference.py

# Walmart sales regression
python examples/walmart_sales_regression/train.py
python examples/walmart_sales_regression/inference.py
python examples/walmart_sales_regression/online_inference.py

# Diabetes prediction
python examples/diabetes_prediction/train.py
python examples/diabetes_prediction/inference.py
python examples/diabetes_prediction/online_inference.py
```

> **Note:** For the `online_inference.py` scripts, start the MLflow model server first (see the docstring at the top of each file). The server ports are:
>
> - **5000** for `iris_classifier`, `walmart_sales_regression`, and `diabetes_prediction`
> - **5001** for `digit_recognition`

---

## Content

### Experiment Tracking with MLflow

- `mlflow_for_ml_dev` package
  - notebooks
    - Experiment Tracking Fundamentals
      - Starting with MLflow Experiments. Notebook: [1_1_experiments_create_experiments](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/1_1_experiments_create_experiments.ipynb)
      - Retrieve Experiments. Notebook: [1_2_experiments_retrieve_experiment](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/1_2_experiments_retrieve_experiments.ipynb)
      - Updating Experiments. Notebook: [1_3_experiments_update_experiments](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/1_3_experiments_update_experiments.ipynb)
      - Deleting experiments. Notebook: [1_4_experiments_delete_experiments](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/1_4_experiments_delete_experiments.ipynb)
      - Starting with MLflow runs. Notebook: [2_1_runs_create_run](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/2_1_runs_create_run.ipynb)
      - Retrieving runs. Notebook: [2_2_runs_retrieve_run](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/2_2_runs_retrieve_run.ipynb)
      - Updating runs. Notebook: [2_3_runs_update_run](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/2_3_runs_update_run.ipynb)
      - Nested runs. Notebook: [2_4_runs_nested_run](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/2_4_runs_nested_runs.ipynb)
      - Delete a run. Notebook: [2_5_runs_delete_run](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/2_5_runs_delete_run.ipynb)
      - Starting with log functions. Notebook: [3_1_login_functions](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/3_1_login_functions.ipynb)
      - Log ML models. Notebook: [3_2_logging_models](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/3_2_logging_models.ipynb)
      - Model Signature. Notebook: [3_3_model_signature](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/3_3_model_signature.ipynb)
      - Signature Enforcement. Notebook: [3_4_signature_enforcement](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/3_4_signature_enforcement.ipynb)
      - Custom functions. Notebook: [4_1_log_custom_functions](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/4_1_log_custom_functions.ipynb)
      - Custom functions context. Notebook: [4_2_custom_functions_context](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/4_2_custom_functions_context.ipynb)
      - Registering a model. Notebook: [5_1_registering_a_model](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/5_1_registering_a_model.ipynb)
      - Update Registered Model. Notebook: [5_2_update_registered_model](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/5_2_update_registered_model.ipynb)
      - Update model version. Notebook: [5_3_update_model_version](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/5_3_update_model_version.ipynb)
      - Retrieving Model Information. Notebook: [5_4_retrieve_model_info](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/5_4_retrieve_model_info.ipynb)
      - Loading a registered model. Notebook: [5_5_loading_registered_models](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/5_5_loading_registered_models.ipynb)
      - Deleting registered models. Notebook: [5_6_delete_registered_model_info](/mlflow_for_ml_dev/notebooks/experiment_tracking_fundamentals/5_6_delete_registered_model_info.ipynb)

    - Traditional ML Evaluation with MLflow
      - Model Evaluation with MLflow. Notebook: [1_1_model_evaluation_with_mlflow](/mlflow_for_ml_dev/notebooks/traditional_ml_evaluation/1_1_model_evaluation_with_mlflow.ipynb)
      - Defining custom metrics. Notebook: [1_2_custom_metrics](/mlflow_for_ml_dev/notebooks/traditional_ml_evaluation/1_2_custom_metrics.ipynb)
      - Custom artifacts. Notebook: [1_3_custom_artifacts](/mlflow_for_ml_dev/notebooks/traditional_ml_evaluation/1_3_custom_artifacts.ipynb)
      - More about models and evaluation. Notebook: [1_4_evaluation_with_functions](/mlflow_for_ml_dev/notebooks/traditional_ml_evaluation/1_4_evaluation_with_functions.ipynb)

  - Examples ([examples/README.md](/examples/README.md))
    - Titanic Multimodel Workflow (Random Forest & Decision Tree, GridSearchCV, Parent-Child Runs, Custom PR-AUC Evaluation). Notebook: [General_ML_Workflow.ipynb](/examples/titanic/notebook/General_ML_Workflow.ipynb)
    - Student Performance Pipeline. Code: [student_performance](/examples/student_performance/)
    - Custom model (multimodel). Code: [multi_model](/examples/multi_model/)
    - Local Inference Server with FastAPI. Code: [iris_inference_server](/examples/iris_inference_server/)

### Local Model Serving Use Cases

In this section, we explore how MLflow enables local model serving. You'll learn how to launch a local MLflow server to deploy and serve ML models, making them accessible for real-time predictions via REST API endpoints. This approach is useful for testing, prototyping, and integrating models into local applications before moving to production environments.

#### Use cases

- Iris classifier
- Digit Recognition
- Walmart Sales Regression
- Diabetes Prediction

---

## Contributing

If you want to contribute to this project and make it better, your help is very welcome. Contributing is also a great way to learn more and improve your skills. You can contribute in different ways:

- Reporting a bug
- Coming up with a feature request
- Writing code
- Writing tests
- Writing documentation
- Reviewing code
- Giving feedback on the project
- Spreading the word
- Sharing the project

---