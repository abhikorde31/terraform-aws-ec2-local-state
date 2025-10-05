# Terraform AWS EC2 with Local State

This repository hosts Terraform code to create an **EC2 instance on AWS** using **local state** management.

## 📌 Table of Contents
- [Prerequisites](#prerequisites)
- [Repository Structure](#repository-structure)
- [Usage](#usage)
- [Variables & Outputs](#variables--outputs)
- [Cleaning Up](#cleaning-up)
- [License](#license)

## Prerequisites
- Terraform installed (v1.x or compatible)
- AWS account & AWS CLI configured (access key, secret, region)
- IAM permissions to create EC2, VPC, network resources

## Repository Structure
```
terraform-aws-ec2-local-state/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
├── .gitignore
└── LICENSE
```

## Usage
1. Clone the repo
   ```bash
   git clone https://github.com/yourusername/terraform-aws-ec2-local-state.git
   cd terraform-aws-ec2-local-state
   ```

2. Populate your `terraform.tfvars` file
   ```hcl
   aws_region   = "us-west-2"
   instance_type = "t2.micro"
   ami_id       = "ami-0abcdef1234567890"
   key_name     = "your_key_pair"
   ```

3. Initialize Terraform
   ```bash
   terraform init
   ```

4. Preview changes
   ```bash
   terraform plan
   ```

5. Apply configuration
   ```bash
   terraform apply
   ```

6. View outputs
   ```bash
   terraform output
   ```

## Variables & Outputs

### variables.tf
| Name | Type | Default | Description |
|------|------|---------|-------------|
| aws_region | string | — | AWS region |
| instance_type | string | t2.micro | EC2 instance type |
| ami_id | string | — | AMI ID |
| key_name | string | — | SSH Key pair name |

### outputs.tf
| Name | Description |
|------|-------------|
| instance_id | ID of created EC2 |
| instance_public_ip | Public IP of EC2 |

## Cleaning Up
```bash
terraform destroy
```

## License
This project is licensed under the MIT License.
