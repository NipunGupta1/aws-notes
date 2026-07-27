# CI/CD: CodePipeline, CodeBuild & CodeDeploy

## Overview
AWS-native CI/CD toolchain. Directly relevant to your DevSecOps focus — this is where security gates (SAST/DAST/dependency scanning, like your PR Risk Gate project) get wired into the deployment pipeline.

## Diagram

```mermaid
flowchart LR
    Git[GitHub/CodeCommit] -->|push| Pipeline[CodePipeline]
    Pipeline --> Source[Source Stage]
    Source --> Build[CodeBuild: build + test + scan]
    Build -->|Semgrep/Trivy/Gitleaks| Gate{Security Gate}
    Gate -->|fail| Stop[Pipeline Halted]
    Gate -->|pass| Deploy[CodeDeploy]
    Deploy -->|Blue/Green| Prod[Production - ECS/EC2/Lambda]
    Deploy -.rollback on alarm.-> CW[CloudWatch Alarm]
```

## Key Concepts

### CodePipeline
- Orchestrates stages: Source → Build → Test → Deploy, each stage can have multiple parallel actions
- Integrates with third-party sources (GitHub) and tools (Jenkins, Semgrep via custom actions)
- **Manual approval actions**: gate production deploys behind human sign-off

### CodeBuild
- Fully managed build service — runs in ephemeral containers, defined via `buildspec.yml`
- Where security scanning tools typically run (SAST like Semgrep, dependency/secret scanning like Trivy/Gitleaks, container scanning) — this maps directly to your PR Risk Gate architecture, just AWS-native instead of GitHub Actions
- Caching (S3 or local) speeds up repeated builds

### CodeDeploy
- Automates deployment to EC2/on-prem, ECS, or Lambda
- **Deployment strategies**:
  - In-place (EC2): rolling update on existing instances
  - Blue/Green (EC2/ECS): new environment stood up, traffic shifted, old environment terminated after validation — zero downtime, easy rollback
  - Lambda: Canary (shift X% traffic, wait, shift rest) or Linear (shift in increments) traffic shifting via aliases
- **CloudWatch Alarms integration**: automatic rollback if error rate/latency spikes post-deploy

## Example: buildspec.yml with security gate + CodeDeploy AppSpec

```yaml
# buildspec.yml
version: 0.2
phases:
  install:
    commands:
      - pip install semgrep
      - curl -sfL https://raw.githubusercontent.com/gitleaks/gitleaks/master/install.sh | sh
  build:
    commands:
      - semgrep --config=auto --error --json -o semgrep-results.json .
      - ./gitleaks detect --source . --exit-code 1
      - docker build -t app:$CODEBUILD_RESOLVED_SOURCE_VERSION .
      - trivy image --exit-code 1 --severity CRITICAL,HIGH app:$CODEBUILD_RESOLVED_SOURCE_VERSION
  post_build:
    commands:
      - echo "Security gates passed, pushing image"
      - docker push $ECR_REPO:$CODEBUILD_RESOLVED_SOURCE_VERSION
artifacts:
  files:
    - appspec.yml
    - taskdef.json
```

```yaml
# appspec.yml — ECS Blue/Green
version: 0.0
Resources:
  - TargetService:
      Type: AWS::ECS::Service
      Properties:
        TaskDefinition: <TASK_DEFINITION>
        LoadBalancerInfo:
          ContainerName: "app"
          ContainerPort: 8080
Hooks:
  - BeforeAllowTraffic: "arn:aws:lambda:...:preTrafficValidation"
```

## Common Pitfalls
- Failing to fail the build on security scan findings (running the scan but not gating on its exit code — a very common half-implementation)
- No automated rollback configured — a bad deploy sits in production until someone notices manually
- All-in-place deployments in production with no blue/green option → downtime and hard rollback for any bad release
- Storing scan result artifacts nowhere — no audit trail for compliance

## Interview/Cert Notes
- DevOps Pro exam tests Blue/Green vs Canary vs Linear deployment strategy selection heavily
- This whole cluster is a great place to discuss your PR Risk Gate project in interviews, but framed as "here's the AWS-native equivalent" shows platform breadth
