# Terraform AWS EC2 Launch

This project uses Terraform to provision AWS resources, specifically to launch an EC2 instance and automate setup steps such as IAM role creation, installing Git and Terraform, cloning a repository, changing the host name, and establishing SSH connections. By the end of this guide, you will have a fully configured EC2 instance ready for development or automation tasks.

## Prerequisites

- AWS Account
- Terraform installed
- Git installed
- AWS credentials configured (~/.aws/credentials or environment variables)

## Steps Overview

1. **Create IAM Role**
2. **Install Git and Terraform**
3. **Clone Git Repository**
4. **Change Host Name**
5. **SSH Connection to EC2**
6. **Terraform Workflow**

---

## 1. Create IAM Role

Terraform will create an IAM role with the necessary permissions for EC2.

<img src="images/create-IAM-user.png" alt="Create IAM Role" width="400"/>

---

## 2. SSH Connection to EC2

Connect to your EC2 instance using SSH:

```bash
ssh -i "your-key.pem" ec2-user@<EC2-PUBLIC-IP>
```

<img src="images/ssh-connection.png" alt="SSH Connection" width="400"/>

---

## 3. Change Host Name

The EC2 instance changes its host name as per your configuration for better understanding.

---

## 4. Install Git

User data scripts or provisioners install Git and Terraform on the EC2 instance.

<img src="images/git-install.png" alt="Install Git and Terraform" width="400"/>

---

## 4. Clone Git Repository

The EC2 instance clones your Git repository for further automation or deployment.

```bash
git clone https://github.com/rushipanchal1656/terraform-repo.git
cd terraform-repo-ec2-launch
```

<img src="images/git-clone-repo.png" alt="Clone Repo" width="400"/>

---

## 6. Terraform Workflow

### Install Terraform

```bash
sudo yum update -y
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/AmazonLinux/hashicorp.repo
sudo yum install terraform -y
terraform -version
```

<img src="images/terraform-install.png" alt="Terraform Install" width="400"/>

### Changing name

<img src="images/name-change-1.png" alt="Terraform Name Change" width="400"/>
<img src="images/name-change-2.png" alt="Terraform Name Change" width="400"/>

### Initialize Terraform

```bash
terraform init
```

<img src="images/ti-tp-1.png" alt="Terraform Init" width="400"/>

### Review the Terraform Plan

```bash
terraform plan
```

<img src="images/ti-tp-2.png" alt="Terraform Plan" width="400"/>

### Apply the Terraform Configuration

```bash
terraform apply
```

Type `yes` when prompted to confirm.

<img src="images/ta-1.png" alt="Terraform Apply" width="400"/>
<img src="images/ta-2.png" alt="Terraform Apply" width="400"/>

### Destroy the Infrastructure (Optional)

```bash
terraform destroy
```

<img src="images/destroy.png" alt="Terraform Destroy" width="400"/>

---

**Happy Terraforming!**
