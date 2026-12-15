# Creating Multi-Stage and Multi-Platform Docker images.
This project demonstrates how to use Docker to create multi-stage and multi-platform container images on a AWS EC2 instance. Please follow the instructions in the guide to deploy an AWS EC2 instance and install Docker on it. Once the EC2 instance is setup you may follow the topics in the folders.

## Setup an EC2 Instance.
### Prerequisites.
- AWS account.
- IAM user with EC2 access.
- SSH key pair (Create one beforehand).
- AWS Cloud Shell.

### Key Pair Configuration

| Setting                   | Value                      |
|---------------------------|----------------------------|
| Type                      | RSA                        |
| Private key file format   | .pem                       |

Keep the downloaded key pair safe.

### EC2 Instance Configuration

| Setting            | Value                      |
|--------------------|----------------------------|
| AMI                | **Amazon Linux 2023** (or latest)     |
| Instance Type      | `t3.large`                 |
| Storage            | 30 GB (default is also fine)    |
| Key Pair           | Use the one created earlier       |
| Security Group     | Allow **SSH (port 22)**  and ALL TCP or atleast (port 80, 8080, 8080)  |
| Region             | `us-east-1` (cheap)     |

### Connect via SSH
- Launch AWS Cloud Shell via the AWS Console.
- Upload the .pem file.
- Follow the instructions in the 'How to connect' guide on AWS Console.

## Install Docker on Amazon Linux
```
sudo dnf update -y
sudo dnf install docker -y
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker ec2-user
```

**Logout and reconnect to apply the docker group permissions.**

### Test Docker installation
```
# Check Docker version
docker version

# List Docker images (should be empty initially)
docker images
```

