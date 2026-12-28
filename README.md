
# ASSIGNMENT NUMBER - 02

## 🚀 Linux Web Server Deployment on AWS EC2

<p align="center">
  <img src="https://img.shields.io/badge/AWS-EC2-orange?logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/OS-Linux-blue?logo=linux&logoColor=white" />
  <img src="https://img.shields.io/badge/Web_Server-Apache-red" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
</p>

## 📌 Project Overview

This project demonstrates how to deploy a Linux web server on **Amazon EC2**, configure a secure **Security Group**, install the **Apache Web Server**, and access a website through a web browser.

## 🎯 Objectives

- Launch a Linux EC2 instance.
- Configure Security Group inbound rules.
- Allow required HTTP, HTTPS, and SSH traffic.
- Install and start Apache Web Server.
- Access the website using the EC2 public IP.

## 🏗️ Architecture

```text
       👤 User / Browser
               |
           Internet
               |
       🔐 Security Group
        /      |      \
     SSH 22  HTTP 80  HTTPS 443
        \      |      /
          ☁️ AWS EC2
             Linux
               |
        🖥️ Apache Server
               |
         🌍 Website Output
```

## 🔐 Security Group Configuration

| Type | Protocol | Port | Source | Purpose |
|---|---|---:|---|---|
| SSH | TCP | 22 | My IP (/32) | Remote server login |
| HTTP | TCP | 80 | 0.0.0.0/0 | Website access |
| HTTPS | TCP | 443 | 0.0.0.0/0 | Secure website access |

### Security Best Practices

- SSH access should be restricted to your IP address.
- HTTP allows normal website communication.
- HTTPS provides encrypted communication when TLS is configured.
- Port 443 alone does not enable HTTPS; an SSL/TLS certificate and server configuration are required.

## ⚙️ Implementation Steps

### 1. Launch EC2 Instance

1. Open AWS Management Console.
2. Navigate to EC2.
3. Select Launch Instance.
4. Choose Amazon Linux or Ubuntu.
5. Select an instance type.
6. Create or select a key pair.
7. Configure the Security Group.
8. Launch the instance.

### 2. Connect to EC2

**Amazon Linux:**

```bash
chmod 400 your-key.pem
ssh -i your-key.pem ec2-user@YOUR_PUBLIC_IP
```

**Ubuntu:**

```bash
chmod 400 your-key.pem
ssh -i your-key.pem ubuntu@YOUR_PUBLIC_IP
```

### 3. Install Apache Server

**Amazon Linux 2023:**

```bash
sudo dnf update -y
sudo dnf install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
```

**Ubuntu:**

```bash
sudo apt update
sudo apt install apache2 -y
sudo systemctl start apache2
sudo systemctl enable apache2
sudo systemctl status apache2
```

### 4. Create Website Page

```bash
echo "<h1>Welcome to My AWS EC2 Web Server</h1>" | sudo tee /var/www/html/index.html
```

### 5. Access Website

Open your browser:

```text
http://YOUR_PUBLIC_IP
```

Replace `YOUR_PUBLIC_IP` with your actual EC2 public IPv4 address.

## 📸 Project Screenshots

## 1. EC2 Instance

 <img width="1917" height="1078" alt="Screenshot 2026-12-27 211900" src="https://github.com/user-attachments/assets/6c9485bc-ff7d-42b5-97d3-256805422bc9" />

## 2. Security Group Configuration

 <img width="1917" height="1078" alt="Screenshot 2026-12-27 211603" src="https://github.com/user-attachments/assets/ad5a058c-90e7-4978-8681-d628b4c1069b" />


## 3. Apache Server Installation

 <img width="1917" height="1078" alt="Screenshot 2026-12-27 211300" src="https://github.com/user-attachments/assets/ff43e6c9-ce16-439c-84dd-3b8d5bc44b49" />


### 4. Website Output

 <img width="1917" height="1078" alt="Screenshot 2026-12-27 211514" src="https://github.com/user-attachments/assets/b55f7d29-5b8d-48ec-8ace-6457fff14dba" />


## 🧪 Testing and Verification

| Test | Expected Result |
|---|---|
| EC2 Instance | Running |
| SSH Connection | Successful |
| Apache Service | Active |
| HTTP Access | Website opens |
| Security Group | Required ports allowed |

## 🛠️ Technologies Used

- Amazon Web Services (AWS)
- Amazon EC2
- Linux
- Apache Web Server
- Security Groups
- SSH
- HTTP / HTTPS

## 💼 Skills Demonstrated

- EC2 Instance Management
- Linux Server Administration
- Security Group Configuration
- Apache Installation and Configuration
- SSH Connectivity
- Web Hosting and Troubleshooting

## 🧹 Cleanup

- Stop or terminate the EC2 instance when it is no longer required.
- Check and remove unused EBS volumes.
- Release unused Elastic IP addresses.
- Review other billable AWS resources.

## ✅ Conclusion

Successfully deployed a Linux web server on Amazon EC2, configured Security Group rules, installed Apache Web Server, and verified website availability through a browser.

**Project Type:** AWS Cloud Computing Practical Assignment

**Author:** Tushar Thorat

---

## 📁 Repository Structure

```text
EC2-Linux-Web-Server/
│
├── README.md
│
└── screenshots/
    ├── 01-ec2-instance.png
    ├── 02-security-group.png
    ├── 03-apache-installation.png
    └── 04-website-output.png
