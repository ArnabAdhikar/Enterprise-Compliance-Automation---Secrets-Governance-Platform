# Enterprise Compliance Automation & Secrets Governance Platform

Jerney is a full-stack blog platform demonstrating modern DevSecOps practices. This project integrates a React frontend, Node.js backend, and a PostgreSQL database into a robust CI/CD pipeline, with Infrastructure as Code (IaC) and Kubernetes deployment on AWS EKS.

## Complete Project Overview

### Technology Stack
*   **Frontend**: React.js with Vite, Nginx for serving static files.
*   **Backend**: Node.js, Express.js.
*   **Database**: PostgreSQL.
*   **Infrastructure as Code (IaC)**: Terraform (AWS VPC, EKS Auto Mode).
*   **Containerization**: Docker & Docker Compose.
*   **Orchestration**: Kubernetes (Deployments, Services, Persistent Volumes, Secrets, Network Policies).
*   **CI/CD**: GitHub Actions.
*   **Security Tools**: Hadolint (Dockerfile linting), npm audit (SCA), Trivy (Container Image Scanning), Checkov (IaC Security Scanning).

### Key Features
*   **Zero-Trust Networking**: Kubernetes NetworkPolicies restrict traffic so only the frontend can communicate with the backend, and only the backend can communicate with the database.
*   **Automated Security Scans**: Continuous integration pipeline includes automated static analysis, vulnerability scanning for container images, and infrastructure misconfiguration checks.
*   **Infrastructure as Code**: Predictable and reproducible AWS infrastructure using Terraform, leveraging EKS Auto Mode for simplified node management.
*   **GitOps Ready**: The CI/CD pipeline automatically updates Kubernetes manifests with new image tags on successful builds.

## Implementation Workflow

1.  **Code Commit**: Developers push code to the repository (main branch or pull requests).
2.  **Linting & Testing**: GitHub Actions trigger `npm run lint` for both backend and frontend codebases.
3.  **Software Composition Analysis (SCA)**: `npm audit` is run to detect known vulnerabilities in project dependencies.
4.  **Dockerfile Linting**: `Hadolint` scans the Dockerfiles for best practices and potential issues.
5.  **Build & Push**: Docker images for the frontend and backend are built and pushed to the GitHub Container Registry (GHCR).
6.  **Container Scanning**: `Trivy` scans the newly built images for OS and library vulnerabilities (failing on CRITICAL or HIGH).
7.  **IaC Security Scan**: `Checkov` analyzes the Terraform configurations and Kubernetes manifests to ensure security compliance.
8.  **Manifest Update**: On successful push to the main branch, the pipeline automatically patches the `k8s/jerney.yaml` manifest with the short Git SHA of the newly built images, committing the change back to the repository.

## How to Use It

The project provides three distinct ways to run and deploy the application.

### 1. Local Development (Docker Compose)
Ideal for testing and developing locally without setting up infrastructure.
1.  Ensure you have Docker and Docker Compose installed.
2.  From the project root, run:
    ```bash
    docker-compose up --build -d
    ```
3.  Access the application:
    *   Frontend: `http://localhost`
    *   Backend API: `http://localhost:5000`
4.  To stop the application:
    ```bash
    docker-compose down
    ```

### 2. Standalone EC2 Deployment
Ideal for a simple, single-node deployment.
1.  Launch an Ubuntu EC2 instance and SSH into it.
2.  Clone or transfer the project files to `/home/ubuntu/Jerney`.
3.  Run the setup script:
    ```bash
    sudo bash deploy/setup.sh
    ```
4.  The script will install Node.js, PostgreSQL, Nginx, PM2, build the application, and start the services.
5.  Access the blog at the EC2 instance's public IP address.

### 3. Kubernetes on AWS EKS
Ideal for production-ready, scalable deployments.
1.  **Provision Infrastructure**:
    ```bash
    cd terraform
    terraform init
    terraform apply
    ```
2.  **Configure `kubectl`**:
    Update your kubeconfig to interact with the newly created EKS cluster.
    ```bash
    aws eks update-kubeconfig --region <your-region> --name <cluster-name>
    ```
3.  **Deploy Application**:
    Apply the Kubernetes manifests.
    ```bash
    cd ../k8s
    kubectl apply -f jerney.yaml
    ```
4.  **Access the Application**:
    Since the frontend service is exposed as a `NodePort`, use port-forwarding to access it locally:
    ```bash
    kubectl port-forward svc/jerney-frontend 8080:80 -n jerney
    ```
    Visit `http://localhost:8080` in your browser.

## Troubleshooting Steps

### 1. Database Connection Issues
*   **Symptom**: Backend logs indicate "Cannot connect to database" or the application fails to start.
*   **Solution**:
    *   **Docker Compose**: Ensure the `db` container is running (`docker-compose ps`). Verify that `DB_HOST` in `docker-compose.yml` is set to `db`.
    *   **Kubernetes**: Check if the PostgreSQL pod is running: `kubectl get pods -n jerney`. Inspect the backend init container logs: `kubectl logs <backend-pod> -c wait-for-db -n jerney`. Ensure the secrets in `jerney-db-secret` match the expected values and are correctly base64-encoded.

### 2. Microservices Communication Failure
*   **Symptom**: Frontend shows errors or fails to fetch data from the backend.
*   **Solution**:
    *   Verify Kubernetes Network Policies. The `jerney-backend-allow-frontend-only` policy drops traffic from anything other than the frontend pod. Ensure labels match exactly (`app.kubernetes.io/name: jerney-frontend`).
    *   Check Nginx configuration inside the frontend pod to ensure it's proxying `/api` requests to `http://jerney-backend:5000`.

### 3. Pipeline Failures (GitHub Actions)
*   **Symptom**: CI/CD pipeline fails at security scanning stages.
*   **Solution**:
    *   **Trivy Fails**: Check the workflow logs. Trivy is configured to fail on `CRITICAL` and `HIGH` vulnerabilities. Update the base images or dependencies in `package.json` to patched versions.
    *   **Checkov Fails**: Checkov enforces IaC best practices. Review the logs for the specific `CKV` rule that failed (e.g., missing resource limits, root user privileges). Update `k8s/jerney.yaml` or `terraform/*.tf` to remediate, or add explicit skips if intentional.

### 4. Terraform Apply Failures
*   **Symptom**: `terraform apply` fails when creating the EKS cluster.
*   **Solution**: Ensure your AWS CLI is authenticated with sufficient permissions to create VPCs, IAM roles, and EKS clusters. Note that EKS Auto Mode requires specific AWSServiceRoles to be present in your account.
