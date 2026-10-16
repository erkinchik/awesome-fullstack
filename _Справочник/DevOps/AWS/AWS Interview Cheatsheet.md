> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 AWS]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# AWS Interview Cheatsheet

## Core services to explain clearly
- `EC2`: virtual servers.
- `EBS`: block storage for EC2.
- `S3`: object storage.
- `RDS`: managed relational DB.
- `VPC`: private network in AWS.
- `IAM`: users, roles, policies.
- `CloudWatch`: logs and metrics.
- `ALB`: load balancer for HTTP/HTTPS.
- `Auto Scaling`: dynamic capacity.
- `Route 53`: DNS.
- `Cognito`: user authentication/authorization.

## Typical interview architecture (web app)
1. Route 53 points domain to ALB.
2. ALB routes traffic to EC2 Auto Scaling Group.
3. App on EC2 reads secrets from SSM/Secrets Manager.
4. Data in RDS and static assets in S3.
5. Monitoring via CloudWatch logs/alarms.

## High-value interview points
- Explain `security groups` vs `network ACL`.
- Explain `role-based access` instead of static keys.
- Explain `blue/green` or `rolling` deploy strategy.
- Explain cost controls: right-sizing, autoscaling, spot where valid.

## Fast Q&A
- Why IAM roles over access keys on EC2?
  - Temporary credentials, no hardcoded secrets.
- Difference between scale up and scale out?
  - Bigger instance vs more instances.
- What is stateless app design in AWS?
  - Session/data externalized to Redis/DB/S3.
