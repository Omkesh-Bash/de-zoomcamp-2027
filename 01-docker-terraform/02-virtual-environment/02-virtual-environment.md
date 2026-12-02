---
prev_url: 01-introduction.md
next_url: 03-dockerizing-pipeline.md
---

# Virtual Environments and Data Pipelines

## 1. What is a Data Pipeline?

A **data pipeline** is a process or service that receives data as input, performs operations on it, and produces or stores processed data as output.

For example:
- Reading data from a CSV file.
- Transforming and cleaning the data using Python and Pandas.
- Storing the processed data in a PostgreSQL database or a Parquet file.

A typical data pipeline:

```mermaid
graph LR
    A[CSV File] --> B[Data Pipeline]
    B --> C[Parquet File]
    B --> D[PostgreSQL Database]
    B --> E[Data Warehouse]
    style B fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
```

In this workshop, we'll build pipelines that:

- Download CSV data from the web.
- Transform and clean data using Pandas.
- Load processed data into PostgreSQL for querying.
- Process data in chunks to handle large files.

---

## 2. Creating a Simple Pipeline

Let's create a simple Python pipeline.

First, create a directory named `pipeline` and inside it, create a file named `pipeline.py`.

### Understanding Command-Line Arguments

```python
import sys

print("arguments", sys.argv)

day = int(sys.argv[1])
print(f"Running pipeline for day {day}")
```

**What is the `sys` module?**

Python's built-in `sys` module provides access to functionality related to the Python interpreter and its execution environment.

One of its useful features is `sys.argv`, which allows us to access command-line arguments passed to a Python script.

**What is `sys.argv`?**

`sys.argv` is a list containing the arguments supplied when executing a Python script.

- `sys.argv[0]` → Name or path of the Python script.
- `sys.argv[1]` → First argument passed to the script.
- `sys.argv[2]` → Second argument passed to the script.
- And so on.

For example, execute:

```bash
python pipeline.py 10
```

The value of `sys.argv` will be:

```python
['pipeline.py', '10']
```

Notice that `10` is initially received as a string.

Therefore, we use:

```python
day = int(sys.argv[1])
```

This converts the string argument into an integer.

**Why use command-line arguments?**

They allow us to pass dynamic values to our scripts without modifying the source code.

For example:

```bash
python pipeline.py 5
python pipeline.py 10
python pipeline.py 15
```

The same Python script can process different days depending on the argument supplied.

This is particularly useful in Data Engineering for:

- Running pipelines for different dates.
- Scheduling automated ETL jobs.
- Passing parameters to scripts.
- Processing different batches of data.

### Handling Missing Arguments

If we execute:

```bash
python pipeline.py
```

The script will produce an `IndexError` because `sys.argv[1]` does not exist.

We can handle this using:

```python
import sys

if len(sys.argv) < 2:
    print("Please provide a day")
    sys.exit(1)

day = int(sys.argv[1])

print(f"Running pipeline for day {day}")
```

Here:

- `len(sys.argv)` checks the number of arguments.
- `sys.exit(1)` terminates the program with a non-zero exit status, indicating an error.

---

## 3. Working with Pandas and Parquet

Now let's introduce Pandas and generate a Parquet file.

```python
import sys
import pandas as pd

df = pd.DataFrame({
    "A": [1, 2],
    "B": [3, 4]
})

print(df.head())

df.to_parquet(f"output_day_{sys.argv[1]}.parquet")
```

### Understanding the Code

**1. Import Pandas**

```python
import pandas as pd
```

Pandas is a Python library used for data manipulation and analysis.

**2. Create a DataFrame**

```python
df = pd.DataFrame({
    "A": [1, 2],
    "B": [3, 4]
})
```

Creates a DataFrame containing two columns.

| Index | A | B |
|---|---:|---:|
| 0 | 1 | 3 |
| 1 | 2 | 4 |

**3. Display the DataFrame**

```python
print(df.head())
```

`head()` displays the first five rows by default. If the DataFrame contains fewer than five rows, it displays all available rows.

**4. Save the DataFrame as Parquet**

```python
df.to_parquet(f"output_day_{sys.argv[1]}.parquet")
```

- `to_parquet()` saves the DataFrame in Parquet format.
- `sys.argv[1]` retrieves the day supplied through the terminal.
- `f""` is an f-string that allows dynamic values to be inserted into a string.

For example:

```bash
python pipeline.py 5
```

Generates:

```text
output_day_5.parquet
```

Running:

```bash
python pipeline.py 10
```

Generates:

```text
output_day_10.parquet
```

The filename changes dynamically without modifying the Python script.

The output file is saved in the current working directory unless a different path is specified.

### What is Parquet?

**Apache Parquet** is a columnar storage file format commonly used in Data Engineering and Big Data systems.

Unlike CSV, which stores data in a row-oriented text representation, Parquet organizes data by columns.

Advantages of Parquet:

- **Columnar storage:** Efficient when analytical queries need only selected columns.
- **Compression:** Supports efficient data compression, reducing storage requirements.
- **Data types:** Preserves data types rather than representing everything as plain text.
- **Performance:** Can improve analytical query performance by allowing systems to read only the required columns.

Reading a Parquet file using Pandas:

```python
df = pd.read_parquet("output_day_5.parquet")
```

Writing a Parquet file:

```python
df.to_parquet("output_day_5.parquet")
```

### Why Do We Need PyArrow?

Pandas supports reading and writing Parquet files through external engines.

One commonly used engine is **PyArrow**.

PyArrow is the Python implementation of Apache Arrow, an ecosystem for efficient columnar data processing and data interchange.

It provides:

- Parquet reading and writing capabilities.
- Efficient columnar data processing.
- Data type handling and conversion.
- Integration with other data processing tools.

The relationship:

```text
Pandas DataFrame
       |
       v
     PyArrow
       |
       v
  Parquet File
```

When we execute:

```python
df.to_parquet("output.parquet")
```

Pandas uses an available Parquet engine, such as PyArrow, to write the DataFrame into Parquet format.

Similarly, `pd.read_parquet()` uses an engine to read the file back into a DataFrame.

We can install the required libraries using:

```bash
pip install pandas pyarrow
```

- `pandas` → Data manipulation and analysis.
- `pyarrow` → Parquet engine and Arrow functionality.

PyArrow is not the only available Parquet engine; `fastparquet` is another option.

---

## 4. Why Virtual Environments?

We need Pandas and PyArrow to execute our pipeline.

We could install them globally using:

```bash
pip install pandas pyarrow
```

However, this can cause dependency conflicts.

For example:

- Project A requires Pandas version 2.0.
- Project B requires Pandas version 3.0.

Installing different versions globally can create conflicts between projects.

### What is a Virtual Environment?

A **virtual environment** is an isolated Python environment that maintains project-specific dependencies separately from the system Python installation and other projects.

Each project can have its own:

- Python interpreter.
- Installed packages.
- Dependency versions.

For example:

```text
Project A/
    .venv/
        pandas 2.0

Project B/
    .venv/
        pandas 3.0
```

Both projects can use different Pandas versions without interfering with each other.

This makes projects easier to maintain, reproduce, and deploy.

---

## 5. Using uv - Modern Python Package Manager

Instead of manually managing virtual environments and dependencies, we'll use **uv**.

`uv` is a modern Python package and project manager written in Rust.

It provides functionality for:

- Installing Python packages.
- Creating and managing virtual environments.
- Managing project dependencies.
- Resolving dependency versions.
- Managing Python versions.
- Running Python scripts inside project environments.

It is generally much faster than traditional pip workflows.

### Installing uv

```bash
pip install uv
```

### Initializing a Python Project

First, navigate to the directory where you want to create your project.

```bash
uv init --python=3.13
```

This initializes a Python project using Python 3.13.

It creates project configuration files, including:

**1. `pyproject.toml`**

Stores project metadata, configuration, and dependencies.

**2. `.python-version`**

Specifies the Python version associated with the project.

**3. `main.py`**

A starter Python file in a basic project.

**4. `README.md`**

Contains project documentation.

Depending on the initialization options, the project structure can vary.

### Understanding the Virtual Environment

When working with uv, the project environment is generally created in a directory named `.venv`.

Example:

```text
project/
│
├── .venv/
├── .python-version
├── pyproject.toml
├── uv.lock
└── main.py
```

The `.venv` directory contains the project's isolated Python interpreter and installed dependencies.

We generally do not need to activate it manually because `uv run` can execute commands inside the environment.

---

## 6. Comparing Python Versions

Let's understand the difference between the Python interpreter used by uv and the system Python interpreter.

### Checking the Python executable inside uv

```bash
uv run which python
```

This displays the path of the Python executable used when running commands through uv.

Example:

```text
/home/user/project/.venv/bin/python
```

Notice `.venv` in the path.

It indicates that the Python executable belongs to the project's virtual environment.

### Checking its version

```bash
uv run python -V
```

Example:

```text
Python 3.13.x
```

`-V` displays the Python version.

### Checking the system Python

```bash
which python
```

Displays the Python executable found through the current terminal's PATH.

Example:

```text
/usr/bin/python
```

This is commonly the system-managed Python installation.

To check its version:

```bash
python -V
```

Example:

```text
Python 3.12.x
```

The exact versions depend on the installed Python versions.

### Understanding the Difference

| Command | Purpose |
|---|---|
| `uv run which python` | Shows the Python executable used by uv |
| `uv run python -V` | Shows the Python version used by uv |
| `which python` | Shows the Python executable found in the current shell PATH |
| `python -V` | Shows the version of that Python executable |

**Important:** `which python` shows the executable resolved through the current shell's PATH. If a virtual environment has been manually activated, it may also point to `.venv/bin/python`.

The main idea is that `uv run` executes commands in the project's managed environment, while ordinary `python` uses the interpreter resolved by the current shell.

---

## 7. Adding Dependencies with uv

Now let's install Pandas and PyArrow using uv.

```bash
uv add pandas pyarrow
```

This command:

1. Adds Pandas and PyArrow to the project's dependencies in `pyproject.toml`.
2. Resolves compatible package versions.
3. Installs the packages into the project's virtual environment.
4. Creates or updates `uv.lock`.

### Understanding the Important Files

**`pyproject.toml`**

Contains project configuration and declared dependencies.

Example:

```toml
[project]
name = "02-virtual-environment"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = [
    "pandas>=2.0",
    "pyarrow>=20.0",
]
```

The actual version constraints will depend on what uv resolves.

**`uv.lock`**

Contains the resolved dependency versions and information needed to reproduce the project's dependency environment.

This is particularly useful when collaborating with other developers.

Another developer can execute:

```bash
uv sync
```

This synchronizes the project's environment using the declared dependencies and lockfile.

**Important distinction:**

- `pyproject.toml` declares what the project depends on.
- `uv.lock` records the exact resolved dependency versions and related package information.

Both files should generally be committed to Git.

---

## 8. Running the Pipeline with uv

Now that we have initialized the project and installed its dependencies, we can execute our pipeline.

If the structure is:

```text
02-virtual-environment/
│
├── .venv/
├── pipeline/
│   └── pipeline.py
├── pyproject.toml
└── uv.lock
```

Run the following command from the `02-virtual-environment` directory:

```bash
uv run python pipeline/pipeline.py 10
```

Here:

- `uv run` executes the command in the project's virtual environment.
- `python` specifies the interpreter.
- `pipeline/pipeline.py` specifies the script path.
- `10` is the command-line argument.

The pipeline will:

1. Retrieve the argument using `sys.argv[1]`.
2. Convert it into the required value.
3. Create a Pandas DataFrame.
4. Save the DataFrame as `output_day_10.parquet`.

Example output:

```text
Running pipeline for day 10

   A  B
0  1  3
1  2  4
```

Generated file:

```text
output_day_10.parquet
```

---

## 9. Git Configuration

Our pipeline generates Parquet files.

These files are binary data files, and generated outputs generally do not need to be committed to Git.

We can configure Git to ignore them using `.gitignore`.

### What is .gitignore?

`.gitignore` is a configuration file that specifies which untracked files and directories Git should ignore.

It helps prevent unnecessary files from being included in the repository.

For our project, we should generally ignore:

- Virtual environments.
- Python cache files.
- Environment variables and secrets.
- Generated pipeline outputs.
- IDE-specific files.

### Recommended .gitignore

For the current repository structure, a suitable `.gitignore` at the repository root is:

```gitignore
# Python cache
__pycache__/
*.py[cod]

# Virtual environments
**/.venv/

# Environment variables and secrets
.env
.env.*
!.env.example

# Generated pipeline outputs
**/output_day_*.parquet

# IDE settings
.vscode/
.idea/

# OS generated files
.DS_Store
Thumbs.db
```

### Understanding the Rules

**1. Python cache**

```gitignore
__pycache__/
*.py[cod]
```

Ignores Python-generated cache directories and compiled Python files.

**2. Virtual environments**

```gitignore
**/.venv/
```

Ignores `.venv` directories anywhere in the repository.

We should not commit virtual environments because they contain installed packages and environment-specific files.

**3. Environment variables**

```gitignore
.env
.env.*
!.env.example
```

Ignores environment files that may contain sensitive information such as API keys and credentials.

The `!` negates an ignore rule, allowing `.env.example` to remain tracked.

**4. Generated pipeline outputs**

```gitignore
**/output_day_*.parquet
```

Ignores generated Parquet files following the `output_day_` naming pattern.

For example:

```text
output_day_5.parquet
output_day_10.parquet
output_day_15.parquet
```

Alternatively, if we want to ignore every Parquet file in the repository, we can use:

```gitignore
*.parquet
```

The difference:

- `*.parquet` → Ignores all Parquet files.
- `**/output_day_*.parquet` → Ignores only files matching the generated output naming pattern.

The specific rule is useful when we want to retain small sample Parquet datasets in Git.

### What Should We Commit?

Not everything generated or used by uv should be ignored.

| File / Directory | Git action | Reason |
|---|---|---|
| `.venv/` | Ignore | Local virtual environment |
| `pyproject.toml` | Commit | Project configuration and dependencies |
| `uv.lock` | Commit | Reproducible dependency versions |
| `.python-version` | Commit | Python version configuration |
| `.gitignore` | Commit | Shared Git ignore rules |
| `pipeline.py` | Commit | Actual pipeline source code |
| `output_day_*.parquet` | Ignore | Generated pipeline outputs |
| `README.md` | Commit | Project documentation |

**Important:** We should never ignore `.gitignore` itself in a normal project.

It is a project configuration file that other developers need when they clone the repository.

### Verifying Git Ignore Rules

We can verify whether Git is ignoring a file using:

```bash
git check-ignore -v path/to/file
```

For example:

```bash
git check-ignore -v 01-docker-terraform/02-virtual-environment/.venv/

git check-ignore -v 01-docker-terraform/02-virtual-environment/output_day_5.parquet
```

The `-v` option displays the `.gitignore` file and the specific rule responsible for ignoring the file.

---

## 10. Complete Workflow Summary

The overall workflow for this practical is:

```mermaid
flowchart TD
    A[Create Project Directory] --> B[uv init --python=3.13]
    B --> C[Create Virtual Environment]
    C --> D[uv add pandas pyarrow]
    D --> E[Create pipeline.py]
    E --> F[Pass Arguments using sys.argv]
    F --> G[Create Pandas DataFrame]
    G --> H[Save as Parquet using PyArrow]
    H --> I[Ignore Generated Files using .gitignore]
    I --> J[Commit Project to Git]
```

### Important Commands to Remember

| Command | Purpose |
|---|---|
| `uv init --python=3.13` | Initialize a Python project |
| `uv run which python` | Locate the Python executable used by uv |
| `uv run python -V` | Check the uv environment's Python version |
| `which python` | Locate Python through the current shell PATH |
| `python -V` | Check the current shell's Python version |
| `uv add pandas pyarrow` | Add and install dependencies |
| `uv sync` | Synchronize the project environment |
| `uv run python pipeline/pipeline.py 10` | Execute the pipeline with an argument |
| `git check-ignore -v FILE` | Verify Git ignore rules |

### Key Takeaways

1. **Data Pipeline:** Receives data, transforms it, and produces or stores output.
2. **`sys.argv`:** Allows dynamic arguments to be passed from the terminal to a Python script.
3. **Pandas:** Used for data manipulation and analysis.
4. **Parquet:** A columnar storage format suitable for analytical workloads.
5. **PyArrow:** Provides Parquet engine functionality and columnar data processing.
6. **Virtual Environment:** Isolates dependencies between projects.
7. **uv:** Manages Python projects, environments, dependencies, and execution.
8. **`pyproject.toml`:** Defines project configuration and dependencies.
9. **`uv.lock`:** Records resolved dependencies for reproducibility.
10. **`.gitignore`:** Prevents unnecessary generated and environment-specific files from being tracked by Git.

---

<!-- nav:start -->
[← Previous: Introduction to Docker](01-introduction.md) · [Next: Dockerizing the Pipeline →](03-dockerizing-pipeline.md)
<!-- nav:end -->
