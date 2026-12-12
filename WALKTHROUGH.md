# Step-by-Step Walkthrough: Accessing Amazon S3 from a VPC

This walkthrough documents creating an Amazon VPC and EC2 instance, testing unauthenticated AWS CLI access, generating programmatic IAM Access Keys, creating an Amazon S3 bucket, and listing/uploading objects directly from the EC2 terminal.

---

## Step 1: Set Up the VPC (`Project-8-VPC`) and EC2 Instance

![Step 1 VPC and EC2 Architecture](images/high-step1.0.png)

1. Sign in to the AWS Management Console as your IAM Admin user, navigate to **VPC → Your VPCs → Create VPC**, and select **VPC and more**:
   - **Name tag auto-generation:** `Project-8-VPC`
   - **IPv4 CIDR block:** `10.0.0.0/16`
   - **Availability Zones (AZs):** `1` | **Public subnets:** `1` | **Private subnets:** `0`
   - **NAT gateways ($):** `None` | **VPC endpoints:** `None`
   - Click **Create VPC**.

![Create VPC Settings](images/CreatingVPC1.png)

![Create VPC Bottom Settings](images/CreatingVPC2.png)

![VPC Resource Map](images/CreatedVPC.png)

![VPC Available in Console](images/CreatedVPC2.png)

2. Navigate to **EC2 → Instances → Launch instances** and launch **`ProjectEightInstance`**:
   - **AMI:** `Amazon Linux 2023 kernel-6.1 AMI` | **Instance type:** `t3.micro`
   - **Key pair:** `Proceed without a key pair`
   - **Network settings:** VPC `Project-8-VPC-vpc`, public subnet `Project-8-VPC-subnet-public1-eu-central-1a`, **Auto-assign public IP:** `Enable`, new Security Group (`ProjectEightSecGroup`) allowing **SSH (`TCP 22`)** from `0.0.0.0/0`.

![Launch EC2 Instance](images/LaunchingInstance.png)

![Configure EC2 Network and Security Group](images/LaunchingInstance2.png)

![EC2 Instance Running](images/CreatedInstance.png)

---

## Step 2: Connect to EC2 & Test Unauthenticated S3 Access

1. Select **`ProjectEightInstance`** and click **Connect → EC2 Instance Connect → Connect**.

![Connected to EC2 Instance](images/connected.png)

2. Run `aws s3 ls`—the CLI returns **`Unable to locate credentials`** because the EC2 instance does not yet have permissions or credentials to call AWS APIs.

![Unable to Locate Credentials Error](images/aws-configure.png)

---

## Step 3: Create Programmatic IAM Access Keys

1. Open **IAM → Users**, select your IAM Admin user (`OliverQueen`), and click **Create access key** under the **Access keys** section.

![IAM User Access Keys Section](images/accessKey.png)

2. Select **Command Line Interface (CLI)**, check the confirmation box, add the description tag `The access key to access S3 bucket from EC2 Instance`, download the `.csv` credentials file, and click **Done**.

![Select CLI Use Case](images/accessKey2.png)

![Set Access Key Description](images/accessKey3.png)

![Retrieve Access Key and Secret](images/createdAccessKeyPage.png)

---

## Step 4: Create an Amazon S3 Bucket & Upload Initial Files

![Step 4 S3 Architecture](images/bucket-high-step4.0.png)

1. Open **Amazon S3 → Create bucket** in the same AWS region (`eu-central-1`), name the bucket **`network-project-8-bucket`**, leave default settings, and click **Create bucket**.

![Create S3 Bucket](images/CreatBucket.png)

2. Open **`network-project-8-bucket`**, click **Upload → Add files**, select two local image files (`architecture-today.png` and `bucket-high-step4.0.png`), and click **Upload**.

![Upload Two Files to S3](images/uploadFilesToBucket.png)

![Files Uploaded in S3 Bucket](images/ourFiles.png)

---

## Step 5: Configure Credentials on EC2 & Interact with S3

![Step 5 Connecting EC2 to S3 Architecture](images/connectingToBucket.png)

1. Return to the **EC2 Instance Connect** terminal, run `aws configure`, and enter your **AWS Access Key ID**, **AWS Secret Access Key**, and **Default region name** (`eu-central-1`).
2. Run `aws s3 ls` and `aws s3 ls s3://network-project-8-bucket` to verify the EC2 instance can list your bucket and view its objects.

![Configure CLI and List Bucket Objects](images/accessingBucket.png)

![List Files Inside S3 Bucket](images/ourBucketFiles.png)

3. Create a new file on the EC2 server (`sudo touch /tmp/test.txt`) and upload it directly into S3 (`aws s3 cp /tmp/test.txt s3://network-project-8-bucket`), then verify `test.txt` appears in both the CLI output and the S3 Console.

![Create and Upload test.txt from EC2](images/creatingNewFileInBucket.png)

![Verify test.txt in CLI Output](images/uploaded.png)

![Verify test.txt in S3 Console](images/ourFileInBucket.png)

![Final Verified S3 Bucket State](images/Result.png)
