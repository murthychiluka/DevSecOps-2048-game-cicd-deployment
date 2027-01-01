# Deploying DevSecOps with Jenkins CI/CD for 2048 Game

## 1. Project Overview

This project demonstrates the implementation of a **DevSecOps CI/CD pipeline** for deploying a 2048 Game application using Jenkins, Docker, SonarQube, Trivy, GitHub, and Kubernetes.

The primary objective is to automate the complete software delivery lifecycle, integrating security checks at different stages of the CI/CD pipeline.

The pipeline automates:

- Source code management using GitHub.
- CI/CD orchestration using Jenkins.
- Static code analysis using SonarQube.
- Dependency vulnerability scanning using OWASP Dependency-Check.
- Filesystem and container image vulnerability scanning using Trivy.
- Application build and unit testing.
- Docker image creation and publishing to Docker Hub.
- Application deployment to Kubernetes.
- Monitoring and observability of the deployed application.

## 2. Architecture

### High-Level Architecture

Developer → GitHub → Jenkins → Security Scanning → Code Analysis → Build & Test → Docker Image → Docker Hub → Kubernetes Deployment → 2048 Game Application

### Architecture Components

| Component | Tool | Purpose |
|---|---|---|
| Source Control | GitHub | Manage application source code |
| CI/CD Orchestration | Jenkins | Automate pipeline execution |
| Dependency Security | OWASP Dependency-Check | Identify vulnerable dependencies |
| Filesystem Security | Trivy | Scan project files and dependencies |
| Code Quality | SonarQube | Analyze code quality and security issues |
| Application Runtime | Node.js | Manage application dependencies |
| Containerization | Docker | Build application container images |
| Container Registry | Docker Hub | Store and manage Docker images |
| Deployment | Kubernetes | Deploy and manage application containers |
| Monitoring | Monitoring & Observability tools | Monitor application and infrastructure |

## 3. Technology Stack

- **Source Control:** Git, GitHub
- **CI/CD:** Jenkins
- **Code Quality:** SonarQube
- **Security Scanning:** OWASP Dependency-Check, Trivy
- **Application:** 2048 Game, Node.js
- **Containerization:** Docker
- **Container Registry:** Docker Hub
- **Container Orchestration:** Kubernetes
- **Deployment Strategy:** Rolling Updates
- **Application Availability:** Kubernetes Self-Healing
- **Scaling:** Kubernetes Auto Scaling

## 4. CI/CD Pipeline Stages

The Jenkins pipeline consists of eight major stages.

### Stage 1: Checkout

- Developer pushes application code to GitHub.
- GitHub webhook triggers the Jenkins pipeline.
- Jenkins checks out the latest source code from the repository.
- The required branch is selected for the build.

**Tools:** Git, GitHub, Jenkins

### Stage 2: Code Analysis

- Analyze source code using SonarQube.
- Identify code quality issues.
- Detect bugs, code smells, and security vulnerabilities.
- Evaluate the configured Quality Gate.

**Tools:** SonarQube

### Stage 3: Build

- Install required application dependencies.
- Build the 2048 Game application.
- Prepare application artifacts for testing and containerization.

**Tools:** Node.js, npm

### Stage 4: Unit Testing

- Execute application unit tests.
- Validate individual application components.
- Identify functional issues before deployment.
- Publish test results in Jenkins.

**Objective:** Ensure application functionality before proceeding to deployment.

### Stage 5: Security Scan

Perform security checks to identify vulnerabilities in application dependencies and files.

**OWASP Dependency-Check**
- Analyze project dependencies.
- Identify known vulnerabilities in third-party libraries.
- Generate dependency vulnerability reports.

**Trivy Filesystem Scan**
- Scan the project filesystem.
- Identify vulnerabilities in dependencies and configuration files.
- Generate security scan reports.

**Docker Policy Scan (Optional)**
- Perform additional container-related policy checks.

**Tools:** OWASP Dependency-Check, Trivy, Docker

### Stage 6: Build Docker Image

- Create a Docker image using the application source code.
- Use the Dockerfile to define the application runtime environment.
- Package the application and its dependencies into an image.
- Apply an appropriate image tag.

Example:

```bash
docker build -t <dockerhub-username>/2048-game:v1 .
```

### Stage 7: Push Docker Image

- Authenticate with Docker Hub using Jenkins credentials.
- Push the generated Docker image to Docker Hub.
- Store and manage application images in the container registry.

Example:

```bash
docker login

docker push <dockerhub-username>/2048-game:v1
```

**Container Registry:** Docker Hub

### Stage 8: Deploy to Kubernetes

- Deploy the Docker image to the Kubernetes cluster.
- Create or update the application deployment.
- Deploy the application in the `2048-Game` namespace.
- Expose the application using a Kubernetes LoadBalancer service.

Deployment capabilities include:

**Rolling Updates**
- Gradually replace old application pods with new pods.
- Minimize application downtime during deployments.

**Self-Healing**
- Kubernetes automatically recreates failed pods.
- Maintains the desired number of application replicas.

**Auto Scaling**
- Scale application replicas based on configured resource utilization and scaling policies.

## 5. Security Integration – DevSecOps

Security is integrated throughout the CI/CD pipeline rather than being treated as a separate activity.

| Security Tool | Security Purpose |
|---|---|
| SonarQube | Static code analysis and code quality |
| OWASP Dependency-Check | Identify vulnerable third-party dependencies |
| Trivy | Filesystem vulnerability scanning |
| Docker | Container image creation and optional policy scanning |

### Why DevSecOps?

Traditional DevOps focuses on integrating development and operations.

DevSecOps extends this approach by integrating security into every phase of the software delivery lifecycle.

Benefits:

- Early identification of security vulnerabilities.
- Reduced security risks.
- Automated security validation.
- Improved code quality.
- Secure container images.
- Consistent deployment practices.

## 6. Containerization

Docker is used to package the 2048 Game application into a portable container image.

Benefits:

- Consistent application execution environments.
- Simplified application deployment.
- Application portability across environments.
- Easier integration with Kubernetes.
- Versioned container images.

Example Docker commands:

```bash
# Build Docker image
docker build -t 2048-game:v1 .

# List Docker images
docker images

# Run container
docker run -d -p 8080:80 2048-game:v1

# Check running containers
docker ps
```

## 7. Kubernetes Deployment

The application is deployed to a Kubernetes cluster.

### Namespace

A dedicated namespace is created to logically isolate application resources.

```bash
kubectl create namespace 2048-Game
```

### Deployment

The Kubernetes Deployment manages application pods and ensures the desired number of replicas are running.

Example:

```bash
kubectl get deployments -n 2048-Game

kubectl get pods -n 2048-Game
```

### Service

A LoadBalancer service exposes the application externally.

```bash
kubectl get svc -n 2048-Game
```

### Verify Application Deployment

```bash
# Check namespace
kubectl get namespaces

# Check pods
kubectl get pods -n 2048-Game

# Check deployments
kubectl get deployments -n 2048-Game

# Check services
kubectl get services -n 2048-Game

# Check deployment status
kubectl rollout status deployment/<deployment-name> -n 2048-Game
```

## 8. Kubernetes Deployment Strategies

### Rolling Update

Rolling updates gradually replace existing pods with new pods.

Advantages:
- Minimizes downtime.
- Provides controlled application updates.
- Maintains application availability during deployments.

### Self-Healing

Kubernetes continuously monitors the desired state of the application.

If a pod fails, Kubernetes attempts to recreate it to maintain the desired replica count.

### Auto Scaling

Kubernetes Horizontal Pod Autoscaler (HPA) can automatically increase or decrease the number of application replicas based on configured metrics.

Example:

```bash
kubectl get hpa -n 2048-Game
```

## 9. Build Artifacts and Reports

The Jenkins pipeline maintains relevant build and security artifacts.

Artifacts include:

- OWASP Dependency-Check reports.
- Trivy security scan reports.
- Jenkins build logs.
- Application build and test results.

These artifacts help developers and DevOps engineers troubleshoot failures and track security findings.

## 10. Monitoring and Observability

Monitoring and observability are important for maintaining application health after deployment.

The monitoring layer can be used to track:

- Application availability.
- Kubernetes pod health.
- CPU and memory utilization.
- Application logs.
- Deployment status.
- Infrastructure performance.

The specific monitoring tools can be integrated based on project requirements.

## 11. End-to-End Workflow

1. Developer makes changes to the 2048 Game application.
2. Developer pushes code to GitHub.
3. GitHub webhook triggers Jenkins.
4. Jenkins checks out the latest source code.
5. SonarQube performs code quality analysis.
6. Jenkins installs application dependencies.
7. Application build and unit tests are executed.
8. OWASP Dependency-Check performs dependency vulnerability scanning.
9. Trivy performs filesystem security scanning.
10. Jenkins builds the Docker image.
11. Docker image is pushed to Docker Hub.
12. Jenkins deploys the updated application to Kubernetes.
13. Kubernetes performs a rolling update.
14. Kubernetes maintains application availability through self-healing and auto scaling.
15. Monitoring and observability help track application health.

## 12. Benefits of This Project

- End-to-end CI/CD automation.
- Integration of security into the CI/CD pipeline.
- Automated code quality and vulnerability scanning.
- Docker-based application packaging.
- Centralized container image management.
- Kubernetes-based application deployment.
- Reduced manual deployment activities.
- Improved application availability.
- Scalable and reliable application infrastructure.

## 13. Conclusion

This project demonstrates how to implement a practical DevSecOps pipeline using Jenkins CI/CD.

By integrating GitHub, SonarQube, OWASP Dependency-Check, Trivy, Docker, Docker Hub, and Kubernetes, the project automates the application delivery process while incorporating security checks.

The overall implementation provides a foundation for building secure, reliable, scalable, and automated software delivery workflows.

**Key Takeaway:** Build once, scan continuously, deploy automatically, and monitor continuously.





# Getting Started with 2048

This game (2048) was built using **React** and **TypeScript**. The unique part of this example is animations. The animations in React aren't that straightforward, so I hope you can learn something new from it.


## How To Play?

You can play 2048 on [Github pages](https://mateuszsokola.github.io/2048-in-react/)

## Available Scripts

In the project directory, you can run:

### `yarn start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.\
You will also see any lint errors in the console.

### `yarn build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).
