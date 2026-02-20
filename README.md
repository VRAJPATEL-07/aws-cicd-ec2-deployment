# 🚀 AWS EC2 Manual CI/CD Deployment

This project demonstrates how to deploy a web application on AWS EC2 using a manual CI/CD workflow integrated with GitHub.

No AWS CI/CD services (CodePipeline, CodeBuild, CodeDeploy) were used.  
Deployment is handled manually using Git and SSH.

---

## 📌 Architecture

GitHub Repository  
        ↓  
Manual SSH Access  
        ↓  
Amazon EC2 (Apache Web Server)  
        ↓  
Live Web Application  

Architecture Diagram:

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/361c25c8-be93-4137-9d19-8891909c7d44" />


---

## 🛠 Technologies Used

- AWS EC2 (Amazon Linux 2)
- Apache HTTP Server
- Git & GitHub
- SSH
- Linux Command Line

---

## Project Structure


aws-cicd-ec2-deployment/
│
├── index.html
├── appspec.yml
├── buildspec.yml
└── scripts/
    ├── install_dependencies.sh
    └── start_server.sh
---

## ⚙️ Setup Instructions

### 1️⃣ Launch EC2 Instance

- AMI: Amazon Linux 2
- Instance Type: t2.micro
- Allow:
  - SSH (22)
  - HTTP (80)

---

### 2️⃣ Connect to EC2

ssh -i your-key.pem ec2-user@YOUR_PUBLIC_IP


---

### 3️⃣ Install Apache & Git

sudo yum update -y
sudo yum install httpd git -y
sudo systemctl start httpd
sudo systemctl enable httpd


---

### 4️⃣ Clone GitHub Repository

cd /var/www/html
sudo rm -rf *
sudo git clone https://github.com/VRAJPATEL-07/aws-cicd-ec2-deployment.git
 .


---

### 5️⃣ Fix Permissions



sudo chown -R apache:apache /var/www/html
sudo systemctl restart httpd


---

### 6️⃣ Access Application

Open in browser:

http://YOUR_PUBLIC_IP


---

## 🔄 Deployment Workflow

Whenever new changes are pushed to GitHub:

git push origin main


Update EC2 manually:


ssh -i your-key.pem ec2-user@YOUR_PUBLIC_IP
cd /var/www/html
sudo git pull
sudo systemctl restart httpd


---

## 🎯 What This Project Demonstrates

- Cloud infrastructure provisioning
- Web server configuration
- Git-based deployment strategy
- Manual CI/CD workflow
- Real-world EC2 production setup

---

## 💼 Resume Description

Deployed a web application on AWS EC2 by integrating a GitHub repository and implementing a manual CI/CD workflow using Git pull-based deployment strategy.

---

## 🧹 Cleanup

After testing:

- Terminate EC2 instance
- Delete associated security groups
- Delete unused key pairs
- Verify billing dashboard

---

## 📌 Author

Vraj Patel  
GitHub: https://github.com/VRAJPATEL-07

