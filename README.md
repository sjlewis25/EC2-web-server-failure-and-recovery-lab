# EC2 Web Server Failure & Recovery Lab (CLI Only)

This lab simulates real-world EC2 troubleshooting scenarios using only the AWS CLI and SSH. It demonstrates how to deploy, break, and recover a Linux web server on AWS.

## Overview

- Service: EC2 (Amazon Linux 2)
- Access: SSH using Key Pair
- Automation: AWS CLI
- Use Case: Infrastructure break/fix simulation

## Infrastructure Setup

### Create Key Pair
```bash
aws ec2 create-key-pair \
  --key-name my-key \
  --query 'KeyMaterial' \
  --output text > my-key.pem

chmod 400 my-key.pem
```

### Create Security Group
```bash
aws ec2 create-security-group \
  --group-name web-lab-sg \
  --description "Allow SSH and HTTP"
```

### Authorize Inbound Rules
```bash
aws ec2 authorize-security-group-ingress \
  --group-id <SG_ID> --protocol tcp --port 22 --cidr 0.0.0.0/0

aws ec2 authorize-security-group-ingress \
  --group-id <SG_ID> --protocol tcp --port 80 --cidr 0.0.0.0/0
```

### Create EC2 User Data
Save as `user-data.sh`:
```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl enable httpd
systemctl start httpd
echo "Web OK" > /var/www/html/index.html
```

### Launch EC2 Instance
```bash
aws ec2 run-instances \
  --image-id ami-0c02fb55956c7d316 \
  --instance-type t2.micro \
  --key-name my-key \
  --security-group-ids <SG_ID> \
  --user-data file://user-data.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=cli-lab}]'
```

## Connect to Instance
```bash
ssh -i my-key.pem ec2-user@<public-ip>
```

## Break/Fix Scenarios

### Break 1: Stop Web Server
```bash
sudo systemctl stop httpd
curl localhost
```

### Fix 1
```bash
sudo systemctl start httpd
```

### Break 2: Delete index.html
```bash
sudo rm /var/www/html/index.html
curl localhost
```

### Fix 2
```bash
echo "Recovered" | sudo tee /var/www/html/index.html
```

### Break 3: Remove Folder Permissions
```bash
sudo chmod 000 /var/www/html
curl localhost
```

### Fix 3
```bash
sudo chmod 755 /var/www/html
```

## Shut Down Instance
```bash
aws ec2 stop-instances --instance-ids <INSTANCE_ID>
```

## Outcome

This lab demonstrates:

- Infrastructure deployment via CLI
- SSH access without using the AWS Console
- Failure recovery in Apache-based EC2 instances
- Usage of AWS Free Tier with t2.micro
