# Sample MERN with Microservices



For `helloService`, create `.env` file with the content:
```bash
PORT=3001
```

For `profileService`, create `.env` file with the content:
```bash
PORT=3002
MONGO_URL="specifyYourMongoURLHereWithDatabaseNameInTheEnd"
```

Finally install packages in both the services by running the command `npm install`.

<br/>
For frontend, you have to install and start the frontend server:

```bash
cd frontend
npm install
npm start
```

Note: This will run the frontend in the development server. To run in production, build the application by running the command `npm run build`

```
Dev → GitHub Fork → CodeCommit (mirror/primary)
         │                 │
         └───── PRs & Jenkins Webhooks ─────► Jenkins (on EC2)
                                │
                     Build Docker images
                                │
                               ECR
                                │
           ┌─────────── EC2/ASG (Backend) ───────────┐
           │                 │                        │
       ALB/ELB         CloudWatch Logs/Alarms     Route 53
           │                                         │
           └────────── Frontend on EC2 ──────────────┘
                                │
                           (Optionally)
                                ▼
                              EKS
                           (Helm deploy)
```

## Prerequisites

AWS Account with programmatic access (Access Key & Secret) having permissions for: EC2, ECR, IAM, VPC, ELB/ALB, ASG, CloudWatch, CloudWatch Logs, EKS, CloudFormation (for eksctl), Lambda, S3, SNS, SES, Route 53.

Local tooling

Docker ≥ 24

AWS CLI v2 (aws configure)

Python 3.10+ with boto3, botocore, click (CLI helper)

kubectl, eksctl, and Helm (for EKS)

Git

### Jenkins server (EC2) with required plugins:

Git, GitHub, AWS Credentials, Pipeline, CloudWatch Logs (optional), Docker, Docker Pipeline, Amazon ECR, Generic Webhook Trigger (optional), Slack/MS Teams/Telegram notifier (choose one)

IAM roles for:

### Jenkins EC2: push to ECR + read CodeCommit (or use HTTPS creds)

EC2 instances (backend/frontend): pull from ECR, push logs to CloudWatch

### EKS nodegroup: pull from ECR

Lambda backup function: RDS/DB read access (if applicable) + S3 put


```
.
├─ app/
│  ├─ frontend/            # React app (+ Dockerfile)
│  └─ backend/             # Node/Express services (+ Dockerfile, .env.sample)
├─ ci/
│  ├─ Jenkinsfile          # CI pipeline for build & push to ECR
│  └─ codecommit-webhook.md
├─ infra/
│  ├─ boto3/
│  │  ├─ vpc.py            # VPC, subnets, route tables, IGW/NAT
│  │  ├─ security_groups.py
│  │  ├─ asg_backend.py    # Launch template + ASG for backend
│  │  ├─ alb.py            # Application Load Balancer setup
│  │  ├─ ec2_frontend.py   # Frontend EC2 deploy (UGly simple)
│  │  ├─ lambda_backup.py  # Lambda that backs up DB to S3
│  │  ├─ sns_chatops.py    # SNS topics + subscriptions (webhook bridge)
│  │  └─ cli.py            # Click-based CLI orchestrator
│  └─ iam_policies/        # JSONs for instance roles, lambda role
├─ k8s/
│  ├─ charts/
│  │  └─ mern/             # Helm chart (values.yaml, templates/…)
│  └─ README.md
├─ monitoring/
│  ├─ cloudwatch-alarms.json
│  ├─ log-group-setup.md
│  └─ dashboards/
├─ ops/
│  ├─ route53.md
│  ├─ ses-setup.md
│  └─ backup-restore.md
├─ scripts/
│  ├─ docker_build_push.sh
│  ├─ ecr_login.sh
│  ├─ sync_upstream.sh     # keeps fork in sync
│  └─ seed_data.sh
├─ .env.example
├─ README.md
└─ LICENSE
```

# 1) Set Up AWS Environment
```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip && sudo ./aws/install
aws --version
aws configure

python3 -m venv .venv && source .venv/bin/activate
pip install boto3 botocore click
```

# 2)Prepare & Containerize MERN App
```
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
ENV NODE_ENV=production
EXPOSE 3001
CMD ["node", "server.js"]

```
app/frontend/Dockerfile

```
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80

docker build -t $ECR_BACKEND_REPO:latest app/backend
docker build -t $ECR_FRONTEND_REPO:latest app/frontend

```
# 3) Code Commit on GIT

```
git remote add codecommit https://git-codecommit.<region>.amazonaws.com/v1/repos/<repo-name>
git push codecommit main

```
# 4) Continuous Integration with Jenkins

```
pipeline {
  agent any
  environment {
    AWS_REGION = credentials('aws-region')         // or hardcode "ap-south-1"
    ECR_BACKEND = credentials('ecr-backend-uri')   // e.g., 123.dkr.ecr.ap-south-1.amazonaws.com/backend
    ECR_FRONTEND = credentials('ecr-frontend-uri')
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Login ECR') {
      steps {
        sh '''
          aws ecr get-login-password --region $AWS_REGION | \
          docker login --username AWS --password-stdin $(echo $ECR_BACKEND | awk -F/ '{print $1}')
        '''
      }
    }
    stage('Build Images') {
      steps {
        sh '''
          docker build -t $ECR_BACKEND:latest app/backend
          docker build -t $ECR_FRONTEND:latest app/frontend
        '''
      }
    }
    stage('Push Images') {
      steps {
        sh '''
          docker push $ECR_BACKEND:latest
          docker push $ECR_FRONTEND:latest
        '''
      }
    }
  }
  post {
    success { echo 'Build & push successful' }
    failure { echo 'Build failed' }
  }
}

```
# 5) Infrastructure as Code with Boto3
Use the scripts under infra/boto3/ to create:

VPC (public/private subnets), IGW, NAT

Security Groups

ALB/Target Groups/Listeners

Launch Template + ASG for backend

EC2 for frontend

IAM Roles/Instance Profiles

SNS topics (ChatOps)

Lambda (DB backup)

```
# Create VPC & subnets
python3 infra/boto3/cli.py vpc create

# Security groups
python3 infra/boto3/cli.py sg create

# ALB and TGs
python3 infra/boto3/cli.py alb create

```
# 6) Deploy Backend on EC2 (ASG + ELB)

Launch Template User Data pulls backend image from ECR and runs container (e.g., via systemd or docker run).
ASG attaches instances to ALB Target Group.

# 7) Deploy Frontend on EC2
Use a simple EC2 with Nginx pulling the frontend ECR image (or install Nginx and copy static build).
Optionally front with ALB and attach a Route 53 record

# 8) Kubernetes (EKS) Deployment
```
eksctl create cluster -f k8s/eksctl-cluster.yaml
helm upgrade --install mern k8s/charts/mern -n mern --create-namespace -f k8s/charts/mern/values.yaml

```
# 9) Monitoring & Logging

CloudWatch Logs: create log groups for backend/frontend; ship logs (Docker logging driver or CloudWatch Agent).
Alarms: CPUUtilization, 5XX on ALB, TargetResponseTime etc. See monitoring/cloudwatch-alarms.json.

