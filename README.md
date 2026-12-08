# Production-Style CI/CD Deployment Platform

A hands-on DevOps project that automates application testing, Docker image building, security scanning, and deployment to a Linux server using **GitHub Actions and Docker**.

## Architecture

```text
Developer
    |
    | Git Push
    v
GitHub Repository
    |
    v
GitHub Actions (CI/CD)
    |
    ├── Run Tests (Pytest)
    ├── Code Linting
    ├── Build Docker Image
    ├── Security Scan (Trivy)
    └── Push Image to GHCR
             |
             v
       Linux VM (CD)
             |
             ├── Pull Latest Image
             ├── Deploy with Docker Compose
             └── Health Check
```

## Tech Stack

- **Application:** Python, FastAPI
- **Testing:** Pytest
- **Containerization:** Docker, Docker Compose
- **CI/CD:** GitHub Actions
- **Container Registry:** GitHub Container Registry (GHCR)
- **Security Scanning:** Trivy
- **Server:** Linux (Ubuntu)
- **Deployment:** Bash, SSH

## Key Features

- Automated testing and code quality checks.
- Docker image building and publishing.
- Container vulnerability scanning.
- Automated deployment to a remote Linux server.
- Health checks to verify deployment success.
- Structured application logging and log rotation.
- Troubleshooting and deployment failure analysis.

## Project Structure

```text
cicd-deployment-platform/
├── app/
├── tests/
├── .github/
│   └── workflows/
│       └── ci-cd.yml
├── scripts/
│   └── deploy.sh
├── docs/
│   ├── architecture.png
│   └── troubleshooting.md
├── Dockerfile
├── compose.yaml
├── requirements.txt
├── .dockerignore
└── README.md
```

## Run Locally

**1. Clone the repository**

```bash
git clone <repository-url>
cd cicd-deployment-platform
```

**2. Install dependencies**

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**3. Run tests**

```bash
pytest
```

**4. Start with Docker Compose**

```bash
docker compose up -d --build
```

**5. Verify the application**

```bash
curl http://localhost:8000/health
```

## CI/CD Workflow

1. Developer pushes code to GitHub.
2. GitHub Actions runs tests and linting.
3. Docker builds the application image.
4. Trivy scans the image for vulnerabilities.
5. The image is published to GHCR.
6. The deployment job connects to the Linux VM through SSH.
7. The server pulls and runs the new image.
8. Health checks verify the deployment.

## Learning Outcomes

- Practical Linux server administration.
- CI/CD pipeline design and automation.
- Docker image optimization and container management.
- GitHub Actions workflow automation.
- SSH-based remote deployment.
- Application monitoring, logging, and troubleshooting.
- Understanding production deployment practices.

---

**Project Goal:** Build a production-style deployment pipeline that demonstrates practical DevOps skills, from code integration to automated application deployment.
