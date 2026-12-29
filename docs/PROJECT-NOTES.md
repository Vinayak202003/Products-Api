# Project implementation notes

## Application

- Spring Boot application using Java 17.
- Maven artifact: `01_Products_API`.
- Spring Data REST base path: `/api`.
- Product resources used during validation: `/api/products` and `/api/product-category`.
- The application listens on port 8080.

## CI/CD flow

The committed Jenkinsfile in this repository snapshot performs these stages:

1. Clone the application repository's `main` branch.
2. Build the application with Maven.
3. Build a Docker image.
4. Authenticate to Docker Hub using a Jenkins credential and push the image.
5. Apply the Kubernetes manifest.

SonarQube was also configured as part of the wider project workflow. Keep its server URL and token in Jenkins configuration/credentials rather than committing tokens or passwords.

## Kubernetes resources

- Deployment: `productsapideployment`
- Pod label: `app=products`
- Container: `productscontainer`
- Container port: `8080`
- Service: `productssvc`
- Service type: `LoadBalancer`
- Service port: `80`, target port: `8080`

## Database configuration

The application configuration in this repository uses environment variables for the JDBC URL, username, and password. In Kubernetes, inject these values from an appropriate Secret/ConfigMap. Never store database credentials in Git.

## Security and portability checklist

- Replace the example Docker image reference if deploying under another Docker Hub account.
- Ensure Jenkins credentials are configured with the IDs expected by the pipeline.
- Ensure Jenkins has the required Maven, Docker, and kubectl tools and permission to access the target EKS cluster.
- Create the database and required database user before starting the application.
- Configure RDS security groups and VPC routing to allow only required application traffic.
- Do not commit AWS account IDs, access keys, private keys, kubeconfig files, database passwords, or SonarQube tokens.
