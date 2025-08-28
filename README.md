# oddball-code-challenge-repo-1756382611193-undefined-

# Coding Challenge

## Problem Description
You are tasked with creating an automated CI/CD pipeline for a fictional web application that is deployed on AWS. Your goal is to set up the necessary infrastructure using Terraform, write an Ansible playbook to configure the application, and create GitHub Actions workflows to automate the build, test, and deployment processes. 

Additionally, you must ensure that the infrastructure is secure and follows best practices, taking into consideration the requirements for compliance with federal standards.

## Requirements
1. **Infrastructure Setup**: Use Terraform to create the following cloud resources in AWS:
   - An S3 bucket for storing application artifacts.
   - An ECS cluster to run the application.
   - An RDS instance for a PostgreSQL database.

2. **Configuration Management**: Write an Ansible playbook that:
   - Installs necessary dependencies on the ECS container instances.
   - Deploys the application code to the ECS service.

3. **CI/CD Pipeline**: Create GitHub Actions workflows that:
   - Build the application.
   - Run tests.
   - Deploy the application to the ECS service upon successful completion of the above steps.

4. **Documentation**: Document your infrastructure setup, Ansible playbook, and GitHub Actions workflows.

5. **Security Best Practices**: Ensure that your Terraform configuration follows best practices for security, including proper IAM roles and policies.

## Technical Specifications
- **Language**: Python (for the application code)
- **Infrastructure as Code**: Terraform
- **Configuration Management**: Ansible
- **CI/CD Tool**: GitHub Actions
- **Cloud Provider**: AWS
- **Database**: PostgreSQL

## Evaluation Criteria
- Correctness of the Terraform configuration and successful deployment of the AWS resources.
- Functionality and correctness of the Ansible playbook.
- Properly functioning CI/CD pipeline in GitHub Actions, including successful build, test, and deployment processes.
- Quality of documentation provided.
- Implementation of security best practices in the infrastructure setup.

## Submission Instructions
1. Fork the provided repository containing starter code files from the link below.
2. Implement the required features according to the specifications above.
3. Make sure to fix any bugs found in the starter code files.
4. Document your process and decisions in a README.md file within the repository.
5. Once complete, submit a pull request to the original repository for review.

## Starter Code Files
Please find the starter code files below to get you started:

### `main.tf`
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "artifact_bucket" {
  bucket = "my-application-artifacts"
  acl    = "private"
}

resource "aws_ecs_cluster" "app_cluster" {
  name = "my-app-cluster"
}

resource "aws_db_instance" "app_db" {
  identifier = "mydb"
  engine     = "postgres"
  instance_class = "db.t2.micro"
  allocated_storage = 20
  username = "admin"
  password = "password"
  db_name = "myappdb"
}
```

### `playbook.yml`
```yaml
---
- hosts: all
  become: yes
  tasks:
    - name: Install application dependencies
      package:
        name: "{{ item }}"
        state: present
      loop:
        - python3
        - python3-pip
    
    - name: Deploy application
      copy:
        src: /path/to/app
        dest: /var/www/myapp
      notify:
        - restart application

  handlers:
    - name: restart application
      systemd:
        name: myapp
        state: restarted
```

### `.github/workflows/deploy.yml`
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.x'

      - name: Install dependencies
        run: |
          pip install -r requirements.txt

      - name: Run tests
        run: |
          python -m unittest discover

  deploy:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Deploy to ECS
        run: |
          echo "Deploying to ECS..."
```

Good luck! We are excited to see your solution and how you tackle these challenges.