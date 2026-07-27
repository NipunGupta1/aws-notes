# Containers: ECS, ECR, EKS & Fargate

## Overview
Container orchestration on AWS. ECS is AWS-native and simpler; EKS is managed Kubernetes for teams that need K8s portability. Fargate is the serverless compute layer for both — no EC2 to manage.

## Diagram

```mermaid
flowchart TB
    Dev[Developer] -->|docker push| ECR[(ECR Registry)]
    subgraph Cluster["ECS Cluster (Fargate)"]
        Service[ECS Service]
        Task1[Task: app container]
        Task2[Task: app container]
        Service --> Task1
        Service --> Task2
    end
    ECR -->|pull image| Task1
    ECR -->|pull image| Task2
    ALB[Application Load Balancer] --> Service
    Task1 --> Secrets[Secrets Manager]
    CW[CloudWatch Logs] --- Task1
    CW --- Task2
```

## Key Concepts

### ECR
- Private Docker registry, integrates with IAM for auth (`aws ecr get-login-password`)
- Image scanning (basic via Clair, or enhanced via Inspector) — critical for supply-chain security
- Lifecycle policies to expire old images

### ECS (Elastic Container Service)
- **Cluster**: logical grouping of tasks/services
- **Task Definition**: JSON blueprint (image, CPU/memory, env vars, IAM task role, networking mode)
- **Task**: running instance of a task definition
- **Service**: keeps N tasks running, integrates with ALB target groups, handles rolling deployments
- **Launch types**: Fargate (serverless, pay per task) vs EC2 (you manage the underlying instances, cheaper at scale)
- **awsvpc networking mode**: each task gets its own ENI + security group (required for Fargate)

### EKS (Elastic Kubernetes Service)
- Managed Kubernetes control plane; you manage node groups (EC2) or use Fargate profiles
- **IRSA (IAM Roles for Service Accounts)**: map a K8s ServiceAccount to an IAM role — avoids giving pods node-wide permissions
- Use `eksctl` or Terraform's `aws_eks_cluster` to provision
- Networking: uses the VPC CNI plugin — pods get real VPC IPs (can exhaust subnet IPs at scale, plan CIDR carefully)

## Example: ECS Task Definition (Fargate)

```json
{
  "family": "app-task",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::123456789012:role/appTaskRole",
  "containerDefinitions": [
    {
      "name": "app",
      "image": "123456789012.dkr.ecr.ap-south-1.amazonaws.com/app:latest",
      "portMappings": [{ "containerPort": 8080, "protocol": "tcp" }],
      "secrets": [
        { "name": "DB_PASSWORD", "valueFrom": "arn:aws:secretsmanager:...:db-password" }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/app-task",
          "awslogs-region": "ap-south-1",
          "awslogs-stream-prefix": "app"
        }
      }
    }
  ]
}
```

## Common Pitfalls
- Confusing **execution role** (pulls image, writes logs) with **task role** (app's runtime AWS permissions) — mixing these up over-grants access
- Not setting resource limits → noisy-neighbor issues on EC2 launch type
- EKS: giving every pod the node's IAM role instead of IRSA — a major lateral-movement risk in K8s security reviews
- Forgetting `awsvpc` mode security groups are per-task, not per-instance

## Interview/Cert Notes
- ECS vs EKS vs Fargate vs Lambda is a very common "which compute service fits this scenario" SAA question
- DevOps Pro exam: blue/green deployments via CodeDeploy + ECS
- Security Specialty: IRSA and container image scanning show up in container-security scenarios
