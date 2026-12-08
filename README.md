# ☁️ Mini-AWS: A Local Cloud Simulator in Python

Have you ever wondered how the AWS CLI actually works under the hood? 

**Mini-AWS** is a fully functional, local command-line interface that simulates core AWS services (EC2, S3, IAM, VPC) using a JSON-based state engine. It mirrors the exact commands and naming conventions of the real AWS CLI.

## 🚀 Features
- **EC2:** Launch, start, stop, and terminate virtual instances.
- **S3:** Create buckets, upload/download objects, and list contents.
- **IAM:** Manage users, roles, and policies.
- **State Engine:** Tracks resources, billing, and ARNs in a local JSON state file (similar to Terraform's `tfstate`).
- **AWS Fidelity:** Implements AWS-specific validation (e.g., regex for instance names, ARN generation).

## 🛠️ Tech Stack
- **Language:** Python 3
- **Architecture:** Modular CLI (Core modules for each service)
- **State:** JSON-based local state

## 🏃‍♂️ Quick Start
```bash
# Initialize a fake AWS account
./aws account init --id 123456789012

# Set a region
./aws region set us-east-1

# Launch an EC2 instance
./aws ec2 run-instances --name my-web-server --type t3.micro

# List running instances
./aws ec2 describe-instances
