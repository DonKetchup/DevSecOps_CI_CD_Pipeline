# DevSecOps CI/CD Pipeline

[![DevSecOps CI/CD Pipeline](https://github.com/DonKetchup/DevSecOps_CI_CD_Pipeline/actions/workflows/devsecops.yml/badge.svg)](https://github.com/DonKetchup/DevSecOps_CI_CD_Pipeline/actions/workflows/devsecops.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=DonKetchup_DevSecOps_CI_CD_Pipeline&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=DonKetchup_DevSecOps_CI_CD_Pipeline)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=DonKetchup_DevSecOps_CI_CD_Pipeline&metric=coverage)](https://sonarcloud.io/summary/new_code?id=DonKetchup_DevSecOps_CI_CD_Pipeline)

End-to-end automated **DevSecOps CI/CD pipeline** implementing *Shift-Left Security* practices—secret detection, static code analysis, test coverage enforcement, container image hardening, vulnerability scanning, and automated rolling deployment to a multi-node Kubernetes (`k3d`) cluster.

---

## Architecture & Pipeline Flow

```mermaid
flowchart LR
    Dev[Developer Push / PR] --> GH[GitHub Repo]
    GH --> Gitleaks[1. Gitleaks<br/>Secrets Scan]
    GH --> Pytest[2. Pytest + Coverage<br/>Unit Tests]
    Gitleaks --> Sonar[3. SonarCloud<br/>SAST & Quality Gate]
    Pytest --> Sonar
    Sonar --> Build[4. Docker Build<br/>Hardened Image]
    Build --> Trivy[5. Trivy Scan<br/>CRITICAL & HIGH CVEs]
    Trivy --> GHCR[6. Push to GHCR<br/>ghcr.io]
    GHCR --> Runner[7. Self-Hosted Runner<br/>kubectl apply]
    Runner --> K8s[k3d Cluster<br/>Ingress -> Service -> 3 Pods]
```

### Pipeline Stages (`.github/workflows/devsecops.yml`)
1. **Secrets Scan (`secret-scan`):** Scans the full Git history (`fetch-depth: 0`) using **Gitleaks** to prevent leaked credentials or API keys.
2. **Unit Tests & Coverage (`test`):** Runs **Pytest** with `pytest-cov` and uploads `coverage.xml` as a workflow artifact.
3. **Code Quality & SAST (`sonarqube`):** Sends code and coverage metrics to **SonarCloud** and blocks the pipeline (`sonar.qualitygate.wait=true`) if the Quality Gate fails.
4. **Build, Vulnerability Scan & Push (`build-and-scan`):**
   * Builds the Docker image locally (`push: false`, `load: true`).
   * Audits OS packages and Python dependencies with **Trivy** (`severity: CRITICAL,HIGH`, `exit-code: 1`, `ignore-unfixed: true`).
   * Pushes the verified image to **GitHub Container Registry (`ghcr.io`)** tagged with `${{ github.sha }}` and `:latest`.
5. **Automated Deployment (`deploy`):** Runs on a local **self-hosted runner**, updates the image tag in `k8s/deployment.yaml` to the exact commit SHA, applies Kubernetes manifests, and verifies `kubectl rollout status`.

---

## Tech Stack

| Category | Tool | Purpose |
| :--- | :--- | :--- |
| **Application** | Python 3.15, FastAPI, Uvicorn | Lightweight REST API with `/health` probe |
| **Testing** | Pytest, `pytest-cov`, `httpx2` | Unit testing & XML coverage reporting |
| **CI/CD** | GitHub Actions | Automated workflow orchestration & self-hosted CD |
| **Secrets Scanning** | Gitleaks | Detects secrets across commit history |
| **Code Quality / SAST** | SonarCloud | Static analysis, security hotspots, and Quality Gate |
| **Containerization** | Docker | Hardened runtime container image |
| **Container Security** | Trivy | Scans OS and Python packages for CVEs |
| **Registry** | GitHub Container Registry (`ghcr.io`) | Stores verified immutable images |
| **Orchestration** | Kubernetes (`k3d` / `k3s`, Traefik) | Multi-node local cluster running 3 Pod replicas |

---

## Security & Hardening Highlights

* **Supply Chain Security:**
  * All third-party GitHub Actions in `devsecops.yml` are pinned to **full 40-character commit SHAs** rather than mutable tags.
  * Python production and dev dependencies are locked with cryptographic SHA-256 hashes (`pip-compile --generate-hashes`) and installed using `--only-binary :all: --require-hashes`.
* **Container Hardening (`Dockerfile`):**
  * Built on lightweight `python:3.15-slim` with OS security patches applied (`apt-get upgrade`).
  * Removes `pip`, `setuptools`, and `ensurepip` from the final runtime image to minimize attack surface.
  * Runs as a non-root numeric user (`UID 10001`).
* **Kubernetes Reliability & Security (`k8s/`):**
  * `Deployment` with `replicas: 3`, CPU/memory `requests` and `limits`, and HTTP `readinessProbe`/`livenessProbe` targeting `/health` on port `8000`.
  * Container `securityContext` enforcing `runAsNonRoot: true` and `allowPrivilegeEscalation: false`.
  * Traffic routed via `Ingress` (`traefik`) → `Service` (`ClusterIP`) → 3 Pods.

---

## Pipeline & Deployment Results

### SonarCloud Quality Gate (`Passed` — 100% Coverage on New Code)
![SonarCloud Quality Gate](docs/images/sonarcloud-passed.jpg)

### Trivy Container Scan (`0` Vulnerabilities)
![Trivy OS & Python Scan 1](docs/images/trivy-scan-1.jpg)
![Trivy OS & Python Scan 2](docs/images/trivy-scan-2.jpg)

### Self-Hosted Runner CD Execution
![Self-Hosted Runner Deployment](docs/images/self-hosted-runner.jpg)

### Kubernetes (`k3d`) Multi-Node Pods Running
![Kubernetes Pods Running](docs/images/k3d-pods.jpg)

---

## Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── devsecops.yml          # End-to-end DevSecOps CI/CD pipeline
├── app/
│   ├── __init__.py
│   └── main.py                    # FastAPI application (/ and /health)
├── docs/
│   └── images/                    # Pipeline & cluster screenshots
├── test/
│   └── test_main.py               # Pytest unit tests
├── k8s/
│   ├── deployment.yaml            # 3 replicas, probes, resources, securityContext
│   ├── service.yaml               # ClusterIP Service (80 -> 8000)
│   └── ingress.yaml               # Traefik Ingress rule
├── Dockerfile                     # Hardened non-root container image
├── .dockerignore
├── requirements.in                # Direct production dependencies
├── requirements.txt               # Hash-locked production dependencies
├── requirements-dev.in            # Direct dev/test dependencies
├── requirements-dev.txt           # Hash-locked dev/test dependencies
└── sonar-project.properties       # SonarCloud configuration
```

---

## Local Development

### 1. Run API & Tests Locally
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --only-binary :all: --require-hashes -r requirements.txt
pip install --only-binary :all: --require-hashes -r requirements-dev.txt

# Run tests with coverage
python3 -m pytest -v --cov=app --cov-report=term-missing

# Start API server
uvicorn app.main:app --reload
```

### 2. Build & Run with Docker
```bash
docker build -t devsecops-api:v1 .
docker run --rm -p 8000:8000 devsecops-api:v1
curl http://localhost:8000/health
```

### 3. Deploy to Local `k3d` Cluster
```bash
# Create a 3-node cluster (1 server + 2 agents) with LoadBalancer on port 8080
k3d cluster create devsecops --agents 2 -p "8080:80@loadbalancer"

# Apply manifests
kubectl apply -f k8s/
kubectl get pods -o wide

# Test via Traefik Ingress
curl http://localhost:8080/health
```

---

## CI/CD Setup Requirements

To run the full pipeline in a fork of this repository:
1. **SonarCloud:** Import the repository in [SonarCloud](https://sonarcloud.io/), disable *Automatic Analysis*, update `sonar-project.properties` with your organization/project key, and add `SONAR_TOKEN` to **Settings → Secrets and variables → Actions**.
2. **GHCR Package Visibility:** After the first push, set the `ghcr.io` package visibility to **Public** (or configure an `imagePullSecret` in Kubernetes).
3. **Self-Hosted Runner:** Register a Linux self-hosted runner on the machine hosting your `k3d` cluster so the `deploy` job can run `kubectl apply`.
