# 🐳 Auto Docker Build & Push

## 📌 Overview

**Auto Docker Build & Push** is a simple DevOps and containerization project that demonstrates how a Docker image can be automatically built and pushed to Docker Hub whenever changes are pushed to the `main` branch of a GitHub repository. The project combines **Docker, Dockerfile, Docker Buildx, GitHub Actions, and Docker Hub** to create an automated container build and publishing workflow. Instead of manually building a Docker image locally and pushing it to a container registry after every change, the project uses a GitHub Actions workflow to automate the complete process. When code is pushed to the `main` branch, GitHub Actions automatically checks out the repository, configures Docker Buildx, authenticates with Docker Hub using securely stored GitHub Secrets, builds the Docker image using the project's Dockerfile, and pushes the resulting image to Docker Hub with the `latest` tag. This project demonstrates the basic foundation of a CI/CD pipeline for containerized applications and shows how source-code changes can be connected to an automated Docker image build and registry publishing process.

## 🎯 Objective

The primary objective of this project is to automate the Docker image build and deployment process using **GitHub Actions**. In a traditional workflow, a developer would need to manually execute Docker commands to build an image and then push that image to Docker Hub. This project removes those repetitive manual steps by creating a continuous integration workflow that automatically performs the build and push whenever new changes are committed to the `main` branch.

The project is designed to demonstrate how Docker can be integrated with GitHub Actions to create a simple and repeatable CI/CD workflow.

## 🔄 Complete Workflow

The workflow begins when a developer makes changes to the repository and pushes those changes to the **`main` branch**. The GitHub Actions workflow is configured to listen for pushes to this branch. Once the push event occurs, GitHub automatically starts the workflow on an **Ubuntu-based GitHub-hosted runner**.

The first step in the workflow is to **check out the repository** using the GitHub Actions checkout action. This makes the latest version of the project available to the workflow runner. The workflow then sets up **Docker Buildx**, which provides the Docker build environment used by the pipeline.

After Docker Buildx is configured, the workflow performs authentication with **Docker Hub**. The Docker Hub username and password are not hard-coded into the workflow. Instead, they are stored as GitHub repository secrets named `DOCKER_USERNAME` and `DOCKER_PASSWORD`. The workflow reads these secrets during execution and uses them to authenticate securely with Docker Hub.

Once authentication is complete, the workflow executes the Docker build-and-push step. Docker uses the repository's `Dockerfile` as the build instructions and creates a Docker image from the project. After the image has been successfully built, the workflow pushes the image to Docker Hub using the configured repository name and the `latest` tag.

The complete automated flow can therefore be represented as:

**Developer Push → GitHub Repository → GitHub Actions → Checkout Code → Docker Buildx → Docker Hub Login → Docker Image Build → Docker Image Push → Docker Hub**

This allows the Docker image stored in Docker Hub to be updated automatically whenever new changes are pushed to the `main` branch.

## 🏗️ Dockerfile Workflow

The Dockerfile defines how the Docker image is created.

The project starts from the lightweight:

```dockerfile
FROM python:3.9-slim
```

Python 3.9 Slim is used as the base image, providing a smaller Python environment compared with a full operating-system image.

The working directory inside the container is then configured as:

```dockerfile
WORKDIR /app
```

The repository files are copied into the container using:

```dockerfile
COPY . .
```

The Docker build then attempts to install Python dependencies from `requirements.txt`:

```dockerfile
RUN pip install --no-cache-dir -r requirements.txt || true
```

Finally, the container starts Python's built-in HTTP server on port `8080`:

```dockerfile
CMD ["python3", "-m", "http.server", "8080"]
```

Therefore, when the Docker container starts, it launches a Python HTTP server from the `/app` working directory and listens on port `8080`.

## ⚙️ GitHub Actions CI/CD Pipeline

The automation is implemented using a GitHub Actions workflow located at:

```text
.github/workflows/docker-build.yml
```

The workflow is triggered whenever code is pushed to the `main` branch:

```yaml
on:
  push:
    branches:
      - main
```

The workflow runs on:

```yaml
runs-on: ubuntu-latest
```

The pipeline then performs the following steps:

### 1. Checkout Repository

The workflow retrieves the latest repository contents using:

```yaml
actions/checkout@v3
```

This provides the workflow runner with the source code and Dockerfile required for the image build.

### 2. Set Up Docker Buildx

The pipeline configures Docker Buildx using:

```yaml
docker/setup-buildx-action@v2
```

Buildx provides the Docker build environment used by the workflow.

### 3. Authenticate with Docker Hub

The workflow logs into Docker Hub using:

```yaml
docker/login-action@v2
```

The credentials are retrieved from GitHub Secrets:

```text
DOCKER_USERNAME
DOCKER_PASSWORD
```

Using GitHub Secrets prevents Docker Hub credentials from being directly written into the workflow file.

### 4. Build and Push Docker Image

The final step uses:

```yaml
docker/build-push-action@v5
```

The build context is the repository:

```yaml
context: .
```

The image is pushed automatically:

```yaml
push: true
```

The generated image is tagged as:

```text
ananda812/auto-docker-build:latest
```

The workflow therefore performs both the Docker image build and the Docker Hub push automatically.

## 🧩 Project Architecture

```text
                        Developer
                            │
                            │ git push
                            ▼
                    ┌─────────────────┐
                    │ GitHub Repository│
                    └────────┬────────┘
                             │
                             │ Push to main
                             ▼
                    ┌─────────────────┐
                    │ GitHub Actions  │
                    └────────┬────────┘
                             │
             ┌───────────────┼────────────────┐
             │               │                │
             ▼               ▼                ▼
        Checkout Code    Docker Buildx   Docker Hub Login
             │               │                │
             └───────────────┼────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  Docker Build   │
                    │   Dockerfile    │
                    └────────┬────────┘
                             │
                             ▼
                    Docker Image Created
                             │
                             ▼
                    ┌─────────────────┐
                    │   Docker Hub    │
                    │ ananda812/...   │
                    └─────────────────┘
```

## 🛠️ Technologies Used

* **Docker** – Containerization
* **Dockerfile** – Defines the Docker image build instructions
* **Python 3.9 Slim** – Base Docker image
* **GitHub Actions** – CI/CD automation
* **Docker Buildx** – Docker image build environment
* **Docker Hub** – Container image registry
* **GitHub Secrets** – Secure Docker Hub authentication
* **Git** – Source-code version control

## 📂 Project Structure

```text
auto-docker-build/
│
├── .github/
│   └── workflows/
│       └── docker-build.yml
│
├── Dockerfile
│
└── README.md
```

## 🚀 Running the Project Locally

### Prerequisites

Make sure Docker is installed on your system.

You can verify the installation with:

```bash
docker --version
```

### Build the Docker Image

Clone the repository:

```bash
git clone https://github.com/Ananda-Theertha-H/auto-docker-build.git
```

Move into the project directory:

```bash
cd auto-docker-build
```

Build the Docker image:

```bash
docker build -t auto-docker-build .
```

### Run the Container

Start the container and map port `8080`:

```bash
docker run -p 8080:8080 auto-docker-build
```

The Python HTTP server will then run inside the container on port `8080`.

You can access it locally through:

```text
http://localhost:8080
```

## ☁️ Automated Docker Image Publishing

The main purpose of this project is the automated publishing workflow.

After the GitHub repository is configured with the required Docker Hub credentials as GitHub Secrets, pushing a change to the `main` branch automatically starts the workflow.

For example:

```bash
git add .
git commit -m "Update project"
git push origin main
```

The push triggers GitHub Actions, which performs:

```text
Push to main
      ↓
Checkout repository
      ↓
Set up Docker Buildx
      ↓
Login to Docker Hub
      ↓
Build Docker image
      ↓
Tag image as latest
      ↓
Push image to Docker Hub
```

No manual Docker Hub push is required after the workflow is configured.

## 🔐 Secrets and Security

Docker Hub authentication is handled using GitHub repository secrets rather than exposing credentials directly inside the workflow configuration.

The workflow expects:

```text
DOCKER_USERNAME
DOCKER_PASSWORD
```

These values are accessed during the GitHub Actions execution and are used for Docker Hub authentication.

Keeping credentials in GitHub Secrets helps prevent sensitive authentication information from being committed directly into the source code.

## 📦 Docker Image

The GitHub Actions workflow publishes the image using the following repository and tag:

```text
ananda812/auto-docker-build:latest
```

The `latest` tag represents the most recently built and published version of the image produced by the workflow.

## 💡 What This Project Demonstrates

This project demonstrates the fundamentals of a containerized CI/CD workflow. It shows how a Dockerfile can define a reproducible container environment and how GitHub Actions can automate the process of building and publishing that image. It also demonstrates the integration between a source-code repository, a CI/CD platform, Docker Buildx, and a container registry. The workflow removes the need to manually run Docker build and push commands every time the project is updated.

## 📚 Key Concepts Learned

Through this project, the following concepts are demonstrated:

* Docker containerization
* Writing and using a Dockerfile
* Docker image creation
* Docker image tagging
* Docker container execution
* GitHub Actions workflows
* CI/CD automation
* Docker Buildx
* Docker Hub authentication
* GitHub repository secrets
* Automated Docker image publishing
* Git-based deployment workflows

## 🔮 Future Improvements

The current project provides a basic automated Docker build-and-push pipeline. It can be extended by adding automated testing before the Docker image is built, introducing Docker image versioning instead of relying only on the `latest` tag, adding security and vulnerability scanning, using Docker image caching to improve build performance, and deploying the published image automatically to a cloud or container orchestration platform.

A future version could therefore extend the workflow into a more complete pipeline:

```text
Code Push
    ↓
Automated Tests
    ↓
Build Docker Image
    ↓
Security Scan
    ↓
Tag Image
    ↓
Push to Docker Hub
    ↓
Deploy Application
```

