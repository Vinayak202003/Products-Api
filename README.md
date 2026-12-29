# Products API – End-to-End DevOps Project on AWS

An end-to-end DevOps project demonstrating how a Spring Boot REST API can be built, containerized, and deployed to Amazon EKS using a Jenkins CI/CD workflow, with Amazon RDS MySQL for persistent storage.

**Application source:** [01_products_api](https://github.com/Vinayak202003/01_products_api)  
**Project documentation and deployment files:** [Products-Api](https://github.com/Vinayak202003/Products-Api)

---

## Project Objective

To implement a practical CI/CD workflow for a Java-based Products REST API. The project brings together source control, automated Maven builds, code-quality tooling, Docker image management, Kubernetes deployment, and a managed MySQL database on AWS.

The application is deployed as a container on Amazon EKS and connects to Amazon RDS for database operations.

## Architecture

<!--
Add your architecture diagram here:
1. Save the image as docs/images/project-architecture.png
2. Uncomment the next line after uploading it to GitHub.
![Project architecture](docs/images/project-architecture.png)
-->

*Architecture diagram to be added.*

## Workflow Explanation

1. Developer pushes application changes to GitHub.
2. Jenkins checks out the source code.
3. Maven builds the Spring Boot application and generates the JAR package.
4. Docker builds a container image from the application.
5. Jenkins authenticates to Docker Hub using stored Jenkins credentials and pushes the image.
6. Jenkins applies the Kubernetes manifest to the Amazon EKS cluster.
7. Kubernetes runs the application pod and exposes it through a LoadBalancer Service.
8. The application connects to the MySQL database hosted on Amazon RDS.

A separate EC2 instance hosts SonarQube. Network connectivity from the Jenkins environment was configured using AWS VPC peering and routing. SonarQube code analysis was successfully completed for the `project2` project, and the Quality Gate passed.

## Environment Setup

| Component | Project usage |
|---|---|
| Cloud platform | Amazon Web Services (AWS) |
| AWS region | Asia Pacific (Mumbai) – `ap-south-1` |
| EC2 instances | Separate instances for Jenkins, SonarQube, and the EKS host |
| Operating system | Ubuntu Linux on EC2 |
| Source control | Git and GitHub |
| CI/CD automation | Jenkins |
| Build tool | Apache Maven |
| Programming language | Java 17 |
| Application framework | Spring Boot |
| Code quality | SonarQube |
| Containerization | Docker |
| Image registry | Docker Hub |
| Container orchestration | Kubernetes |
| Managed Kubernetes | Amazon EKS |
| Database | MySQL on Amazon RDS |

## Jenkins Setup and Configuration

Jenkins is hosted on an Ubuntu EC2 instance and is used to automate the application delivery workflow.

<!-- Add screenshot: Jenkins dashboard / installation -->
<!-- Suggested image path: docs/images/jenkins-dashboard.png -->

## GitHub Integration

Jenkins is configured to retrieve the application source from the GitHub repository:

[`Vinayak202003/01_products_api`](https://github.com/Vinayak202003/01_products_api)

<!-- Add screenshot: Jenkins source checkout / GitHub repository -->
<!-- Suggested image path: docs/images/github-integration.png -->

## Maven Build

Maven is used to compile and package the Spring Boot application. The project uses Java 17 and produces the executable artifact:

```text
target/products_api.jar
```

Build command:

```bash
mvn clean package -DskipTests
```

<!-- Add screenshot: successful Maven build in Jenkins -->
<!-- Suggested image path: docs/images/maven-build.png -->

## SonarQube Server Setup and Connectivity

A dedicated EC2 instance was used to host SonarQube. Jenkins runs on a separate EC2 instance. VPC peering and the required route were configured to allow network connectivity between these environments.

**Analysis status: COMPLETED — Quality Gate: PASSED.** SonarQube successfully processed the analysis report for the `project2` project. The dashboard reported 1 bug, 0 vulnerabilities, 0 security hotspots, 3 code smells, 20 minutes of technical debt, 0.0% test coverage (54 lines to cover), and 0.0% duplicated lines (237 lines of code). The analysis reported 0 duplicated blocks. Reliability, Security, Security Review, and Maintainability ratings were A. A passed Quality Gate means the configured gate conditions were met; it does not mean that the code has no issues.

<!-- Add screenshots: SonarQube project overview and Quality Gate Passed -->
<!-- Suggested image paths: docs/images/sonarqube-dashboard.png and docs/images/sonarqube-quality-gate.png -->

## Docker Image Build and Push

The application is packaged into a Docker image and pushed to Docker Hub.

Image used in the project:

```text
vhvinayak/project2:latest
```

The Dockerfile uses Eclipse Temurin Java 17, copies the generated JAR into the image, and starts the Spring Boot application on port 8080.

<!-- Add screenshot: Docker image build and Docker Hub repository -->
<!-- Suggested image path: docs/images/docker-image.png -->

## Amazon EKS Deployment

The application is deployed to the Amazon EKS cluster:

```text
Cluster: vinayak-cluster4
Deployment: productsapideployment
Container: productscontainer
Container port: 8080
Service: productssvc
Service type: LoadBalancer
```

Kubernetes applies the Deployment and Service resources from the manifest in [kubernetes/Deployment.yml](kubernetes/Deployment.yml).

Useful commands:

```bash
kubectl get nodes
kubectl get deployments
kubectl get pods
kubectl get services
kubectl describe deployment productsapideployment
```

The Kubernetes Service exposes port 80 and forwards traffic to application port 8080.

<!-- Add screenshot: EKS nodes, running pods and LoadBalancer Service -->
<!-- Suggested image path: docs/images/eks-deployment.png -->

## Amazon RDS – MySQL Database

Amazon RDS for MySQL is used as the application's managed relational database.

The application receives database configuration through environment variables. The database password is supplied through a Kubernetes Secret and is not stored in this repository.

| Variable | Purpose |
|---|---|
| `DB_URL` | JDBC connection URL |
| `DB_USERNAME` | Database username |
| `DB_PASSWORD` | Database password |

The application uses the `products_db` database and connects to MySQL on port 3306.

<!-- Add screenshot: RDS database instance details (hide endpoint/account details) -->
<!-- Suggested image path: docs/images/rds-instance.png -->

## API Validation

The Spring Data REST base path is `/api`. The main API collections used for validation are:

- `/api/products`
- `/api/product-category`

Example request URLs:

```text
http://<LOAD_BALANCER_DNS>/api/products
http://<LOAD_BALANCER_DNS>/api/product-category
```

Replace `<LOAD_BALANCER_DNS>` with the address assigned to the Kubernetes LoadBalancer Service.

<!-- Add screenshot: API response in browser or Postman -->
<!-- Suggested image path: docs/images/api-response.png -->

## CI/CD Pipeline Stages

The Jenkins pipeline file in this repository contains the following delivery stages:

| Stage | Purpose |
|---|---|
| Git Clone | Checks out the application source from GitHub |
| Maven Build | Builds the Spring Boot application |
| Build Image | Creates the Docker image |
| Docker Image Push | Pushes the image to Docker Hub using Jenkins credentials |
| Deploying in Kubernetes | Applies the Kubernetes deployment manifest |

<!-- Add screenshot: Jenkins pipeline stage view showing the actual completed run -->
<!-- Suggested image path: docs/images/jenkins-pipeline-success.png -->

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosts Jenkins and supporting services |
| AWS VPC and VPC Peering | Network connectivity between project components |
| Amazon EKS | Managed Kubernetes cluster |
| Amazon RDS for MySQL | Persistent application database |
| Ubuntu Linux | Server operating system |
| GitHub | Source code management |
| Jenkins | CI/CD automation |
| Maven | Application build and packaging |
| SonarQube | Static code analysis; Quality Gate passed |
| Docker | Application containerization |
| Docker Hub | Container image registry |
| Kubernetes | Container deployment and service exposure |
| Java 17 / Spring Boot | Application runtime and framework |

## Skills Demonstrated

- AWS EC2 and cloud infrastructure setup
- VPC networking and VPC peering
- Jenkins installation and pipeline configuration
- GitHub source-code integration
- Maven build automation
- SonarQube static code analysis and Quality Gate verification
- Docker image creation and registry operations
- Kubernetes Deployments and Services
- Amazon EKS cluster access and application deployment
- Amazon RDS and MySQL connectivity
- Kubernetes Secret-based configuration
- Linux administration and troubleshooting
- CI/CD workflow implementation

## Challenges Faced and Troubleshooting

### 1. Jenkins-to-SonarQube connectivity

**Challenge:** Jenkins and SonarQube were deployed in separate VPC network environments, and the required network route was missing.

**Resolution:** Used AWS network diagnostics to identify the missing route, added the route through the VPC peering connection, and tested connectivity from the Jenkins environment. After connectivity was established, SonarQube successfully processed the `project2` analysis report and the Quality Gate passed.

### 2. Application-to-RDS connectivity

**Challenge:** The application running in EKS needed network access to the RDS MySQL database.

**Resolution:** Reviewed the VPC connectivity and security-group rules, then tested database connectivity from the Kubernetes environment.

### 3. Secure database configuration

**Challenge:** Database credentials must not be exposed in source code or public GitHub files.

**Resolution:** Configured the database password through a Kubernetes Secret and referenced it as an environment variable in the application deployment.

## Project Outcome

This project brings together a Spring Boot API, a successful Jenkins build-and-deployment pipeline, Docker image publishing, Amazon EKS, and Amazon RDS. A separate SonarQube server was provisioned, network connectivity was configured, and code analysis for `project2` was successfully completed with a passing Quality Gate. The analysis also identified a small number of issues to review, providing opportunities for future code-quality improvements. The project provided practical experience with AWS infrastructure, CI/CD, containerization, Kubernetes, cloud networking, and troubleshooting.

## Repository Structure

```text
Products-Api/
├── application/
│   ├── pom.xml
│   └── src/
│       └── main/
│           ├── java/
│           └── resources/
│               └── application.properties
├── ci-cd/
│   ├── Dockerfile
│   └── Jenkinsfile
├── kubernetes/
│   └── Deployment.yml
├── docs/
│   └── PROJECT-NOTES.md
├── .gitignore
└── README.md
```

## Security Notes

- Never commit passwords, API tokens, AWS access keys, private keys, or kubeconfig files.
- Keep Jenkins credentials in the Jenkins Credentials store.
- Store Kubernetes application secrets in Kubernetes Secrets.
- Hide AWS account IDs, private IP addresses, database endpoints, and other sensitive infrastructure details in screenshots before publishing them.

---

**Project repository:** [Products-Api](https://github.com/Vinayak202003/Products-Api)  
**Application source:** [01_products_api](https://github.com/Vinayak202003/01_products_api)
