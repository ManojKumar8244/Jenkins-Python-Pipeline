# Jenkins Python Pipeline — Dockerized CI with Lint, Test & Coverage

A production-ready Jenkins Declarative Pipeline for a Python application running inside an ephemeral Docker agent (`python:3.11-slim`) with environment isolation, Flake8 linting, `pytest` unit testing, JUnit XML reporting, and code coverage analysis — accompanied by a containerized Flask web application and a parallel GitHub Actions 3-scope variable workflow.

---

## 1. Project Overview

| Attribute | Detail |
| :--- | :--- |
| **Project Name** | Jenkins Python Pipeline — Dockerized CI with Lint, Test & Coverage |
| **Category** | CI/CD / Jenkins / Python / Docker |
| **Skill Level** | Intermediate DevOps |
| **Pipeline Type** | Jenkins Declarative Pipeline |
| **Build Agent** | Docker agent — `python:3.11-slim` (`-u root`) |
| **Language** | Python 3.11 |
| **Linting** | Flake8 |
| **Testing** | `pytest` + `pytest-cov` |
| **Test Reports** | JUnit XML (`reports/test-results.xml`) |
| **Coverage Report** | XML (`coverage.xml`) via `pytest-cov` |
| **Companion Web App** | Flask (`app1.py`) containerized on Ubuntu 20.04 |
| **CI Alternative** | GitHub Actions workflow with 3-scope variable demo |

---

## 2. Objectives & Expected Outcomes

### Primary Objectives
* Run the complete Python CI pipeline inside an ephemeral Docker container for full environment isolation.
* Enforce code quality automatically on every commit via Flake8 linting before tests execute.
* Execute unit tests and generate JUnit-compatible reports visible in the Jenkins UI.

### Technical Objectives
* Configure `agent { docker { image 'python:3.11-slim'; args '-u root' } }` for reproducible containerized builds.
* Create and activate a Python virtual environment (`.venv`) within a multi-line `sh` block.
* Run `flake8` against `app.py` and `tests/`.
* Execute `pytest` with `--junitxml` and `--cov` for test and coverage reporting.
* Archive coverage reports (`coverage.xml`) as Jenkins build artifacts.
* Containerize the companion Flask web application (`app1.py`) using a separate Ubuntu 20.04 `Dockerfile`.

### Business Objectives
* Eliminate environment drift between developer machines and CI servers using isolated Docker agents.
* Enforce a strict quality gate where Flake8 violations fail the build immediately at the Lint stage.
* Track test result trends directly in the Jenkins UI via JUnit report integration.
* Demonstrate GitHub Actions variable scoping (workflow-level, job-level, and step-level) as a parallel CI approach.

### Expected Outcomes
* Every trigger executes: **Checkout Code → Set Up Environment → Lint → Run Tests → Archive Reports**.
* Flake8 violations in `app.py` or `tests/` abort the pipeline at the **Lint** stage.
* `pytest` results are published to Jenkins as a JUnit test report (`reports/test-results.xml`).
* `coverage.xml` is archived as a build artifact for downstream inspection.
* The Jenkins workspace is cleaned after every build via `cleanWs()`.

---

## 3. Architecture & Execution Flow

### Jenkins Docker Agent Pipeline Flow

```text
Developer Workstation (git push)
        │
        ▼
Jenkins Server (Job Triggered)
        │
        ▼
Spin up Docker Agent: python:3.11-slim (-u root)
        ├──► Stage 1: Checkout Code (checkout scm)
        ├──► Stage 2: Set Up Environment (python -m venv .venv && pip install -r requirements.txt)
        ├──► Stage 3: Lint (flake8 app.py tests/) ──[Fail]──► Pipeline Aborted (post: failure)
        ├──► Stage 4: Run Tests (pytest --junitxml --cov) ──[Fail]──► Pipeline Aborted (post: failure)
        └──► Stage 5: Archive Reports (junit + archiveArtifacts)
                │
                ├──► Jenkins Build Artifacts: reports/test-results.xml & coverage.xml
                ├──► post: success ──► echo 'Build Passed'
                └──► post: always  ──► cleanWs()
```

### Application & Test Architecture

* **Python Arithmetic Library (`app.py`):** Exposes `add(a, b)` and `subtract(a, b)`.
* **Unit Test Suite (`tests/test_app.py`):** Verifies `add(3, 2) == 5` (`test_add`) and `subtract(5, 3) == 2` (`test_subtract`).
* **Companion Flask Web App (`app1.py`):** Listens on `0.0.0.0:8080`, serves `Hello from Container World` on `GET /`, and runs inside an Ubuntu 20.04 Docker container exposing port `8080`.

### GitHub Actions Variable Scope Hierarchy

```text
Workflow Level (env: PYTHON_VERSION: '3.9' | Trigger: push to master)
   ├──► Job: buildpythoncode-global   ──► Uses Workflow-level PYTHON_VERSION (3.9)
   ├──► Job: buildcode-python-job     ──► Overrides with Job-level PYTHON_VERSION_JOB (3.11)
   └──► Job: build-code-python-step   ──► Overrides with Step-level PYTHON_VERSION_STEP (3.12)
```

---

## 4. Tech Stack

### Application & Containerization
| Technology | Version | Purpose |
| :--- | :--- | :--- |
| **Python** | 3.11 | Application language for arithmetic library and Flask web app |
| **Flask** | 2.2.5 | HTTP web framework for the containerized companion app (`app1.py`) |
| **Docker** | Latest | Container runtime for Jenkins build agents and Flask deployment |
| **Ubuntu** | 20.04 | Base image for the companion Flask application container |
| **python:3.11-slim** | 3.11 | Ephemeral Jenkins Docker build agent image |

### Testing, Quality & CI/CD
| Technology | Purpose |
| :--- | :--- |
| **Flake8** | PEP 8 style and syntax linting on `app.py` and `tests/` |
| **pytest** | Unit test execution framework running `tests/test_app.py` |
| **pytest-cov** | Coverage plugin generating `coverage.xml` via `--cov=app` |
| **Jenkins** | CI/CD automation server executing the Declarative Pipeline |
| **Docker Pipeline Plugin** | Enables `agent { docker {} }` in Jenkins |
| **JUnit Plugin** | Publishes `reports/test-results.xml` in the Jenkins UI |
| **Workspace Cleanup Plugin** | Provides `cleanWs()` in `post { always }` |
| **GitHub Actions** | Alternative CI workflow demonstrating 3-scope variable inheritance |

---

## 5. Repository Structure

```text
Jenkins-Python-Pipeline/
├── .github/
│   └── workflows/
│       └── python-variable-scope.yml
└── Jenkins/
    └── Project 2/
        ├── app.py
        ├── app1.py
        ├── Dockerfile
        ├── Jenkinsfile
        ├── README.md
        ├── requirements.txt
        └── tests/
            └── test_app.py
```

---

## 6. Source Files & Pipeline Configuration

### `app.py`
```python
def add(a, b):
    return a + b


def subtract(a, b):
    return a - b
```

### `tests/test_app.py`
```python
from app import add, subtract


def test_add():
    assert add(3, 2) == 5


def test_subtract():
    assert subtract(5, 3) == 2
```

### `app1.py`
```python
from flask import Flask

app = Flask(__name__)


@app.route("/")
def home():
    return "Hello from Container World"


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8080)
```

### `requirements.txt`
```text
Flask==2.2.5
flake8
pytest
pytest-cov
```

### `Dockerfile` (Companion Flask Container)
```dockerfile
FROM ubuntu:20.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y python3 python3-pip && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip3 install --no-cache-dir -r requirements.txt

COPY app1.py .

EXPOSE 8080

CMD ["python3", "app1.py"]
```

### `Jenkinsfile`
```groovy
pipeline {
    agent {
        docker {
            image 'python:3.11-slim'
            args '-u root'
        }
    }

    options {
        timeout(time: 10, unit: 'MINUTES')
    }

    environment {
        PYTHONPATH = '.'
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Set Up Environment') {
            steps {
                dir('Jenkins/Project 2') {
                    sh '''
                        python -m venv .venv
                        . .venv/bin/activate
                        pip install --upgrade pip
                        pip install -r requirements.txt
                    '''
                }
            }
        }

        stage('Lint') {
            steps {
                dir('Jenkins/Project 2') {
                    sh '''
                        . .venv/bin/activate
                        flake8 app.py tests/
                    '''
                }
            }
        }

        stage('Run Tests') {
            steps {
                dir('Jenkins/Project 2') {
                    sh '''
                        . .venv/bin/activate
                        mkdir -p reports
                        pytest tests --junitxml=reports/test-results.xml --cov=app --cov-report=xml
                    '''
                }
            }
        }

        stage('Archive Reports') {
            steps {
                dir('Jenkins/Project 2') {
                    junit 'reports/test-results.xml'
                    archiveArtifacts artifacts: '**/coverage.xml', allowEmptyArchive: true
                }
            }
        }
    }

    post {
        success {
            echo 'Build Passed'
            // slackSend(color: 'good', message: "SUCCESS: Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]' (${env.BUILD_URL})")
        }
        failure {
            echo 'Build Failed'
            // slackSend(color: 'danger', message: "FAILED: Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]' (${env.BUILD_URL})")
        }
        always {
            cleanWs()
        }
    }
}
```

### `.github/workflows/python-variable-scope.yml`
```yaml
name: Python CI - Variable Scope Hierarchy

env:
  PYTHON_VERSION: '3.9'

on:
  push:
    branches:
      - master

jobs:
  buildpythoncode-global:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Python ${{ env.PYTHON_VERSION }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ env.PYTHON_VERSION }}

      - name: Print Python version (Workflow-level scope)
        run: python --version

  buildcode-python-job:
    runs-on: ubuntu-latest
    env:
      PYTHON_VERSION_JOB: '3.11'
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Python ${{ env.PYTHON_VERSION_JOB }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ env.PYTHON_VERSION_JOB }}

      - name: Print Python version (Job-level scope)
        run: python --version

  build-code-python-step:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Python 3.12
        env:
          PYTHON_VERSION_STEP: '3.12'
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Print Python version (Step-level scope)
        env:
          PYTHON_VERSION_STEP: '3.12'
        run: |
          echo "Step variable: $PYTHON_VERSION_STEP"
          python --version
```

---

## 7. Setup & Verification Guide

### Step 1: Jenkins Host Preparation
1. Ensure Docker Engine is installed and the `jenkins` user belongs to the `docker` group:
   ```bash
   sudo usermod -aG docker jenkins
   sudo systemctl restart jenkins
   sudo -u jenkins docker info
   ```
2. Install the **Docker Pipeline**, **JUnit**, and **Workspace Cleanup** plugins in **Manage Jenkins → Plugins**.

### Step 2: Configure the Jenkins Pipeline Job
1. Click **New Item** → select **Pipeline** → name it `Jenkins-Project-2-Python-CI`.
2. Under **Pipeline**:
   * **Definition:** `Pipeline script from SCM`
   * **SCM:** `Git`
   * **Branch Specifier:** `*/main`
   * **Script Path:** `Jenkins/Project 2/Jenkinsfile`
3. Save and click **Build Now**. Verify all 5 stages turn green and inspect **Tests** (`reports/test-results.xml`) and **Artifacts** (`coverage.xml`).

### Step 3: Build & Test the Companion Flask Container
```bash
cd "Jenkins/Project 2"
docker build -t flask-container-app .
docker run -d -p 8081:8080 --name flask-demo flask-container-app
curl http://localhost:8081
# Expected output: Hello from Container World
docker rm -f flask-demo
```

---

## 8. Challenges & Key Learnings

| Challenge | Root Cause | Solution |
| :--- | :--- | :--- |
| `pip install` fails inside the Docker container | Default non-root container user lacks write access to Python site-packages | Added `args '-u root'` to the `docker` agent block |
| `from app import add` fails in `pytest` | Python cannot resolve project-root modules when running inside `tests/` | Set `PYTHONPATH = '.'` at the pipeline `environment` level |
| `reports/` directory missing when `pytest` runs | `--junitxml=reports/test-results.xml` requires the parent directory to exist beforehand | Added `mkdir -p reports` before executing `pytest` |
| Virtual environment activation lost between commands | Each `sh` step spawns a separate subshell | Grouped environment activation and commands into single multi-line `sh '''...'''` blocks |
| `archiveArtifacts` fails if `coverage.xml` is skipped or nested | `coverage.xml` is written at the project root and may not exist on aborted runs | Used glob `**/coverage.xml` with `allowEmptyArchive: true` |

### Key Takeaways
* **Reproducible Builds:** Using `python:3.11-slim` as a Docker agent ensures consistent Python versions and dependencies across every build without polluting the Jenkins host.
* **Pipeline Resilience:** Setting `timeout(time: 10, unit: 'MINUTES')` at the `options` level prevents stalled builds, while `cleanWs()` in `post { always }` prevents virtual environments and reports from filling up server disk space.
* **Extensible Notifications:** Including commented `slackSend` hooks in `post { success }` and `post { failure }` prepares the pipeline for instant team alerts once Slack credentials are added.
