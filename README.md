# DevOps Tech Challenge 2

## Project Overview

For Tech Challenge 2, I built and deployed a containerized Node.js application using AWS, Terraform, Docker, Kubernetes, Helm, Amazon ECR, Amazon EKS, and Jenkins.

The project focused on creating AWS infrastructure with Terraform, containerizing the application with Docker, deploying the application to Kubernetes, configuring automatic scaling, and creating a Jenkins CI/CD pipeline to automate the deployment process.

---

## Architecture

The deployment workflow was:

GitHub  
↓  
Jenkins  
↓  
Docker Build  
↓  
Application Test  
↓  
Amazon ECR  
↓  
Amazon EKS  
↓  
Helm  
↓  
Application Load Balancer  
↓  
Node.js Application

---

## Technologies Used

- AWS
- Terraform
- Docker
- Amazon ECR
- Amazon EKS
- Kubernetes
- Helm
- Jenkins
- GitHub
- Node.js
- AWS CLI
- kubectl

---

## Project Structure

```text
devops-challenge2/
│
├── app/
│   ├── Dockerfile
│   ├── package.json
│   └── index.js
│
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── ...
│
├── helm/
│   └── challenge2/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│
├── Jenkinsfile
├── README.md
└── .gitignore

