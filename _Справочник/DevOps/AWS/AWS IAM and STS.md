> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 AWS]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# AWS IAM and STS

## IAM fundamentals
- `User`: long-term identity (mostly for humans).
- `Role`: assumed identity with temporary credentials.
- `Policy`: JSON permissions document.
- `Group`: collection of users with shared policies.

## Best practices
- Prefer IAM roles for workloads (EC2/ECS/Lambda).
- Grant least privilege.
- Avoid root account usage.
- Enable MFA for privileged access.

## STS (Security Token Service)
STS issues temporary credentials.

Common use cases:
- Cross-account access.
- Federated access from external identity provider.
- AssumeRole from CI/CD pipeline.

## Common CLI examples
```bash
# Check current caller identity
aws sts get-caller-identity

# Assume role
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/DeployRole \
  --role-session-name interview-session
```

## Interview answers to prepare
- Difference between user and role.
- Why temporary credentials are safer.
- How to design least-privilege policy.
