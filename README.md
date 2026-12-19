# Employee Leave Management App: AWS, Terraform & CI/CD

**A full-stack leave-request app (employees request, managers approve, admins manage teams), shipped to AWS with Terraform-managed infrastructure, security-scanned image builds and one-click deployments.**

[![CI](https://github.com/samiselim/employee-leave-app-aws-terraform-cicd/actions/workflows/ci.yml/badge.svg)](https://github.com/samiselim/employee-leave-app-aws-terraform-cicd/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

```mermaid
flowchart LR
    user([Users]) -->|"app domain<br/>(Route 53 A-record)"| ec2

    subgraph AWS["AWS (Terraform: infra/)"]
        subgraph VPC["VPC (public subnets, 2 AZs)"]
            ec2["EC2 (Amazon Linux 2023)<br/>Docker Compose:<br/>nginx + React SPA → Express API"]
            rds[("RDS PostgreSQL 15<br/>not publicly accessible<br/>SG: EC2 only")]
        end
        ecr[(ECR: backend / frontend)]
        sm[Secrets Manager<br/>DB credentials]
    end

    ec2 -->|Sequelize| rds
    sm -.-> rds
    ecr -->|docker compose pull| ec2

    subgraph GHA[GitHub Actions]
        infra[infra.yml<br/>plan / apply / destroy] 
        build[build.yml<br/>build → Trivy → push]
        deploy[deploy.yml<br/>SCP + SSH]
        sonar[sonarqube.yml<br/>SonarCloud]
    end
    infra --> AWS
    build --> ecr
    deploy --> ec2
```

![API demo: register, log in, request leave](docs/demo.gif)

<!-- TODO(sami): record docs/ui.gif (≤20 s): employee submits a leave request → manager approves it in the dashboard. Use the local stack below. -->

## Problem

Many small companies still track leave in spreadsheets and email threads: requests get lost, balances drift, and managers can't see who's off. This app gives each role a clear workflow, and the delivery setup around it shows how to run such an app on AWS reliably and cheaply.

## Architecture

Full diagram: [`architecture.png`](architecture.png)

| Layer | Implementation |
|---|---|
| Frontend | React (Vite) SPA served by nginx, which proxies `/api` to the backend |
| Backend | Node.js / Express, JWT auth, role checks (`employee`, `manager`, `admin`), Joi validation, Sequelize ORM |
| Database | PostgreSQL: **RDS** (no public endpoint; port 5432 open only to the EC2 security group), a container locally |
| Compute | One EC2 instance running both containers with Docker Compose (bootstrapped by `infra/user_data.sh`) |
| Networking | VPC with public subnets in two AZs (`terraform-aws-modules/vpc`, no NAT gateway), security groups, a Route 53 A-record |
| Environments | `dev` / `prod` via `infra/environments/*.tfvars` + separate S3 state backends (`backend_dev.hcl`, `backend_prod.hcl`); prod turns on RDS Multi-AZ |

## Tech stack

React · Vite · nginx · Node.js · Express · JWT · Sequelize · PostgreSQL · Docker / Docker Compose · Terraform (AWS VPC, EC2, RDS, ECR, Route 53, Secrets Manager modules) · GitHub Actions · Trivy · SonarCloud

## How it works

1. **Infra** (`infra.yml`, manual): choose `dev`/`prod` and `plan`/`apply`/`destroy`. Terraform builds the VPC, ECR repositories, RDS (credentials read from Secrets Manager), the EC2 host and the DNS record.
2. **Build** (`build.yml`, manual): builds the chosen images with Buildx, tags them with the short commit SHA, and **fails if Trivy finds a CRITICAL vulnerability**. Only then are the images pushed to ECR.
3. **Deploy** (`deploy.yml`, manual): copies `docker-compose.yml` to the host over SCP, then over SSH logs in to ECR, runs `docker compose pull` and restarts the containers.
4. **Quality** (`sonarqube.yml`): SonarCloud analysis on every pull request.
5. **CI** (`ci.yml`, every push): `terraform fmt`/`validate` plus an end-to-end smoke test that builds both images, starts the stack, registers a user, logs in and submits a leave request.

## Quickstart (local, verified)

```bash
git clone https://github.com/samiselim/employee-leave-app-aws-terraform-cicd && cd employee-leave-app-aws-terraform-cicd
docker compose -f docker-compose.local.yml up --build
```

- App: http://localhost:8080 · API: http://localhost:8000 (health: `/health`)
- Try the approval flow: sign up a **manager**, an **employee** and an **admin** → as admin, open **Admin Dashboard** and assign the employee to the manager → as employee, submit a request → as manager, approve it.
- Note: usernames must contain a first and last name.

**Deploy to AWS** (needs your own account; untested in this refresh):

```bash
cd infra
terraform init -backend-config=backend_dev.hcl
terraform apply -var-file=environments/dev.tfvars
```

Then add the repository secrets used by the workflows (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_ACCOUNT_ID`, `EC2_IP`, `SSH_PRIVATE_KEY`, `SONAR_TOKEN`) and run **build** → **deploy**. Create a `db-credentials` secret in Secrets Manager first, and an `.env` file (DB_* and `JWT_SECRET`) in `/home/ec2-user/app` on the host.

## Engineering decisions

- **Single EC2 + Docker Compose instead of ALB/ECS:** the history shows the ALB module was deliberately removed. For an internal tool with modest traffic, one instance behind DNS is much cheaper and simpler to run, while RDS still keeps the data durable.
- **Managed database, locked down by security group:** PostgreSQL runs on RDS (Multi-AZ in prod) with no public endpoint, and only the app's security group can reach it. Skipping private subnets avoids NAT gateway costs.
- **Secrets out of code:** DB credentials come from AWS Secrets Manager (infra) and a host-side `.env` (runtime). Images and Terraform never contain them.
- **Fail-fast image security:** Trivy blocks any image with CRITICAL CVEs before it reaches ECR.
- **Separate state per environment:** dev and prod can't overwrite each other's Terraform state.

## What I'd improve next

- Switch the workflows from static AWS keys to GitHub OIDC, and restrict SSH (currently open to `0.0.0.0/0` for the deploy runner) with SSM Session Manager instead.
- Move RDS into private subnets once the budget allows a NAT gateway / VPC endpoints.
- Add a health check + automatic rollback to the deploy step, and run HTTPS (ACM + ALB, or Caddy/Let's Encrypt on the host).
- Use migrations instead of `sequelize.sync({ alter: true })` at startup.
- Add unit/API tests for the leave-balance logic.

---

<sub>Originally built as my mid-term project in the Digilians DevOps program.</sub>

## License

[MIT](LICENSE)
