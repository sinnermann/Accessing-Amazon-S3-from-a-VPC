# AWS Networking Project 8: Accessing Amazon S3 from a VPC

This repository documents an end-to-end **AWS Cloud Networking & IAM Integration** implementation. Building upon foundational VPC architecture (**`Project-8-VPC`**), I provisioned an **Amazon EC2** instance inside a public subnet, configured programmatic **AWS IAM Access Keys** via the AWS CLI, and interacted directly with **Amazon S3** (`network-project-8-bucket`) from inside the VPC—listing buckets, inspecting objects, and uploading files over the Internet Gateway.

---

## Architecture Overview

![Project 8 Architecture](images/architecture-today.png)

### Core Components Built

- **Amazon VPC (`Project-8-VPC` — `10.0.0.0/16` in `eu-central-1`):**
  - Provisioned via **VPC and more** with 1 Availability Zone, 1 public subnet (`10.0.0.0/20`), an Internet Gateway (`Project-8-VPC-igw`), a public route table (`0.0.0.0/0 -> igw`), and DNS hostnames/resolution enabled.
- **Amazon EC2 Instance (`ProjectEightInstance`):**
  - Launched a Free-Tier `t3.micro` Amazon Linux 2023 instance in the public subnet with **Auto-assign public IP** enabled and a custom Security Group (`ProjectEightSecGroup`) permitting inbound **SSH (`TCP 22`)** for EC2 Instance Connect access.
- **Programmatic IAM Authentication (`aws configure`):**
  - Generated CLI **IAM Access Keys** (`Access Key ID` + `Secret Access Key`) for the IAM Admin user and configured the AWS CLI inside the EC2 instance (`eu-central-1`).
- **Amazon S3 Integration (`network-project-8-bucket`):**
  - Created a general-purpose S3 bucket, uploaded initial local assets, listed bucket objects (`aws s3 ls`), created a file on the EC2 Linux filesystem (`sudo touch /tmp/test.txt`), and uploaded it directly to S3 (`aws s3 cp`).

---

## Repository Contents

- **[`WALKTHROUGH.md`](WALKTHROUGH.md)** — Complete step-by-step build, IAM CLI configuration, and S3 interaction guide with annotated screenshots.
- **`images/`** — Architecture diagrams and console screenshots covering every step of the implementation.

---

## Challenges & Solutions

1. **EC2 Instance Lacking AWS API Credentials (`Unable to locate credentials`):**
   - _Challenge:_ Running `aws s3 ls` immediately after connecting to `ProjectEightInstance` failed because fresh EC2 instances have no default AWS API credentials configured.
   - _Solution:_ Generated dedicated CLI **IAM Access Keys** in the IAM console and configured them inside the instance via `aws configure` (setting the Access Key ID, Secret Access Key, and `eu-central-1` region).
2. **Understanding IAM Access Keys vs. IAM Roles (Security Best Practice):**
   - _Challenge:_ Storing static long-term IAM Access Keys (`AKIA...`) inside an EC2 instance introduces credential rotation and exposure risks if the server is compromised.
   - _Solution:_ Documented why **IAM Roles attached via EC2 Instance Profiles** (which automatically rotate temporary `ASIA...` credentials via IMDS) are preferred in production, while using CLI access keys here to demonstrate programmatic credential mechanics.
3. **Public Internet Routing vs. Private VPC Endpoints:**
   - _Challenge:_ Without a VPC Endpoint, traffic from an EC2 instance inside a VPC to Amazon S3 must traverse the subnet's Internet Gateway over the public internet.
   - _Solution:_ Verified end-to-end S3 object creation and listing over the Internet Gateway (`aws s3 cp /tmp/test.txt s3://network-project-8-bucket`) and highlighted **S3 Gateway VPC Endpoints** as the architectural next step for private, zero-egress-cost S3 connectivity.
