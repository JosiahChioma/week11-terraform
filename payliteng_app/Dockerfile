# PayliteNG Secure Dockerfile
# Fixed by: Student
# Date: 2026-08-09

# BEST PRACTICE 1: Use specific, minimal, recent base image
FROM python:3.11-slim

# BEST PRACTICE 2: Create a non-root user
RUN groupadd -r appuser && useradd -r -g appuser -u 1001 appuser

# BEST PRACTICE 3: Install ONLY what is needed - no SSH, vim, net-tools
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# BEST PRACTICE 4: Copy requirements first (layer caching)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# BEST PRACTICE 5: Copy app files with correct ownership
COPY --chown=appuser:appuser . .

# BEST PRACTICE 6: No secrets in ENV - use runtime injection
# Secrets are injected by orchestrator at runtime

# BEST PRACTICE 7: Restrict permissions
RUN chmod 755 /app

# BEST PRACTICE 8: Expose only the necessary port
EXPOSE 5000

# BEST PRACTICE 9: Run as non-root user
USER appuser

CMD ["python", "app.py"]
