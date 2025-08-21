# oddball-code-challenge-repo-1755791867325

# Coding Challenge

## Problem Description
As a DevOps Engineer, you are tasked with automating the deployment of a sample web application using AWS. The application consists of a frontend built with React and a backend API built with Node.js. Your goal is to create a CI/CD pipeline using GitHub Actions, provision the necessary infrastructure using Terraform, and deploy the application to AWS.

The application should be containerized using Docker, and you will use Kubernetes for orchestration. Additionally, you need to ensure that the deployment process adheres to best practices in security and compliance.

## Requirements
1. **CI/CD Pipeline**: Create a GitHub Actions workflow that builds the Docker images for both the frontend and backend applications, runs tests, and deploys them to an AWS EKS cluster.
   
2. **Infrastructure as Code**: Use Terraform to provision the following AWS resources:
   - An EKS cluster
   - A load balancer
   - An RDS database instance
   - An S3 bucket for static files

3. **Docker**: Write Dockerfiles for both the frontend and backend applications, ensuring that they follow best practices for security and performance.

4. **Kubernetes**: Create Kubernetes manifests for deploying the frontend and backend services, including appropriate service and ingress configurations.

5. **Documentation**: Document the setup process, including steps for deploying the application locally and on AWS.

## Technical Specifications
- Use **Terraform** for infrastructure provisioning.
- Use **GitHub Actions** for continuous integration and continuous deployment.
- Use **Docker** for containerization.
- Use **Kubernetes** for orchestration.
- Frontend: React application (provided in starter files).
- Backend: Node.js API (provided in starter files).
- Use **AWS** for hosting the application.

## Evaluation Criteria
- **Functionality**: Does the application deploy successfully to AWS? Are all required components included?
- **Code Quality**: Is the code clean, well-structured, and adheres to best practices?
- **Documentation**: Is the setup and deployment process clearly documented?
- **Security**: Are security best practices followed in the Dockerfiles and CI/CD pipeline?
- **Automation**: Is the CI/CD pipeline fully automated without manual intervention?

## Submission Instructions
1. Fork the repository containing the starter files.
2. Implement the required features and fixes according to the specifications.
3. Create a README.md file that includes:
   - A brief overview of your implementation.
   - Instructions on how to set up and deploy the application.
   - Any assumptions or decisions made during development.
4. Push your changes to your forked repository.
5. Submit a pull request to the original repository for review.

---

## Starter Code Files

### `Dockerfile.frontend`
```dockerfile
# Dockerfile for frontend
FROM node:14

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

CMD ["npm", "start"]
```

### `Dockerfile.backend`
```dockerfile
# Dockerfile for backend
FROM node:14

WORKDIR /usr/src/app

COPY package*.json ./
RUN npm install

COPY . .

CMD ["node", "server.js"]
```

### `main.tf`
```hcl
# Terraform configuration for AWS
provider "aws" {
  region = "us-east-1"
}

resource "aws_eks_cluster" "example" {
  name     = "example-cluster"
  role_arn = aws_iam_role.example.arn

  vpc_config {
    subnet_ids = aws_subnet.example.*.id
  }
}

resource "aws_rds_instance" "example" {
  identifier = "example-db"
  engine     = "postgres"
  instance_class = "db.t2.micro"
  allocated_storage = 20
  username   = "admin"
  password   = "password"
}
```

### `k8s-deployment.yaml`
```yaml
# Kubernetes deployment for backend
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: backend-image:latest
        ports:
        - containerPort: 3000
```

### `k8s-service.yaml`
```yaml
# Kubernetes service for backend
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  type: ClusterIP
  ports:
    - port: 3000
      targetPort: 3000
  selector:
    app: backend
```

### `README.md`
```markdown
# Sample Web Application Deployment

## Overview
This project contains a sample web application consisting of a frontend and backend. The goal is to automate the deployment process using AWS and CI/CD practices.

## Setup Instructions
1. Clone the repository.
2. Navigate to the Terraform directory and run `terraform init` and `terraform apply`.
3. Build and push Docker images.
4. Deploy the application using Kubernetes.

## Assumptions
- AWS CLI is configured and accessible.
- Docker and Kubernetes cluster are set up.
```

---

Use the starter files provided to complete the challenge, fix any bugs, and implement the missing functionality according to the requirements. Good luck!