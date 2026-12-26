# syntax=docker/dockerfile:1
# Keep test tools in a separate image.
FROM python:3.12-slim

RUN pip install --no-cache-dir pytest==8.3.* requests==2.32.*

WORKDIR /tests
COPY tests/ ./

# Compose sets API_URL and waits for the API to pass its health check.
ENTRYPOINT ["pytest", "-v"]
