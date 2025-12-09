# AWS Static Website Deployment using Terraform

This project deploys a fully functional static website using **AWS S3** and **CloudFront**, managed through **Infrastructure as Code (IaC)** with **Terraform**.

The goal of the project is to automate the creation of:

- An S3 bucket for hosting the website
- Public access configuration (bucket policy)
- Upload of index.html to S3
- A CloudFront distribution to reduce latency and improve global performance

This repository complements Phase 3 of the Cloud Programming portfolio assignment.

---

## 📌 Prerequisites

Before running this project, install:

### Required Tools

- **Terraform** → https://www.terraform.io/downloads
- **AWS CLI** → https://aws.amazon.com/cli
- **Visual Studio Code** → https://code.visualstudio.com/

### AWS Requirements

- Active **AWS Account**
- IAM user with:
  - `AmazonS3FullAccess`
  - `CloudFrontFullAccess`

### Configure AWS locally

```bash
aws configure
```
