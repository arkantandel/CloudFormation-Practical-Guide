# CloudFormation Hands‑On Project

> **Practical, step-by-step guide** to creating, deploying, updating and managing AWS CloudFormation stacks — with ready-to-use templates, diagrams (Mermaid), best practices and author info.

---

## 🚀 Project Overview

**What this repo contains**

* Hands-on CloudFormation templates (YAML) for common infra patterns.
* Step‑by‑step instructions to validate, package, deploy, update and delete stacks.
* Mermaid diagrams showing architecture and deployment flow.
* Tips for parameters, mappings, conditions, outputs, nested stacks and IAM.
* A clean folder structure and a sample `template.yaml` you can copy.

**Who this is for**: Developers, DevOps engineers, and learners who want a practical CloudFormation project to study, fork, and run.

---

## ⭐ Key Features

* Copy‑ready example templates (VPC + EC2 + S3 sample)
* Clear CLI commands (AWS CLI) for local workflows
* Validation and packaging steps for assets (S3, Lambda code)
* Explanations of capabilities/permissions required
* Best practices: change sets, drift detection, parameter files

---

## 📁 Recommended Repo Structure

```
├─ README.md
├─ templates/
│  ├─ vpc-ec2-s3.yaml
│  ├─ lambda-s3.yaml
│  └─ nested/    # optional nested stacks
├─ params/
│  └─ sample-params.json
├─ scripts/
│  ├─ deploy.sh
│  └─ delete.sh
└─ docs/
   └─ diagrams.md
```

---

## 🔧 Prerequisites

1. AWS account with permissions to create resources (IAM, EC2, VPC, S3). Use a least-privilege role where possible.
2. AWS CLI installed and configured (`aws configure`).
3. (Optional) `jq` for JSON param handling.
4. A shell (bash) environment for the commands below.

---

## 🧭 Architecture Diagram (Mermaid)

```mermaid
flowchart TB
  subgraph VPC
    A[Public Subnet] --> EC2[EC2 Instance]
    B[Private Subnet] --> App[Private App]
  end
  S3[S3 Bucket]
  EC2 -->|Reads/Writes| S3
  Internet[Internet Gateway] --> A
  R[Route Table] --> Internet
```

*This simple diagram shows a VPC with a public subnet hosting an EC2 instance that interacts with an S3 bucket.*

---

## 🧾 Sample CloudFormation Template (vpc-ec2-s3.yaml)

> Copy the block below into `templates/vpc-ec2-s3.yaml` and adjust parameters as needed.

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Simple VPC + EC2 + S3 example for hands-on learning
Parameters:
  KeyName:
    Description: Name of an existing EC2 KeyPair to enable SSH access
    Type: AWS::EC2::KeyPair::KeyName
    ConstraintDescription: must be the name of an existing EC2 KeyPair.

Resources:
  ExampleVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-vpc"

  PublicSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref ExampleVPC
      CidrBlock: 10.0.1.0/24
      MapPublicIpOnLaunch: true

  InternetGateway:
    Type: AWS::EC2::InternetGateway

  AttachGateway:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref ExampleVPC
      InternetGatewayId: !Ref InternetGateway

  ExampleInstance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: t3.micro
      KeyName: !Ref KeyName
      ImageId: ami-0c94855ba95c71c99 # replace with region-specific AMI
      SubnetId: !Ref PublicSubnet
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-ec2"

  ExampleBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::StackName}-bucket-${AWS::AccountId}"

Outputs:
  InstanceId:
    Description: EC2 Instance ID
    Value: !Ref ExampleInstance
  BucketName:
    Description: S3 Bucket name
    Value: !Ref ExampleBucket
```

> **Note:** Replace the `ImageId` with a current AMI for your AWS region. The template keeps things minimal for learning.

---

## ✅ Step-by-step: Validate, Deploy, Update, Delete

### 1) Validate the template

```bash
aws cloudformation validate-template --template-body file://templates/vpc-ec2-s3.yaml
```

If successful, you'll see a JSON response listing parameters and description.

### 2) (Optional) Prepare parameters file `params/sample-params.json`

```json
{
  "KeyName": "your-keypair-name"
}
```

### 3) Deploy the stack (simple deploy)

```bash
aws cloudformation deploy \
  --template-file templates/vpc-ec2-s3.yaml \
  --stack-name CFN-HandsOn-Stack \
  --parameter-overrides KeyName=your-keypair-name \
  --capabilities CAPABILITY_NAMED_IAM
```

**What this does**: creates the stack and waits until resources are created. `--capabilities` is required if your template creates IAM resources.

### 4) Using a packaged template (for Lambda/local assets)

If your template references local artifacts (Lambda zip, nested templates), you must upload them to S3 and use `aws cloudformation package`:

```bash
aws cloudformation package \
  --template-file templates/lambda-s3.yaml \
  --s3-bucket my-deployment-bucket \
  --output-template-file templates/packaged-lambda.yaml

aws cloudformation deploy \
  --template-file templates/packaged-lambda.yaml \
  --stack-name CFN-Lambda-Stack \
  --capabilities CAPABILITY_NAMED_IAM
```

### 5) Review stack events & outputs

* To view outputs:

```bash
aws cloudformation describe-stacks --stack-name CFN-HandsOn-Stack --query "Stacks[0].Outputs" --output table
```

* To see real-time events:

```bash
aws cloudformation describe-stack-events --stack-name CFN-HandsOn-Stack --output table
```

### 6) Make changes safely with Change Sets

Create a change set first to preview:

```bash
aws cloudformation create-change-set \
  --stack-name CFN-HandsOn-Stack \
  --change-set-name my-change-set \
  --template-body file://templates/vpc-ec2-s3.yaml \
  --parameters ParameterKey=KeyName,ParameterValue=your-keypair-name \
  --capabilities CAPABILITY_NAMED_IAM

# Then describe and execute if OK
aws cloudformation describe-change-set --stack-name CFN-HandsOn-Stack --change-set-name my-change-set
aws cloudformation execute-change-set --stack-name CFN-HandsOn-Stack --change-set-name my-change-set
```

### 7) Detect drift

```bash
aws cloudformation detect-stack-drift --stack-name CFN-HandsOn-Stack
aws cloudformation describe-stack-drift-detection-status --stack-drift-detection-id <id>
aws cloudformation describe-stack-resource-drifts --stack-name CFN-HandsOn-Stack
```

### 8) Delete the stack

```bash
aws cloudformation delete-stack --stack-name CFN-HandsOn-Stack
```

Check that resources are removed and there are no retained resources.

---

## 🧠 Best Practices & Tips

* **Use Parameters** for user-supplied values, not hard-coded strings.
* **Keep templates modular** and use nested stacks for large infra.
* **Use change sets** for production updates.
* **Enable drift detection** regularly in environments where resources might be changed outside CFN.
* **Use S3 for packaging** artifacts (Lambda) and CloudFormation nested templates.
* **Tag everything** with stack and environment tags for cost tracking.
* **Limit IAM privileges**; require `CAPABILITY_NAMED_IAM` intentionally and audit templates.
* **Use Transform: AWS::Include** or macros for common patterns if helpful.

---

## 🔎 Advanced Topics (quick notes)

* **Custom Resources**: Use Lambda-backed custom resources for actions CloudFormation doesn't natively support.
* **StackSets**: For multi-account/multi-region provisioning.
* **Drift & Auditing**: Integrate drift detection into CI/CD.
* **Guardrails**: Use Service Control Policies (SCPs) and IAM boundaries in org setups.

---

## 📌 Copy-Ready LinkedIn Caption & Repo Short Description

**Repo description (short):** CloudFormation Hands‑On Lab — practical templates, step‑by‑step deploys, and best practices for learning real‑world infra.

**LinkedIn caption (copy-paste):**

> Just published: *CloudFormation Hands‑On Lab* — a practical repo with copy‑ready templates, step‑by‑step deployment commands, diagrams and best practices. Perfect for learning how to design, deploy and manage AWS infra using CloudFormation. ⭐️ Fork, try it out, and give feedback! #aws #cloudformation #devops

---

## 📚 Useful Commands Summary (cheat sheet)

* Validate: `aws cloudformation validate-template --template-body file://templates/vpc-ec2-s3.yaml`
* Deploy: `aws cloudformation deploy --template-file templates/vpc-ec2-s3.yaml --stack-name MyStack --parameter-overrides KeyName=xxx --capabilities CAPABILITY_NAMED_IAM`
* Package: `aws cloudformation package --template-file templates/lambda-s3.yaml --s3-bucket my-bucket --output-template-file templates/packaged.yaml`
* Change set: `aws cloudformation create-change-set --stack-name MyStack --change-set-name cs1 --template-body file://templates/updated.yaml --capabilities CAPABILITY_NAMED_IAM`
* Delete: `aws cloudformation delete-stack --stack-name MyStack`

---

## 👤 Author

**Arkan Tandel**
LinkedIn: `https://www.linkedin.com/in/arkan-tandel` 
GitHub: `https://github.com/arkan-tandel` 




