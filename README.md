\# DevOps Tech Challenge 2



\## Project Overview



This project demonstrates the deployment and automation of a Node.js application using AWS, Docker, Kubernetes, Terraform, Helm, and Jenkins.



The application is containerized with Docker and deployed to an Amazon EKS cluster. An Application Load Balancer exposes the application to the internet, while Kubernetes Horizontal Pod Autoscaling (HPA) is configured to scale the application based on CPU and memory utilization.



A Jenkins CI/CD pipeline automates the process of building the Docker image, testing the application, pushing the image to Amazon ECR, and deploying the application to Amazon EKS.



\---



\## Technologies Used



\- AWS

\- Terraform

\- Amazon EKS

\- Amazon EC2

\- Amazon ECR

\- Application Load Balancer (ALB)

\- Kubernetes

\- Helm

\- Docker

\- Jenkins

\- GitHub

\- Node.js

\- Express

\- Metrics Server

\- Horizontal Pod Autoscaler (HPA)



\---



\## Project Structure



```text

devops-challenge2/

├── app/

│   ├── Dockerfile

│   ├── index.js

│   ├── package.json

│   └── package-lock.json

├── helm/

│   └── challenge2/

├── k8s/

├── terraform/

├── Jenkinsfile

├── README.md

└── .gitignore

