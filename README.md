# Full-Stack Application Deployment on AWS ECS Fargate

Serverless container deployment of a full-stack application using AWS ECS Fargate. Eliminates server management overhead by running containers directly on AWS-managed infrastructure with automatic scaling and high availability.

---

## 🛠️ Tech Stack

- **AWS ECS Fargate** — serverless container orchestration
- **AWS ECR** — private Docker image registry
- **Docker** — application containerization
- **AWS VPC** — network isolation and security
- **AWS IAM** — least-privilege access control

---

## 🏗️ Architecture

```
Internet → ALB (Load Balancer) → ECS Fargate Tasks → RDS / DynamoDB
                                        ↑
                                   ECR (Docker Images)
```

---

## 📁 Project Structure

```
AWS-ECS/
├── Dockerfile              # Container image definition
├── taskdef.json            # ECS Task Definition
├── appspec.yml             # Deployment configuration
└── app/                    # Application source code
```

---

## ☁️ AWS Resources Used

| Resource | Purpose |
|---|---|
| `ECS Cluster` | Logical grouping of Fargate tasks |
| `ECS Task Definition` | Container spec: image, CPU, memory, env vars |
| `ECS Service` | Maintains desired task count, handles rolling updates |
| `ECR Repository` | Stores versioned Docker images |
| `ALB` | Distributes traffic across running tasks |
| `IAM Role` | Task execution permissions (least-privilege) |
| `VPC / Security Groups` | Network isolation |

---

## 🚀 Deployment Steps

### 1. Build and Push Docker Image to ECR

```bash
# Authenticate Docker to ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account>.dkr.ecr.us-east-1.amazonaws.com

# Build image
docker build -t my-app .

# Tag and push
docker tag my-app:latest <account>.dkr.ecr.us-east-1.amazonaws.com/my-app:latest
docker push <account>.dkr.ecr.us-east-1.amazonaws.com/my-app:latest
```

### 2. Register Task Definition

```bash
aws ecs register-task-definition --cli-input-json file://taskdef.json
```

### 3. Deploy ECS Service

```bash
aws ecs update-service --cluster my-cluster --service my-service --force-new-deployment
```

---

## 💡 Key Concepts Demonstrated

- **Serverless containers** — no EC2 instances to manage, AWS handles the underlying infrastructure
- **Task definitions** — declarative container configuration including resource limits and environment variables
- **Rolling deployments** — ECS replaces tasks gradually with zero downtime
- **IAM least-privilege** — task execution role scoped to only required AWS services
- **ECR integration** — private image registry with automated image scanning

---

## 🔗 Related Projects

- [docker-aws-ecr-pipeline](https://github.com/tahoorshah/docker-aws-ecr-pipeline) — Docker image pipeline with ECR
- [Kubernetes_Multi-Tier-Application](https://github.com/tahoorshah/Kubernetes_Multi-Tier-Application) — Multi-tier K8s deployment

---

## 📝 Author

**Syed Tahoor Ali Shah**
- GitHub: [@tahoorshah](https://github.com/tahoorshah)
- Medium: [@tahoorshah](https://medium.com/@tahoorshah)
- LinkedIn: [syedtahooralishah](https://linkedin.com/in/syedtahooralishah)
