## Using pip
# FROM python:3.13.11-slim

# RUN pip install pandas pyarrow

# WORKDIR /app

# COPY pipeline.py pipeline.py

# ENTRYPOINT ["python", "pipeline.py"]



## using uv

FROM python:3.13.10-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

WORKDIR /app

COPY 02-virtual-environment/.python-version 02-virtual-environment/pyproject.toml 02-virtual-environment/uv.lock ./
COPY 02-virtual-environment/README.md ./

RUN uv sync --locked --no-install-project

COPY 02-virtual-environment/src ./src
COPY 03-dockerizing-pipeline/pipeline.py pipeline.py

ENTRYPOINT ["uv", "run", "python", "pipeline.py"]