---
next_url: 02-virtual-environment.md
---

# 01 - Introduction to Docker

## 1. What is Docker?

Docker is a **containerization platform** that allows us to package and run applications in isolated environments called containers.

It is similar to virtual machines (VMs), but containers are generally much lighter because they share the host operating system's kernel.

Think of Docker as a way to create a separate environment for running software without having to install all its dependencies directly on your computer.

For example:

- Your computer has Python 3.12.
- Your project requires Python 3.9.
- Instead of changing your computer's Python installation, you can run Python 3.9 inside a Docker container.

This is especially useful when building data pipelines.

### Docker terminology

| Term | Meaning |
|---|---|
| Docker Image | A read-only template used to create containers. |
| Docker Container | A running or stopped instance of an image. |
| Dockerfile | Instructions used to build a Docker image. |
| Docker Volume | Persistent storage managed by Docker. |
| Bind Mount | Shares a specific host directory with a container. |
| Docker Hub | A registry where Docker images can be stored and downloaded. |

**Important distinction:**

An image is not a snapshot of a running container. An image is a template from which containers are created. A container has its own writable layer on top of the image.

---

## 2. Why Docker?

Docker provides three important advantages:

### Reproducibility
The same environment can be recreated across different machines.

For example, if a data pipeline works with Python 3.9 and specific library versions on your laptop, we can package that environment into an image and run it on a cloud server.

### Isolation
Applications run independently from the host environment and other containers.

### Portability
A Docker image can run anywhere a compatible Docker runtime is available.

### Where is Docker used?

- Integration tests: CI/CD pipelines.
- Data engineering: Running data pipelines.
- Cloud: AWS Batch, Google Cloud Platform.
- Big data: Apache Spark.
- Container orchestration: Kubernetes.
- Serverless workloads: Services such as AWS Lambda.

---

## 3. Basic Docker Commands

### Check Docker version

```bash
docker --version
```

Displays the installed Docker version.

### Run a simple container

```bash
docker run hello-world
```

Docker downloads the `hello-world` image if necessary, creates a container, runs it, and displays a success message.

### Run Ubuntu

```bash
docker run ubuntu
```

Why does it look like nothing happens?

Because Docker runs the default command configured in the Ubuntu image. That command finishes immediately, so the container stops.

### Run Ubuntu interactively

```bash
docker run -it ubuntu
```

Now you enter an interactive Ubuntu terminal.

Example:

```bash
root@e79e555293fa:/#
```

Let's understand the command:

| Part | Meaning |
|---|---|
| `docker` | Docker CLI |
| `run` | Creates and starts a container |
| `-i` | Keeps standard input open |
| `-t` | Allocates a terminal |
| `ubuntu` | Image name |

**Why do we use `-it`?**

- `-i` allows us to provide input.
- `-t` gives us a terminal interface.
- Together, they allow us to interact with the container.

### Install Python inside Ubuntu

Inside the container:

```bash
apt update
apt install -y python3
python3 -V
```

Notice that we didn't use `sudo`.

### Why don't we need sudo?

Look at the terminal:

```bash
root@e79e555293fa:/#
```

The word `root` tells us that we are already logged in as the root user.

Check it:

```bash
whoami
```

Output:

```text
root
```

Root is the administrator user in Linux and already has administrative privileges.

Also, minimal Docker images often don't include `sudo`.

**Remember:**

- Root user → Usually doesn't need `sudo`.
- Normal user → May need `sudo` for administrative operations.
- Inside our current Ubuntu container → We are root.

---

## 4. Understanding Docker Container Persistence

An important Docker concept is that containers have a writable filesystem layer.

Changes made inside a container are not automatically saved into the original image.

For example:

```bash
docker run -it ubuntu
```

Inside the container:

```bash
apt update
apt install -y python3
python3 -V
exit
```

Now start a new container:

```bash
docker run -it ubuntu
```

Check:

```bash
python3 -V
```

Python might not be installed.

**Why?**

Because `docker run` creates a new container from the original Ubuntu image.

The changes made in the previous container are not part of the original image.

### Important: Are containers completely stateless?

Not exactly!

A stopped container retains its writable filesystem layer until the container is removed.

For example:

```bash
docker run -it ubuntu
```

Inside:

```bash
touch myfile.txt
exit
```

Now:

```bash
docker ps -a
```

You can see the stopped container.

If you restart that same container, `myfile.txt` will still exist.

However, if you remove the container, its writable layer is deleted.

**The correct mental model:**

- Image: Original reusable template.
- Container: Image + writable container layer.
- Stopped container: Its writable layer still exists.
- Removed container: Its writable layer is deleted.
- Bind mounts and volumes: Data can survive container removal.

---

## 5. Understanding Destructive Commands

You might encounter commands like:

```bash
rm -rf /
```

This attempts to recursively delete files from the root filesystem.

Modern GNU `rm` protects `/` by default.

The option:

```bash
--no-preserve-root
```

disables that protection.

For example:

```bash
rm -rf --no-preserve-root /
```

**Never run this command as an experiment.**

Even inside Docker, destructive operations can affect mounted host directories or other accessible data.

Docker provides isolation, but it is not an absolute security boundary.

The safer way to experiment with a disposable container is:

```bash
docker run -it --rm ubuntu
```

When you exit, Docker removes the container automatically.

---

## 6. Managing Containers

### List running containers

```bash
docker ps
```

### List all containers

```bash
docker ps -a
```

This includes running and stopped containers.

### Understand docker ps -aq

```bash
docker ps -aq
```

Breakdown:

- `docker ps` → List containers.
- `-a` → Include stopped containers.
- `-q` → Show only container IDs.

Example output:

```text
e79e555293fa
a12b34c56def
f98e76d54abc
```

### Remove a container

```bash
docker rm e79e555293fa
```

This removes a stopped container.

To remove a running container, use:

```bash
docker rm -f e79e555293fa
```

### Remove all containers

```bash
docker rm $(docker ps -aq)
```

This attempts to remove all stopped containers.

Running containers cannot be removed without force.

To remove all containers, including running ones:

```bash
docker rm -f $(docker ps -aq)
```

**Warning:** This is a destructive operation. It affects every container on your Docker host, not just your current Ubuntu container.

A safer way to remove stopped containers is:

```bash
docker container prune
```

### Difference between docker run and --rm

Without `--rm`:

```bash
docker run -it ubuntu
```

After exiting, the container remains in the stopped state.

With `--rm`:

```bash
docker run -it --rm ubuntu
```

After exiting, Docker automatically removes the container.

**Why is --rm useful?**

It prevents unnecessary stopped containers from accumulating during experiments.

Remember:

- `docker rm` → Removes containers.
- `docker rmi` → Removes images.
- `docker volume rm` → Removes volumes.

---

## 7. Working with Different Base Images

We don't always need Ubuntu.

Docker provides many base images, including:

- Ubuntu
- Python
- Alpine
- Debian
- Node.js

### Run a Python image

```bash
docker run -it --rm python:3.9.16
```

This starts the Python interpreter directly.

Example:

```python
>>> print("Hello Docker")
Hello Docker
```

### What is python:3.9.16-slim?

The `slim` variant is a smaller Python image containing fewer additional operating-system packages.

This helps reduce image size.

### Open Bash instead of Python

What if we want to explore the Linux environment instead of directly opening Python?

We can override the default entrypoint:

```bash
docker run -it \
    --rm \
    --entrypoint=bash \
    python:3.9.16-slim
```

Breakdown:

| Option | Meaning |
|---|---|
| `-it` | Interactive terminal |
| `--rm` | Remove container after exit |
| `--entrypoint=bash` | Start Bash instead of the default entrypoint |
| `python:3.9.16-slim` | Python 3.9.16 slim image |

Now we get a shell:

```bash
root@abc123:/#
```

Try:

```bash
python --version
pip --version
whoami
pwd
ls
```

Notice that Python is already installed!

**Remember:**

- `docker run python:3.9.16-slim` → Starts Python.
- `docker run --entrypoint=bash python:3.9.16-slim` → Starts Bash.

---

## 8. Volumes and Bind Mounts

(TO:DO -> Add image to visualize)

Now comes one of the most important concepts for data engineering.

We know that containers can be removed and recreated from their original images.

But what about our data?

Suppose we create a CSV file inside a container. If we remove that container, the file might be lost.

How can we preserve and share data?

We use storage mechanisms such as Docker volumes and bind mounts.

### What is a bind mount?

A bind mount allows us to share a directory from our host machine with a directory inside the container.

For example:

```bash
-v $(pwd)/test:/app/test
```

Syntax:

```bash
-v HOST_PATH:CONTAINER_PATH
```

Here:

| Part | Meaning |
|---|---|
| `-v` | Mount a directory or volume |
| `$(pwd)` | Prints the current working directory |
| `$(pwd)/test` | Directory on our host machine |
| `/app/test` | Directory inside the container |

Example:

Suppose our host directory is:

```text
/home/user/project/
```

And it contains:

```text
project/
└── test/
    ├── file1.txt
    ├── file2.txt
    └── file3.txt
```

We mount it into the container:

```text
HOST MACHINE                  DOCKER CONTAINER

project/test/   ---------->   /app/test/
  file1.txt                    file1.txt
  file2.txt                    file2.txt
  file3.txt                    file3.txt
```

The container can now access the host files.

### Create some test data on the host

Run these commands on your normal machine, not inside the container:

```bash
mkdir -p test
cd test

touch file1.txt file2.txt file3.txt

echo "Hello from host" > file1.txt

cd ..
```

Our directory looks like:

```text
project/
└── test/
    ├── file1.txt
    ├── file2.txt
    └── file3.txt
```

### What is cat?

`cat` stands for concatenate.

It is commonly used to display file contents.

```bash
cat file1.txt
```

Output:

```text
Hello from host
```

Other useful commands:

```bash
cat file1.txt file2.txt
```

Displays multiple files.

```bash
cat > newfile.txt
```

Creates or overwrites a file. Type content and press `Ctrl + D` to finish.

```bash
cat >> file1.txt
```

Appends content instead of overwriting.

```bash
cat -n file1.txt
```

Displays file contents with line numbers.

Remember:

- `>` → Overwrites.
- `>>` → Appends.
- `cat` → Reads or combines file contents.

### Create a Python script

Create a file named `test/list_files.py` on your host:

```python
from pathlib import Path

current_dir = Path.cwd()
current_file = Path(__file__).name

print(f"Files in {current_dir}:")

for filepath in current_dir.iterdir():
    if filepath.name == current_file:
        continue

    print(f"  - {filepath.name}")

    if filepath.is_file():
        content = filepath.read_text(encoding="utf-8")
        print(f"    Content: {content}")
```

This script:

1. Gets the current working directory.
2. Lists files in that directory.
3. Skips its own filename.
4. Reads and displays the contents of each file.

### Mount the host directory into Python container

Run this command from your host project directory:

```bash
docker run -it \
    --rm \
    -v $(pwd)/test:/app/test \
    --entrypoint=bash \
    python:3.9.16-slim
```

Inside the container:

```bash
cd /app/test
```

List files:

```bash
ls -la
```

Read a file:

```bash
cat file1.txt
```

Run the Python script:

```bash
python list_files.py
```

You should see something similar to:

```text
Files in /app/test:
  - file1.txt
    Content: Hello from host

  - file2.txt
    Content:

  - file3.txt
    Content:
```

Congratulations! Your container can now access files from your host machine.

### What happens when we modify files?

Suppose we create a new file inside the container:

```bash
echo "Created inside Docker" > demo.txt
```

Exit the container:

```bash
exit
```

Now check your host directory:

```bash
ls test/
```

You will see:

```text
demo.txt
file1.txt
file2.txt
file3.txt
list_files.py
```

The file created inside the container is also available on your host!

**Why?**

Because `/app/test` is connected to your host's `test` directory through a bind mount.

### Very important: --rm does not delete mounted files

Consider:

```bash
docker run -it --rm \
    -v $(pwd)/test:/app/test \
    --entrypoint=bash \
    python:3.9.16-slim
```

After exiting:

- Container → Automatically deleted.
- Container writable layer → Deleted.
- Host `test` directory → Still exists.
- Files in the bind mount → Still exist.

This is a fundamental concept for data engineering.

We can run our Python code inside Docker while keeping our actual project files on the host machine.

---

## 9. Bind Mount vs Named Volume

There are two commonly used Docker storage mechanisms.

### Bind mount

```bash
-v $(pwd)/test:/app/test
```

- Uses an existing host directory.
- Host and container share files.
- Useful for local development.
- Easy to edit files using your normal editor.

### Named volume

```bash
-v mydata:/app/data
```

- Docker manages the storage location.
- Data persists independently of the container.
- Useful for databases and persistent application data.

**Remember:** Removing a container does not automatically remove a named volume.

---

## 10. Important Commands - Quick Revision

| Command | Purpose |
|---|---|
| `docker --version` | Check Docker version |
| `docker run hello-world` | Test Docker |
| `docker run -it ubuntu` | Open Ubuntu interactively |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker ps -aq` | Get all container IDs |
| `docker rm CONTAINER_ID` | Remove a stopped container |
| `docker rm -f CONTAINER_ID` | Force-remove a container |
| `docker container prune` | Remove stopped containers |
| `docker run -it --rm ubuntu` | Run a temporary Ubuntu container |
| `--entrypoint=bash` | Start Bash instead of the default entrypoint |
| `-v HOST:CONTAINER` | Mount host storage into a container |
| `cat file.txt` | Display file contents |
| `ls -la` | List files, including hidden files |
| `pwd` | Display current directory |
| `whoami` | Display current user |

---

## 11. Mental Model - Remember This!

Think of Docker this way:

1. **Image** = A reusable template.
2. **Container** = An instance created from that template.
3. **Writable layer** = Changes made inside a container.
4. **--rm** = Automatically remove the container after it exits.
5. **Bind mount** = Share a host directory with a container.
6. **Named volume** = Persistent storage managed by Docker.
7. **--entrypoint** = Override the default startup program.
8. **-it** = Interact with the container through a terminal.

The most important idea:

**Containers are disposable, but your data doesn't have to be.**

---

## 12. Practice Questions

Try answering these without looking at the notes.

1. What is the difference between a Docker image and a Docker container?
2. Why do we use `-it` when running Ubuntu?
3. Why don't we need `sudo` when our terminal shows `root@...`?
4. What is the difference between `docker run -it ubuntu` and `docker run -it --rm ubuntu`?
5. What does `docker ps -aq` return?
6. What is the purpose of `--entrypoint=bash`?
7. What does `$(pwd)` do?
8. What is the difference between `>` and `>>`?
9. Why do files inside a bind-mounted directory survive container removal?
10. What is the difference between a bind mount and a named volume?

### Mini practical exercise

Run the following command from your project directory:

```bash
docker run -it \
    --rm \
    -v $(pwd)/test:/app/test \
    --entrypoint=bash \
    python:3.9.16-slim
```

Inside the container:

```bash
cd /app/test

echo "Learning Docker" > docker.txt

cat docker.txt

python list_files.py

exit
```

Now check your host's `test` directory.

Can you find `docker.txt`?

If yes, you've understood how bind mounts work!

---

<!-- nav:start -->
[Next: Virtual Environments and Data Pipelines →](02-virtual-environment.md)
<!-- nav:end -->
