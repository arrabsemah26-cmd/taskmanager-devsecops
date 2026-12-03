# Task Manager - DevSecOps mini-project

Spring Boot REST API for task management, delivered through a secured CI/CD pipeline
(Jenkins, SonarQube, OWASP Dependency-Check, Docker, Trivy, Docker Hub, Minikube, OWASP ZAP).

## Architecture

The following diagram illustrates the automated DevSecOps pipeline implemented in this project.

```mermaid
flowchart TD
    A["GitHub - develop branch"] -->|"Polling every 2 minutes"| B["Jenkins CI/CD"]

    B --> C["1. Checkout"]
    C --> D["2. Maven Build and Unit Tests"]
    D --> E["3. SonarQube Analysis and Quality Gate"]
    E --> F["4. OWASP Dependency-Check"]
    F --> G["5. Docker Build"]
    G --> H["6. Trivy Image Scan"]
    H --> I["7. Publish Image to Docker Hub"]
    I --> J["8. Deploy to Kubernetes / Minikube"]
    J --> K["9. OWASP ZAP Baseline Scan"]

   K --> L["Security Reports and Analysis"]
```

## Screenshots & Execution Results

This section presents screenshots demonstrating the execution of the DevSecOps pipeline, Kubernetes deployment, and security analysis results.

### 1. SonarQube Analysis

SonarQube code quality analysis and Quality Gate results.

![SonarQube Overview](docs/screenshots/sonarqube-overview.png)

### 2. Jenkins CI/CD Pipeline

Successful execution of all stages in the automated CI/CD pipeline.

![Jenkins Pipeline](docs/screenshots/jenkins-pipeline.png)

### 3. Jenkins Build Artifacts

Security reports generated and archived during the pipeline execution.

![Jenkins Build Artifacts](docs/screenshots/jenkins-build-artifacts.png)

### 4. Kubernetes Deployment

The Task Manager application pod running successfully, with its Kubernetes service exposed through NodePort.

![Kubernetes Pods and Services](docs/screenshots/kubernetes-pods-and-services.png)

### 5. Trivy Security Scan

Trivy scan results showing zero detected vulnerabilities in the Docker image and application JAR.

![Trivy Report](docs/screenshots/trivy-report.png)

### 6. OWASP ZAP Security Scan

OWASP ZAP baseline scan results showing no High or Medium risk alerts.

![OWASP ZAP Report](docs/screenshots/zap-report.png)


## Application

REST API on `/api/tasks` (create, list, get, update, delete). Input validation with
Bean Validation, H2 in-memory database, health probes on `/actuator/health`.

| Method | Path | Description |
|---|---|---|
| GET | /api/tasks | List tasks |
| GET | /api/tasks/{id} | Get one task |
| POST | /api/tasks | Create a task |
| PUT | /api/tasks/{id} | Update a task |
| DELETE | /api/tasks/{id} | Delete a task |

## Prerequisites

Ubuntu, Java 17, Maven 3.9, Git, Docker, Minikube and kubectl, Jenkins (port 8090),
SonarQube (Docker, port 9000), Trivy.

## Run locally

~~~sh
mvn clean test
mvn spring-boot:run -Dspring-boot.run.arguments=--server.port=9090
curl http://localhost:9090/actuator/health
~~~

## Docker

~~~sh
docker build -t taskmanager:local .
docker run -p 9090:8080 taskmanager:local
~~~

## Kubernetes (Minikube)

~~~sh
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/deployment.yaml
kubectl get pods
curl http://$(minikube ip):30080/actuator/health
~~~

The Deployment sets resource requests and limits, liveness and readiness probes,
and runs as a non-root user without privilege escalation.

## CI/CD pipeline

The `Jenkinsfile` is versioned with the project. Jenkins polls the repository and runs
the stages above on every change. Credentials (Docker Hub, SonarQube, NVD API key) are
stored in Jenkins credentials, never in the repository.

## Security policy

| Control | Tool | Policy |
|---|---|---|
| Code quality and SAST | SonarQube | Quality Gate must pass, otherwise the pipeline stops |
| Dependencies | OWASP Dependency-Check | Build fails on a CVE with CVSS >= 9 (CRITICAL); lower severities are reported |
| Image | Trivy | Build fails on a CRITICAL vulnerability with an available fix; HIGH is reported; unfixed vulnerabilities are ignored |
| Running app | OWASP ZAP | Baseline (passive) scan; report archived, alerts analysed manually |

A ZAP scan does not guarantee the absence of vulnerabilities; it complements the other controls.

## Published image

`arrab/taskmanager` on Docker Hub, tagged with the Jenkins build number and `latest`.

## Reports

Archived by Jenkins in each build: `trivy-report.txt`, `dependency-check-report.html`, `zap-reports/zap-report.html`.
SonarQube results are available in the SonarQube project dashboard.

## Branches

- `main`: stable version
- `develop`: working branch, built by Jenkins
