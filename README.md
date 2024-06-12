# Comprehensive GitHub Actions CI/CD Showcase 🚀

Welcome to my GitHub Actions portfolio repository! This repository serves as a centralized demonstration of my capabilities in designing, implementing, and managing robust Continuous Integration and Continuous Deployment (CI/CD) pipelines across various technologies and cloud providers.

## 🌟 Overview

In modern software development, automation is the key to velocity, reliability, and scale. This repository houses **10 diverse, production-ready GitHub Actions workflows**, each tailored to solve specific deployment, code quality, or DevSecOps challenges. 

By exploring these pipelines, you will see practical implementations of:
- **Cloud-Native Deployments:** AWS (ECS, Lambda, Amplify), Azure (AKS, ACR, Static Web Apps).
- **Infrastructure as Code (IaC):** Automated Terraform provisioning.
- **Kubernetes Orchestration:** Helm chart deployments to AKS.
- **DevSecOps & Quality:** SonarQube code scanning and OWASP dependency checks.
- **Traditional Server Management:** Direct SSH deployments with Docker.

> **Note:** All triggers are currently set to `workflow_dispatch` (manual execution) to prevent unintended deployments, ensuring the repository remains a safe showcase environment.

---

## 🛠️ Pipeline Directory

### 1. Code Quality & Testing
- **[Build, Test & SonarQube](.github/workflows/build-test-sonar.yml):** Standardized Java/Maven build process integrated with SonarQube for static code analysis, ensuring high code quality standards before deployment.

### 2. DevSecOps & Security
- **[OWASP PR Scanner](.github/workflows/owasp-scan-pr.yml):** A critical "shift-left" security pipeline triggered on Pull Requests to run OWASP Dependency Checks, catching vulnerabilities early in the software development lifecycle (SDLC).

### 3. Container Registries & Build
- **[Azure Container Registry (ACR) Push](.github/workflows/docker-to-acr.yml):** Automatically builds, dynamically tags using GitHub context/metadata, and pushes Docker images to Azure Container Registry.

### 4. Advanced Cloud Orchestration (AWS ECS)
- **[AWS ECR Push & ECS Restart](.github/workflows/ecr-push-ecs-restart.yml):** Authenticates securely with AWS, builds and pushes an image to Elastic Container Registry (ECR), and issues a command to force a new rolling deployment on an Elastic Container Service (ECS) cluster.

### 5. Serverless & Frontend Hosting (AWS)
- **[AWS Amplify Deployment](.github/workflows/aws-amplify.yml):** Seamlessly builds a Node.js frontend application and deploys it to AWS Amplify using zipped artifacts.

### 6. Cloud Web Apps (Azure)
- **[Azure Static Web Apps](.github/workflows/azure-static-web-app.yml):** Manages the full lifecycle of a frontend application using Azure's native actions, including deploying updates and managing preview environments during Pull Requests.

### 7. Traditional VM / Server Deployments
- **[DockerHub & SSH Deploy](.github/workflows/dockerhub-ssh-deploy.yml):** Pushes the latest build to Docker Hub, then establishes a secure SSH connection to a remote Linux server to seamlessly pull and restart the Docker container on a specific port.

### 8. Infrastructure as Code (IaC)
- **[Terraform Deployment](.github/workflows/terraform-deploy.yml):** Automates the provisioning of cloud infrastructure using HashiCorp Terraform. Includes comprehensive steps for `fmt`, `init`, `plan`, and `apply` (only on main branch merges).

### 9. Kubernetes (K8s) Deployments
- **[Helm Deployment to AKS](.github/workflows/helm-deploy-aks.yml):** A highly advanced pipeline that configures `kubelogin`, retrieves Azure Kubernetes Service (AKS) cluster credentials, and executes a zero-downtime deployment using Helm charts.

### 10. Serverless Architectures (AWS Lambda)
- **[Serverless Python API](.github/workflows/serverless-python-lambda.yml):** Utilizes the Serverless Framework to package and deploy a scalable Python API directly to AWS Lambda and API Gateway.

---

## 💡 Key Skills Demonstrated
- **Pipeline Orchestration:** Matrix builds, environment variables, GitHub Secrets management, conditionals.
- **Security Best Practices:** Non-interactive authentications (OIDC/kubelogin), least-privilege AWS/Azure configuration.
- **Multi-Cloud Proficiency:** Familiarity with both AWS and Microsoft Azure ecosystems.
- **Containerization:** Deep understanding of Docker build contexts, tagging strategies, and repository management.

---
*Created and maintained by [Ajit Rai]*
