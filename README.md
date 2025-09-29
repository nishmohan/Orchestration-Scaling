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

