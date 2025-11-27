# cloudformation-deep-dive

> *Friendly repo name:* cloudformation-deep-dive

---

## Project summary

This repository is a practical, in-depth, and user-friendly guide for *AWS CloudFormation*. It teaches you how to model, create, and maintain cloud infrastructure as code (IaC) using CloudFormation templates (YAML-first), plus best practices, step-by-step examples, diagrams, CI/CD integration, debugging, and advanced features such as nested stacks, macros, change sets, and drift detection.

This README is designed for devs, SREs, and engineers who want to move from manual console clicks to repeatable, versioned infrastructure deployments.

---

## Table of contents

1. Why CloudFormation?
2. Key concepts & building blocks
3. Files & repo layout
4. First CloudFormation template — step-by-step
5. Deploying stacks (CLI, Console, CI/CD)
6. Parameters, Mappings, Conditions, Outputs
7. Intrinsic functions (Fn::*) & Pseudo parameters
8. Change sets, updates, rollbacks & drift detection
9. Nested stacks, Modules & Macros
10. Security & best practices
11. Monitoring & troubleshooting
12. Example templates (simple web app + RDS)
13. Diagrams
14. Advanced patterns & CI/CD
15. FAQ & resources

---

## 1) Why CloudFormation?

* *Declarative IaC: Declare *what resources your architecture needs, not the steps to create them. CloudFormation manages creation order and dependencies.
* *Repeatability*: Recreate environments consistently (dev/stage/prod) from the same template.
* *Auditable & Versioned*: Store templates in Git; every change is tracked.
* *Integrations*: Works with AWS services (IAM, S3, Lambda, API Gateway, CodePipeline) and supports drift detection & change sets.

---

## 2) Key concepts & building blocks

* *Template*: YAML or JSON file describing resources.
* *Stack*: An instantiation of a template (a deployed environment).
* *Change set*: Preview of changes a stack update will make before executing it.
* *Nested stacks*: Break large templates into smaller, reusable templates.
* *Parameters*: Inputs you pass at stack creation time.
* *Outputs*: Values exported for other stacks or to show to users.
* *Resources*: The AWS services you create (EC2, S3, RDS, etc.).
* *Intrinsic functions*: Helpers like !Ref, !Sub, !GetAtt.

---

## 3) Files & repo layout


cloudformation-deep-dive/
├─ README.md                # this file
├─ templates/
│  ├─ vpc.yml
│  ├─ webapp.yml            # uses VPC, ASG, ELB, UserData
│  └─ rds.yml               # RDS database stack (nested)
├─ examples/
│  └─ deploy-scripts.sh
├─ ci/
│  └─ pipeline.yml          # example CodePipeline/CodeBuild config
└─ docs/
   └─ diagrams.md


---

## 4) First CloudFormation template — step-by-step (YAML)

*Goal:* create an S3 bucket and an IAM role. We'll build incrementally.

### Step 1 — Minimal skeleton

yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: "Minimal CFN template — S3 and role"
Resources: {}


### Step 2 — Add an S3 bucket

yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "my-demo-bucket-${AWS::AccountId}-${AWS::Region}"


### Step 3 — Add IAM role for an EC2 instance to read the bucket

yaml
  InstanceRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: [ec2.amazonaws.com]
            Action: sts:AssumeRole
      Path: /
      Policies:
        - PolicyName: S3ReadAccess
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action: [s3:GetObject, s3:ListBucket]
                Resource: '*'


> Save this as templates/simple-s3-role.yml and commit to your repo.

---

## 5) Deploying stacks

### 1. From the Console

* Go to CloudFormation → Create stack → With new resources (standard) → Upload template file or S3 URL → Fill Parameters → Create.

### 2. Using AWS CLI (recommended for automation)

bash
aws cloudformation deploy \
  --template-file templates/simple-s3-role.yml \
  --stack-name demo-s3-role \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides Key=Value


*Notes:*

* --capabilities CAPABILITY_NAMED_IAM is required when your template creates IAM roles/policies.
* Use aws cloudformation package before deploy when referencing local artifacts (Lambda code) to upload them to S3.

Example packaging for Lambda:

bash
aws cloudformation package --template-file template.yml --s3-bucket my-package-bucket --output-template-file packaged.yml
aws cloudformation deploy --template-file packaged.yml --stack-name my-stack --capabilities CAPABILITY_IAM


---

## 6) Parameters, Mappings, Conditions, Outputs

* *Parameters* gather inputs (e.g., InstanceType or DB password) and can have types, constraints, and default values.
* *Mappings* are static key/value tables (e.g., AMI per region).
* *Conditions* let you create resources only when certain parameter values meet criteria.
* *Outputs* return values after stack creation; you can Export them for other stacks.

Example parameter snippet:

yaml
Parameters:
  InstanceType:
    Type: String
    Default: t3.micro
    AllowedValues: [t3.micro, t3.small, t3.medium]
    Description: EC2 instance type for web servers


Example output:

yaml
Outputs:
  WebsiteURL:
    Description: URL of the web load balancer
    Value: !Sub "http://${ALB.DNSName}"
    Export:
      Name: WebApp-ALB-DNS


---

## 7) Intrinsic functions & pseudo parameters (cheat-sheet)

* !Ref — returns a parameter value or a resource logical ID (or ARN for some resources).
* !GetAtt — get an attribute from a resource (e.g., MyBucket.Arn).
* !Sub — string substitution with ${} variables.
* !Join, !Split, !ImportValue, !If, !FindInMap.
* Pseudo-parameters: AWS::Region, AWS::AccountId, AWS::StackName.

Example: !GetAtt MyInstance.PublicIp

---

## 8) Change sets, updates, rollbacks & drift detection

* *Change set*: Always create a change set before applying stack updates (aws cloudformation create-change-set). Review planned changes to avoid unintended replacements (which can cause downtime).
* *Rollback*: by default, CloudFormation rolls back on failed creates/updates. You can disable rollback in special cases but be cautious.
* *Drift detection*: run drift detection (detect-stack-drift) to find out-of-band changes done via the Console or other tools.

CLI example to create and execute a change set:

bash
aws cloudformation create-change-set --stack-name my-stack --change-set-name cs-001 --template-body file://templates/webapp.yml --capabilities CAPABILITY_NAMED_IAM
aws cloudformation describe-change-set --stack-name my-stack --change-set-name cs-001
aws cloudformation execute-change-set --change-set-name cs-001 --stack-name my-stack


---

## 9) Nested stacks, Modules & Macros

* *Nested stacks*: use AWS::CloudFormation::Stack to include other templates (great to split VPC, networking, security, and app layers).
* *Modules* (CloudFormation modules) are reusable building blocks published within your org or the CloudFormation registry.
* *Macros*: transform templates with custom logic (e.g., implement shorthand syntax that expands into multiple resources).

---

## 10) Security & best practices

* Keep templates in Git, use least-privilege IAM roles for Automation and CI.
* Avoid hardcoding secrets — use SSM Parameter Store, Secrets Manager, or NoEcho parameters.
* Use Change sets and drift detection regularly.
* Tag all resources with Environment, Project, and Owner.
* Use DeletionPolicy: Retain for critical resources (RDS, S3) where accidental deletion would be catastrophic.

Example DeletionPolicy:

yaml
  MyDatabase:
    Type: AWS::RDS::DBInstance
    DeletionPolicy: Retain
    Properties: { ... }


---

## 11) Monitoring & troubleshooting

* CloudFormation stack events show progress and failures in Console and aws cloudformation describe-stack-events.
* Common failure causes: IAM permission errors, service limits, invalid references, circular dependencies.
* Use aws cloudformation validate-template --template-body file://templates/webapp.yml to catch basic syntax errors.

---

## 12) Example template: simple web app (high-level)

This repo contains templates/webapp.yml that:

* Creates a VPC, public subnets, NAT, route table
* Launches an Auto Scaling Group of EC2 instances with UserData to pull application code from S3/Git
* Creates an Application Load Balancer
* Optionally creates an RDS instance (in a nested stack) and security groups

> See templates/webapp.yml in this repo for the full working example.

---

## 13) Diagrams

### ASCII diagram


Git/GitHub (templates + pipeline)
        |
        v
  CodePipeline / CI
        |
        v
  CloudFormation (Stack)
   /    |    \
  VPC  ALB   RDS
  |     |     |
EC2 ASG  S3   DB


### Mermaid diagram

mermaid
flowchart LR
  A[Git Repository] --> B[CI Pipeline]
  B --> C[CloudFormation Stack]
  C --> D[VPC]
  C --> E[ALB]
  C --> F[RDS/Nested Stack]
  E --> G[EC2 AutoScaling]
  G --> H[S3 (artifacts)]


---

## 14) Advanced patterns & CI/CD

* *GitOps*: Use a pipeline that validates templates, runs cfn-lint, cfn-nag, creates change sets, and executes them on approval.
* *Blue/Green*: Use nested stacks or separate stacks for the old and new environment and switch ALB targets.
* *Immutable infra*: Deploy new Auto Scaling Group with new launch configuration and shift traffic.

Example CI steps:

1. cfn-lint & cfn_nag static checks
2. aws cloudformation package (if needed)
3. aws cloudformation create-change-set
4. human approval (optional)
5. aws cloudformation execute-change-set

---

## 15) FAQ & resources

* *Q: How do I store secrets?* — Use Secrets Manager or SSM Parameter Store and reference them in UserData or Lambda at runtime.
* *Q: Can CFN create cross-account resources?* — Use StackSets or cross-account roles.

Helpful links (official):

* CloudFormation User Guide
* cfn-lint & cfn_nag
* AWS CloudFormation Registry & Modules

---

## License

MIT — adapt, reuse, and improve.

---

If you want, I can also:

* commit a fully working templates/webapp.yml (production-ready example),
* generate an example ci/pipeline.yml for GitHub Actions or AWS CodePipeline,
* produce a scripts/deploy.sh to create change sets and execute them automatically.

Tell me which one you want and I’ll add it into the repository.
