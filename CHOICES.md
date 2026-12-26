# Docker choices

- **Base image** `python:3.12-slim` keeps the image small and supports the Python libraries the API needs.
- **Build cache** The first stage installs dependencies before copying the code so Docker can reuse them after code changes, and the final stage leaves out uv.
- **Storage** The `hf-cache` volume keeps the downloaded model and `qdrant-storage` keeps the database so recreating containers skips the download and indexing.
- **Secrets** Docker Compose mounts the API key as a file for the API and tests, keeping it out of Git and the image.
- **Security scan** After Debian updates, [Trivy](reports/trivy.txt) found 69 HIGH and 0 CRITICAL issues with [no fixes available](reports/trivy-fixable.txt), so rebuild and rescan when patches arrive.
