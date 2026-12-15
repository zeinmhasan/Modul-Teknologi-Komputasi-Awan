FROM python:3.11-slim

# Mencegah Python membuat file .pyc dan memastikan output log langsung tampil di terminal
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PYTHONPATH=/app

WORKDIR /app

# Install system dependencies yang dibutuhkan oleh library ML (OpenMP untuk XGBoost/SHAP, git untuk tracking MLflow)
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    git \
    libgomp1 \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies dari requirements.txt lebih dulu agar layer Docker ter-cache optimal
COPY requirements.txt ./
RUN python -m pip install --upgrade pip \
    && pip install -r requirements.txt

# Salin seluruh isi repository dan install package lokal dalam mode editable (setup.py)
COPY . .
RUN pip install -e .

# Expose port default:
# - 5000: MLflow UI / MLflow model server (iris, walmart, diabetes)
# - 5001: MLflow model server (digit_recognition)
# - 8000: FastAPI inference server (iris_inference_server)
# - 8888: Jupyter Lab / Notebook
EXPOSE 5000 5001 8000 8888

# Jalankan Jupyter Lab secara default agar notebook langsung bisa diakses melalui browser
CMD ["jupyter", "lab", "--ip=0.0.0.0", "--port=8888", "--no-browser", "--allow-root"]
