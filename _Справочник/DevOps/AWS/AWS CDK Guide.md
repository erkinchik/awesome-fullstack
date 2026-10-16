> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 AWS]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# AWS CDK Guide

## What CDK is
AWS CDK lets you define infrastructure in code (TypeScript/Python/Java/C#), then synthesize to CloudFormation.

## Core concepts
- `App`: root of CDK project.
- `Stack`: deployment unit.
- `Construct`: reusable cloud component.

## Typical workflow
```bash
# Install CDK globally (Node.js)
npm install -g aws-cdk

# Create new project
cdk init app --language typescript

# Synthesize CloudFormation template
cdk synth

# Deploy stack
cdk deploy

# Show differences before deploy
cdk diff

# Destroy stack
cdk destroy
```

## Minimal interview example
- Stack creates:
  - VPC
  - Security Group
  - EC2 instance
  - IAM role for instance
- Explain that CDK generates CloudFormation and keeps infra reproducible.

## What interviewers often ask
- Why CDK over raw CloudFormation?
  - Higher-level abstractions, reusable constructs, normal programming language.
- How to manage environments?
  - Separate stacks/accounts/regions, context variables, parameterized configs.
