FROM python:3.11-slim

WORKDIR /app

# Install system deps for PDF processing
RUN apt-get update && apt-get install -y --no-install-recommends \
    libglib2.0-0 \
    libsm6 \
    libxext6 \
    libxrender-dev \
    libgl1-mesa-glx \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY src/ src/
COPY main.py .

# Create output directory
RUN mkdir -p /app/output

ENTRYPOINT ["python", "main.py"]