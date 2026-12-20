# TaskBoard: microservices CI/CD on Jenkins, Docker, Kubernetes, Prometheus and Grafana

A deliberately small task-list application made of three Python (Flask) microservices and PostgreSQL,
with a Jenkins pipeline that builds, tests, containerises and deploys it to Minikube and monitors it.

## Architecture

```
Browser ──> web (5000) ──> task-service (5001) ──> PostgreSQL (5432, PV + PVC)
              │
              └──> stats-service (5002) ──> task-service
```

| Service         | Responsibility                                                      | Calls               |
| --------------- | ------------------------------------------------------------------- | ------------------- |
| `web`           | HTML front end: list, add, complete and delete tasks; shows stats   | task-service, stats-service |
| `task-service`  | REST API for tasks (`/tasks`), stores them in PostgreSQL            | PostgreSQL          |
| `stats-service` | Summary of tasks (`/stats`): total, done, pending, percent done     | task-service        |

Every service exposes `/health` and Prometheus metrics on `/metrics`
(`http_requests_total`, `http_request_duration_seconds`).

## Repository layout

| Path                | Contents                                                          |
| ------------------- | ----------------------------------------------------------------- |
| `services/*/`       | Code, unit tests (`tests/`), requirements and Dockerfile per service |
| `functional-tests/` | Selenium tests and their Docker image                             |
| `k8s/`              | Namespace, PostgreSQL (PV, PVC, Deployment, Service), services, HPA, load generator |
| `monitoring/`       | kube-prometheus-stack values, ServiceMonitor, Grafana dashboard   |
| `load/`             | Locust workload and its Kubernetes manifest                       |
| `scripts/`          | Port forwarding, gradual load and availability check helpers      |
| `Jenkinsfile`       | The CI/CD pipeline                                                |

## Pipeline

1. Code Fetch, 2. Code Build (Docker agent `python:3.12-slim`), 3. Unit Testing (pytest, JUnit),
4. Docker Image Creation (push to Docker Hub, tags `<build>` and `latest`),
5. Functional Testing (Selenium in Docker, screenshots of failures), 6. Kubernetes Deployment (Minikube),
7. Prometheus / Grafana (kube-prometheus-stack via Helm), 8. Cleanup (after a delay, when `RUN_CLEANUP` is ticked).

## Ports on the EC2 host

| Port  | What                  |
| ----- | --------------------- |
| 8080  | Jenkins               |
| 30080 | TaskBoard web         |
| 30030 | Grafana               |
| 30090 | Prometheus            |
| 30089 | Locust web UI         |

## Run the unit tests locally

```bash
cd services/task-service
python -m venv .venv && .venv/bin/pip install -r requirements-dev.txt
.venv/bin/python -m pytest -v
```
