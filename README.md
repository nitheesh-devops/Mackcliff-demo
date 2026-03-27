# 🚀 AWS EC2 Resume Hosting using Apache (httpd)

## 📌 Project Overview
This project demonstrates how I deployed my resume as a static web application using an AWS EC2 instance and Apache (httpd) web server.

The goal of this project is to understand:
- EC2 instance setup
- Web server configuration
- Hosting static content
- Network access using Security Groups

---

## 🌐 Live Demo
🔗 http://52.66.148.179:80

---

## ⚙️ Technologies Used
- AWS EC2 (t2.micro - Mumbai region)
- Apache (httpd)
- Linux
- HTML & CSS
- Git Bash (for SSH connection)

---

## 🏗️ Step-by-Step Implementation

### 🔹 Step 1: Launch EC2 Instance
- Created an EC2 instance (t2.micro) in Mumbai region
- Configured Security Group
- Allowed inbound rule for HTTP (Port 80)

👉 EC2 acts as a virtual server to host applications.

---

### 🔹 Step 2: Connect to Instance
- Connected to EC2 using Git Bash (SSH)

ssh -i <key.pem> ec2-user@<public-ip>

---

### 🔹 Step 3: Install Apache (httpd)
- Updated system packages
- Installed Apache web server

sudo yum update -y  
sudo yum install httpd -y  

👉 Apache is used to serve web content over HTTP.

---

### 🔹 Step 4: Deploy Resume Website
- Created:
  - index.html
  - style.css
- Uploaded files to:

/var/www/html/

👉 This is the default directory where Apache serves content.

---

### 🔹 Step 5: Start Web Server
- Enabled and started Apache service

sudo systemctl enable httpd  
sudo systemctl start httpd  

---

### 🔹 Step 6: Access Application
- Opened port 80 in Security Group
- Accessed application via browser:

http://52.66.148.179:80

✅ Resume website loaded successfully

---


## 🎯 Key Concepts Learned
- EC2 instance provisioning  
- Web server setup using Apache  
- Hosting static applications  
- Security Group configuration  
- Linux basic commands  

---



## 👨‍💻 Author
Nitheesh Kumar  
DevOps Engineer | AWS | Kubernetes | CI/CD
