# Products API – AWS DevOps Project

This repository contains the selected application and deployment files for the Products API project, along with project documentation.

The original application source repository is [01_products_api](https://github.com/Vinayak202003/01_products_api). This repository is the companion project/portfolio repository.

## Project summary

A Java 17 and Spring Boot REST API that exposes product and product-category resources through Spring Data REST. The application uses MySQL for persistence and is packaged with Maven, containerized with Docker, and deployed to Kubernetes on Amazon EKS.

## Technology stack

- Java 17
- Spring Boot 3.3.4
- Maven
- Spring Data JPA and Spring Data REST
- MySQL / Amazon RDS
- Jenkins
- SonarQube (code quality analysis in the CI/CD workflow)
- Docker and Docker Hub
- Kubernetes on Amazon EKS
- AWS EC2, VPC, VPC Peering, and RDS

## Repository layout

- `application/` – Maven build file, Spring Boot configuration, and application entry point
- `ci-cd/` – Jenkins pipeline and Dockerfile
- `kubernetes/` – Kubernetes Deployment and LoadBalancer Service manifests
- `docs/` – architecture, setup, pipeline, deployment, and troubleshooting notes

## API routes

The Spring Data REST base path is `/api`. The main collection routes used in the project are:

- `/api/products`
- `/api/product-category`

Use the external address assigned to the Kubernetes LoadBalancer Service, followed by the route. For example:

```text
http://<LOAD_BALANCER_DNS>/api/products
http://<LOAD_BALANCER_DNS>/api/product-category
```

## Configuration and secrets

Database connection settings are supplied through environment variables:

- `DB_URL` – JDBC connection URL
- `DB_USERNAME` – database username
- `DB_PASSWORD` – database password

Do not commit database passwords, Jenkins credentials, SonarQube tokens, AWS access keys, kubeconfig files, or other secrets. Configure secrets in Jenkins Credentials and Kubernetes Secrets instead.

## Build locally

Requirements: JDK 17 and Maven.

```bash
mvn clean package -DskipTests
```

The Maven build produces `target/products_api.jar`, which is used by the Dockerfile.

## Container build

From the application project root (where the generated JAR is present):

```bash
docker build -t <DOCKERHUB_USERNAME>/products-api:latest .
docker push <DOCKERHUB_USERNAME>/products-api:latest
```

Update the image reference in the Kubernetes manifest to match the image you publish.

## Deployment

Apply the manifest to a configured Kubernetes cluster:

```bash
kubectl apply -f kubernetes/Deployment.yml
kubectl get deployments
kubectl get pods
kubectl get services
```

The Service is configured as type `LoadBalancer` and forwards external port 80 to container port 8080.

## Documentation

Project-specific implementation and operational notes will be added under [docs/](docs/).

## Important note

The copied files are a curated project snapshot. The original application repository remains the source of truth for application development. Review environment-specific values before deploying to another AWS account or cluster.
