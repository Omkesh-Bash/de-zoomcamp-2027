# Dockerizing the Pipeline

The objective of this lesson is to containerize our Python data pipeline using Docker.

Instead of manually installing Python and its dependencies on every machine, we package the application, Python environment and dependencies into a Docker image.

This allows our pipeline to run consistently across different environments.

---

## 1. Understanding Docker Components

Before creating the Dockerfile, understand these concepts:

| Component | Meaning |
|---|---|
| Dockerfile | Instructions used to build an image |
| Docker Image | Blueprint containing the application and its dependencies |
| Docker Container | Running instance of a Docker image |
| Build Context | Files and directories Docker can access during the build |

**Basic workflow:**

1. Create a Dockerfile.
2. Build a Docker image using the Dockerfile.
3. Run a container using that image.
4. The container executes our Python pipeline.

---

## 2. Simple Dockerfile with pip

Let's first create a Dockerfile using pip.

```dockerfile
# Base Docker image that we will build on
FROM python:3.13.11-slim

# Install prerequisites
RUN pip install pandas pyarrow

# Set up the working directory inside the container
WORKDIR /app

# Copy the script into the container
# First argument = source, second argument = destination
COPY pipeline.py pipeline.py

# Define what to execute when the container starts
ENTRYPOINT ["python", "pipeline.py"]
```

### Explanation of Dockerfile instructions

**1. FROM**

```dockerfile
FROM python:3.13.11-slim
```

- Specifies the base Docker image.
- Uses Python 3.13.11.
- `slim` is a smaller version of the Python image with fewer additional system packages.

**2. RUN**

```dockerfile
RUN pip install pandas pyarrow
```

- Executes commands during image building.
- Installs Pandas and PyArrow.
- Installed packages become part of the Docker image.

**3. WORKDIR**

```dockerfile
WORKDIR /app
```

- Sets `/app` as the working directory inside the container.
- Creates the directory if it doesn't exist.
- Subsequent relative file paths are resolved from this directory.

**4. COPY**

```dockerfile
COPY pipeline.py pipeline.py
```

Syntax:

```dockerfile
COPY source destination
```

- Copies the local `pipeline.py` into the container.
- Destination becomes `/app/pipeline.py`.

**5. ENTRYPOINT**

```dockerfile
ENTRYPOINT ["python", "pipeline.py"]
```

- Defines the default executable when the container starts.
- Executes `python pipeline.py`.
- Uses the exec form of ENTRYPOINT.

---

## 3. Build and Run

### Building the Docker image

```bash
docker build -t test:pandas .
```

Explanation:

| Part | Meaning |
|---|---|
| `docker build` | Builds a Docker image |
| `-t` | Assigns a name and tag |
| `test` | Image name |
| `pandas` | Image tag |
| `.` | Current directory (build context) |

**Image name and tag:**

The format is:

```text
image_name:tag
```

Examples:

```text
test:pandas
test:v1
test:latest
```

If a tag isn't specified:

```bash
docker build -t test .
```

Docker defaults the tag to `latest`.

Note: `latest` is just a default tag. It doesn't necessarily mean the newest version.

### Running the container

```bash
docker run -it test:pandas some_number
```

Here:

- `docker run` creates and starts a container.
- `-i` keeps standard input open.
- `-t` allocates a terminal (TTY).
- `test:pandas` specifies the image.
- `some_number` is an argument passed to the pipeline.

### How does Docker pass arguments?

Our Dockerfile contains:

```dockerfile
ENTRYPOINT ["python", "pipeline.py"]
```

When we execute:

```bash
docker run -it test:pandas 100
```

Docker combines ENTRYPOINT with the supplied argument.

The effective command becomes:

```bash
python pipeline.py 100
```

### Receiving arguments in Python

We can access command-line arguments using the `sys` module.

```python
import sys

print(sys.argv)
```

Output:

```python
['pipeline.py', '100']
```

| Expression | Meaning |
|---|---|
| `sys.argv[0]` | Script name |
| `sys.argv[1]` | First argument |
| `sys.argv[2]` | Second argument |

Example:

```python
number = int(sys.argv[1])
print(number)
```

The argument is initially received as a string, so we convert it to an integer when necessary.

Note: `-it` is useful for interactive terminal applications, but isn't mandatory for a script that simply processes data and prints output.

---

## 4. Understanding Build Context

Docker can only access files inside its build context.

The build context is determined by the final argument of the `docker build` command.

For example:

```bash
docker build -t test:pandas .
```

Here, `.` represents the current directory.

Docker cannot use COPY to access files outside this directory.

### Our actual directory structure

```text
01-docker-terraform/
│
├── 02-virtual-environment/
│   ├── pipeline/
│   │   └── pipeline.py
│   ├── src/
│   ├── .python-version
│   ├── pyproject.toml
│   └── uv.lock
│
└── 03-dockerizing-pipeline/
    └── Dockerfile
```

Our Dockerfile and pipeline are in different directories.

If we execute the build command from `03-dockerizing-pipeline`, Docker cannot access its sibling directory `02-virtual-environment`.

### Solution: Specify the Dockerfile and build context separately

Run the following command from `01-docker-terraform`:

```bash
docker build -f 03-dockerizing-pipeline/Dockerfile -t test:pandas .
```

Explanation:

- `-f` specifies the Dockerfile location.
- `-t` specifies the image name and tag.
- `.` specifies the build context.

Now Docker can access both directories.

Our COPY instruction can reference files relative to the root directory:

```dockerfile
COPY 02-virtual-environment/pipeline/pipeline.py pipeline.py
```

**Important:** The COPY source is relative to the build context, not the Dockerfile's location.

---

## 5. Where Are Generated Files Stored?

Remember:

```dockerfile
WORKDIR /app
```

Suppose our pipeline generates a Parquet file:

```python
df.to_parquet("output.parquet")
```

The output will be generated inside the container:

```text
/app/
├── pipeline.py
└── output.parquet
```

It will not automatically appear in our local project directory.

### Option A: Copy files from the container

First, identify the container:

```bash
docker ps -a
```

Then copy the generated file:

```bash
docker cp CONTAINER_ID:/app/output.parquet .
```

This copies the file into our current local directory.

### Option B: Volume Mounting

Volume mounting allows us to share a directory between our local machine and the container.

Example:

```bash
docker run -v "$(pwd)/output:/app/output" test:pandas
```

This connects:

- Local directory: `./output`
- Container directory: `/app/output`

Our Python script can generate files there:

```python
df.to_parquet("/app/output/output.parquet")
```

The output will automatically appear in our local `output` directory.

**Difference:**

| Without volume mounting | With volume mounting |
|---|---|
| Files remain inside the container | Files are accessible locally |
| Need `docker cp` to retrieve files | Files are shared automatically |
| Container filesystem stores output | Host directory stores output |

---

## 6. Dockerfile with uv

Now let's use `uv` instead of manually installing dependencies with pip.

uv is a Python package and project manager that handles dependencies, virtual environments and lockfiles.

Our original project already contains:

- `pyproject.toml`
- `uv.lock`
- `.python-version`

We can use these files to reproduce the same Python environment inside Docker.

### Dockerfile using uv

```dockerfile
# Start with slim Python 3.13 image
FROM python:3.13.10-slim

# Copy uv binary from the official uv image
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

# Set working directory
WORKDIR /app

# Add virtual environment to PATH
ENV PATH="/app/.venv/bin:$PATH"

# Copy dependency files first for better layer caching
COPY pyproject.toml uv.lock .python-version ./

# Install dependencies from lockfile
RUN uv sync --locked

# Copy application code
COPY pipeline.py pipeline.py

# Set entry point
ENTRYPOINT ["uv", "run", "python", "pipeline.py"]
```

### Explanation

**1. Base image**

```dockerfile
FROM python:3.13.10-slim
```

Starts with a lightweight Python 3.13.10 image.

**2. Copy uv executable**

```dockerfile
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/
```

Instead of installing uv using pip, we copy its executable from the official uv Docker image.

Explanation:

| Part | Meaning |
|---|---|
| `COPY` | Copies files |
| `--from` | Specifies the source image or build stage |
| `ghcr.io/astral-sh/uv:latest` | Official uv image |
| `/uv` | Source executable |
| `/bin/` | Destination in our image |

This is an example of a multi-stage build pattern: we reuse an executable from another image without using that entire image as our final base image.

**3. Working directory**

```dockerfile
WORKDIR /app
```

Sets `/app` as the working directory.

**4. Environment variable**

```dockerfile
ENV PATH="/app/.venv/bin:$PATH"
```

uv creates a virtual environment named `.venv` inside the project directory by default.

Since our working directory is `/app`, the environment is:

```text
/app/.venv/
```

Inside it, installed packages and executables are stored.

Normally, Linux searches directories listed in PATH when executing commands.

By adding `/app/.venv/bin` to PATH, we can access executables from our virtual environment without specifying their full paths.

**5. Copy dependency files**

```dockerfile
COPY pyproject.toml uv.lock .python-version ./
```

These files serve different purposes:

| File | Purpose |
|---|---|
| `pyproject.toml` | Project configuration and dependency declarations |
| `uv.lock` | Records exact resolved dependency versions |
| `.python-version` | Specifies the project's Python version |

We copy these files before application code to take advantage of Docker layer caching.

**6. Install dependencies**

```dockerfile
RUN uv sync --locked
```

- `uv sync` synchronizes the virtual environment with project dependencies.
- `--locked` ensures the lockfile is not modified and is consistent with `pyproject.toml`.

This provides reproducible dependency installation.

**7. Copy application code**

```dockerfile
COPY pipeline.py pipeline.py
```

Copies the Python script into `/app/pipeline.py`.

**8. Entry point**

```dockerfile
ENTRYPOINT ["uv", "run", "python", "pipeline.py"]
```

Runs the Python pipeline using uv's managed environment.

Arguments can still be passed:

```bash
docker run test:uv 100
```

The effective command becomes:

```bash
uv run python pipeline.py 100
```

---

## 7. Docker Layer Caching

This is one of the most important concepts when optimizing Docker builds.

Docker builds images in layers. If an instruction and its inputs haven't changed, Docker can reuse its cached result.

Consider:

```dockerfile
COPY pyproject.toml uv.lock .python-version ./

RUN uv sync --locked

COPY pipeline.py pipeline.py
```

Suppose we modify only `pipeline.py`.

What happens?

1. Docker checks the dependency files.
2. They haven't changed.
3. Docker reuses the cached dependency installation layer.
4. Docker copies the updated pipeline.py.
5. Dependencies don't need to be installed again during the build.

This is why dependency files should be copied before application code.

### Example

First build:

| Instruction | Result |
|---|---|
| Copy dependency files | Execute |
| Install dependencies | Execute |
| Copy pipeline.py | Execute |

Second build (only pipeline.py changed):

| Instruction | Result |
|---|---|
| Copy dependency files | Cached |
| Install dependencies | Cached |
| Copy pipeline.py | Execute |

This makes subsequent builds faster.

---

## 8. Adapting uv to Our Actual Project Structure

Our actual project is organized differently from the course's simplified example.

```text
01-docker-terraform/
│
├── 02-virtual-environment/
│   ├── pipeline/
│   │   └── pipeline.py
│   ├── src/
│   ├── .python-version
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
│
└── 03-dockerizing-pipeline/
    └── Dockerfile
```

Therefore, we need to adjust the COPY instructions.

### Our adapted Dockerfile

```dockerfile
FROM python:3.13.10-slim

# Copy uv executable
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

# Set working directory
WORKDIR /app

# Add virtual environment to PATH
ENV PATH="/app/.venv/bin:$PATH"

# Copy dependency files
COPY 02-virtual-environment/.python-version 02-virtual-environment/pyproject.toml 02-virtual-environment/uv.lock ./
COPY 02-virtual-environment/README.md ./

# Install dependencies without installing the project yet
RUN uv sync --locked --no-install-project

# Copy application source code
COPY 02-virtual-environment/src ./src
COPY 03-dockerizing-pipeline/pipeline.py pipeline.py

# Install the project itself
RUN uv sync --locked

# Execute pipeline when container starts
ENTRYPOINT ["uv", "run", "--no-sync", "python", "pipeline.py"]
```

**Why two uv sync instructions?**

First:

```dockerfile
RUN uv sync --locked --no-install-project
```

Installs the project's dependencies without installing the local project itself.

Second:

```dockerfile
RUN uv sync --locked
```

Runs after copying the source code and installs the project itself, if configured as an installable package.

This separates dependency installation from application installation and allows better Docker layer caching.

**Why `--no-sync` in ENTRYPOINT?**

```dockerfile
ENTRYPOINT ["uv", "run", "--no-sync", "python", "pipeline.py"]
```

By default, `uv run` checks whether the environment needs synchronization.

We previously observed this output every time we started a container:

```text
Building 02-virtual-environment @ file:///app
Built 02-virtual-environment @ file:///app
Installed 1 package in 3ms
```

This happened because our earlier Dockerfile used:

```dockerfile
RUN uv sync --locked --no-install-project
```

It installed dependencies but deliberately skipped installing the project.

When `uv run` executed, it detected that the project was not installed and synchronized it.

By installing the project during image construction and using `--no-sync` at runtime, we avoid unnecessary synchronization.

Note: `--no-sync` assumes the image already contains all required dependencies and the installed project. If you change the dependencies or application package, rebuild the image.

---

## 9. Building and Running Our Actual Docker Image

Run these commands from:

```text
01-docker-terraform/
```

### Build the image

```bash
docker build -f 03-dockerizing-pipeline/Dockerfile -t test:uv .
```

Explanation:

- `-f`: Specifies the Dockerfile location.
- `-t test:uv`: Names the image `test` with the tag `uv`.
- `.`: Sets the project root as the build context.

### Run the container

```bash
docker run test:uv 100
```

We can pass different arguments:

```bash
docker run test:uv 100

docker run test:uv 101

docker run test:uv 103
```

The pipeline receives the supplied argument through `sys.argv`.

### Important observation from our implementation

Our container produced:

```text
arguments :  ['pipeline.py', '100']
Running pipeline for day 100

   A  B
0  1  3
1  2  4
```

For argument `101`:

```text
arguments :  ['pipeline.py', '101']
Running pipeline for day 101

   A  B
0  1  3
1  2  4
```

This confirms that:

1. The Docker image was built successfully.
2. The container executed the Python pipeline.
3. Command-line arguments were passed correctly.
4. The Python environment and dependencies were available inside the container.

---

## 10. Important Docker Instructions – Quick Revision

| Instruction | Purpose | When it applies |
|---|---|---|
| `FROM` | Specifies the base image | Build |
| `RUN` | Executes commands | Build |
| `WORKDIR` | Sets working directory | Build |
| `COPY` | Copies files into the image | Build |
| `ENV` | Sets environment variables | Image configuration |
| `ENTRYPOINT` | Defines the main executable | Runtime |
| `CMD` | Provides default command or arguments | Runtime |

### ENTRYPOINT vs CMD

`ENTRYPOINT` defines the main executable.

`CMD` provides default arguments when used alongside ENTRYPOINT.

Example:

```dockerfile
ENTRYPOINT ["python", "pipeline.py"]
CMD ["100"]
```

Running:

```bash
docker run test:pandas
```

Executes:

```bash
python pipeline.py 100
```

But:

```bash
docker run test:pandas 200
```

Executes:

```bash
python pipeline.py 200
```

The supplied argument overrides the default CMD argument.

---

## 11. Important Concepts to Remember

**Docker Image vs Container**

| Docker Image | Docker Container |
|---|---|
| Blueprint/template | Instance created from an image |
| Contains application and dependencies | Executes the application |
| Built using a Dockerfile | Created using `docker run` |
| Can create multiple containers | Each container has its own filesystem |

**RUN vs ENTRYPOINT**

- `RUN`: Executes during image construction.
- `ENTRYPOINT`: Executes when the container starts.

**pip vs uv**

- pip installs Python packages.
- uv manages dependencies, virtual environments, lockfiles and project execution.
- `uv.lock` helps reproduce the same resolved dependency versions.

**Docker vs uv**

- uv manages the Python environment.
- Docker packages the application and its environment into a portable container.

**Build Context**

- The final argument of `docker build` determines the build context.
- Docker COPY sources must be inside that context.
- COPY paths are relative to the build context, not the Dockerfile location.

**Volume Mounting**

- Allows files to be shared between the host machine and the container.
- Useful when data pipelines generate CSV, Parquet and other output files.

**Layer Caching**

- Docker reuses unchanged build layers.
- Copying dependency files before application code avoids unnecessary dependency installation during subsequent builds.

---

## Final Takeaway

Docker allows us to package our Python pipeline, dependencies and execution environment together.

Instead of configuring Python and installing dependencies manually on another machine, we can simply distribute the Docker image and run the container.

Combined with uv, we get reproducible Python dependencies, managed virtual environments and efficient Docker builds.

This is an important foundation for deploying data engineering pipelines.