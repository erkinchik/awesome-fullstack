> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 AWS]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# AWS Deployment Basics

## Deployment options on AWS
- EC2 + manual deploy (SSH, git pull, restart service).
- EC2 + CI/CD pipeline (GitHub Actions/GitLab/Jenkins).
- ECS/EKS for containers.
- Lambda for serverless workloads.

## Minimal deploy flow to EC2
1. Build artifact (`npm run build`, `mvn package`, etc.).
2. Copy artifact to server (`scp`/artifact registry).
3. Restart app process (`systemctl`, `pm2`, Docker).
4. Validate health endpoint.

## Useful commands
```bash
# SSH into server
ssh -i ~/.ssh/my-key.pem ec2-user@<public-ip>

# Copy build to server
scp -i ~/.ssh/my-key.pem ./app.tar.gz ec2-user@<public-ip>:/tmp

# Systemd restart example (on server)
sudo systemctl restart my-app
sudo systemctl status my-app

# Check logs
sudo journalctl -u my-app -f
```

## Deployment strategies for interviews
- `Rolling`: update instances step by step.
- `Blue/Green`: switch traffic between two environments.
- `Canary`: release to small % first.

## What to mention in interview
- Health checks before switching traffic.
- Rollback plan (previous artifact/AMI).
- Infrastructure as code (CDK/Terraform/CloudFormation).
