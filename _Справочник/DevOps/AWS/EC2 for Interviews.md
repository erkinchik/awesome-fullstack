> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 AWS]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# EC2 for Interviews

## EC2 basics
- Launch instance from AMI.
- Choose instance type (`t3.micro`, `t3.medium`, etc.).
- Attach security group (inbound/outbound rules).
- Use key pair for SSH.

## Important components
- `AMI`: VM template.
- `Security Group`: virtual firewall attached to the instance's network interface (ENI).
- `EBS`: persistent disk.
- `User Data`: boot-time init script.
- `Elastic IP`: static public IP.

## Common AWS CLI commands
```bash
# List EC2 instances
aws ec2 describe-instances

# Start/stop an instance
aws ec2 start-instances --instance-ids i-1234567890abcdef0
aws ec2 stop-instances --instance-ids i-1234567890abcdef0

# Check security groups
aws ec2 describe-security-groups

# Check attached volumes
aws ec2 describe-volumes
```

## Interview pitfalls
- Opening SSH (`22`) to `0.0.0.0/0` in production.
- Storing AWS access keys directly in app config.
- No health checks or no CloudWatch alarms.
