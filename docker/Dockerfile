FROM python:3.14-slim

WORKDIR /app

# System deps first (rarely change) — caching benefit
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Python deps next (change occasionally)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Source code last (changes often)
COPY src/ ./src/

CMD ["python", "src/ionlab/bethe.py"]