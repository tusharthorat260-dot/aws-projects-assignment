# ASSIGNMENT NUMBER - 01

# ☁️ AWS LAMBDA WEBSITE HOSTING

### 🚀 Serverless Website Hosting using Amazon S3 + AWS Lambda Function URL

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Amazon_S3-Storage-green?logo=amazons3&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS_Lambda-Serverless-orange?logo=awslambda&logoColor=white" />
  <img src="https://img.shields.io/badge/IAM-Security-purple?logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Function_URL-HTTPS-blue" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" />
</p>

<p align="center">
  <b>A practical assignment demonstrating how an HTML website can be served through AWS Lambda Function URL using Amazon S3 without using API Gateway.</b>
</p>

---

## 📌 1. Project Information

| Item | Details |
|---|---|
| **Project Title** | AWS Lambda Website Hosting |
| **Cloud Provider** | Amazon Web Services (AWS) |
| **Region** | US East (N. Virginia) — `us-east-1` |
| **S3 Bucket** | `lambda-s3-website-2026` |
| **Website File** | `index.html` |
| **Lambda Function** | `website-function` |
| **Public Endpoint** | AWS Lambda Function URL |
| **Authentication** | `NONE` (Public Endpoint) |
| **API Gateway** | Not Used |

## 🎯 2. Project Objective

The objective of this practical is to host and display a simple HTML webpage using AWS serverless services.

The website file is stored in Amazon S3. AWS Lambda retrieves the HTML file from S3 and returns it to the user's browser through a Lambda Function URL.

### 🌟 Key Features

- 📦 Website HTML file stored in Amazon S3.
- ⚡ Serverless execution using AWS Lambda.
- 🔗 Direct HTTPS access through Lambda Function URL.
- 🔐 IAM execution role for required permissions.
- 🌐 HTML response displayed in a web browser.
- 🚫 No API Gateway required.

## 🏗️ 3. AWS Architecture Diagram

<div align="center">

<img width="1600" height="900" alt="WhatsApp Image 2026-12-27 at 2 25 33 PM" src="https://github.com/user-attachments/assets/7d2c1ee3-afab-48e1-99a7-f6bac7da732e" />



**Figure 1: AWS Lambda Website Hosting Architecture**

</div>

### 🔄 Architecture Flow

<div align="center">


<table>
<tr>
<td align="center" bgcolor="#dbeafe">

🌐 <b>USER / WEB BROWSER</b>

</td>
</tr>
<tr><td align="center">⬇️ HTTPS Request</td></tr>
<tr>
<td align="center" bgcolor="#ede9fe">

🔗 <b>LAMBDA FUNCTION URL</b>

</td>
</tr>
<tr><td align="center">⬇️ Invoke Function</td></tr>
<tr>
<td align="center" bgcolor="#ffedd5">

⚡ <b>AWS LAMBDA</b><br/>
website-function

</td>
</tr>
<tr><td align="center">⬇️ Read index.html</td></tr>
<tr>
<td align="center" bgcolor="#dcfce7">

📦 <b>AMAZON S3</b><br/>
lambda-s3-website-2026

</td>
</tr>
<tr><td align="center">⬇️ Return HTML Content</td></tr>
<tr>
<td align="center" bgcolor="#dbeafe">

🌐 <b>WEBSITE DISPLAYED</b><br/>
Welcome to AWS Lambda

</td>
</tr>
</table>

</div>

### 🔐 IAM Execution Role

Provides S3 read permissions to Lambda and basic permissions for CloudWatch logging.

**Note:** API Gateway is not used. Lambda Function URL provides direct HTTPS access.

## 🧰 4. AWS Services Used

| AWS Service | Purpose |
|---|---|
| 🟢 **Amazon S3** | Stores the `index.html` website file. |
| 🟠 **AWS Lambda** | Reads the HTML file from S3 and returns website content. |
| 🟣 **Lambda Function URL** | Provides a direct HTTPS endpoint to invoke Lambda. |
| 🔴 **AWS IAM** | Provides execution role and required permissions. |
| 📊 **Amazon CloudWatch** | Receives Lambda execution logs. |

## ⚙️ 5. Implementation — Step by Step

### Step 1: Create an S3 Bucket

1. Sign in to the AWS Management Console.
2. Open **Amazon S3**.
3. Click **Create bucket**.
4. Enter bucket name: `lambda-s3-website-2026`.
5. Select Region: `us-east-1`.
6. Create the bucket.
7. Open the bucket and upload `index.html`.

**Uploaded File:** `index.html`

<div align="center">

<img width="1917" height="1078" alt="Screenshot 2026-12-27 124857" src="https://github.com/user-attachments/assets/24f491a2-ab76-4ab2-af48-0547c285ad04" />


**Figure 2: Amazon S3 Bucket with index.html File**

</div>

### Step 2: Create an AWS Lambda Function

1. Open the **AWS Lambda** console.
2. Click **Create function**.
3. Select **Author from scratch**.
4. Enter function name: `website-function`.
5. Select the runtime matching the function code.
6. Create the function.

<div align="center">

<img width="1917" height="1078" alt="Screenshot 2026-12-27 124942" src="https://github.com/user-attachments/assets/f9003e68-fdcc-4dbf-a5aa-96eea5d4b218" />

**Figure 3: AWS Lambda Function Overview**

</div>

### Step 3: Configure IAM Execution Role

The Lambda execution role must have the permissions required to execute the function and read the website object from S3.

**Required Permissions:**

- `AWSLambdaBasicExecutionRole` — for basic execution and CloudWatch logging.
- `s3:GetObject` — to read the required HTML object from the S3 bucket.

For least-privilege access, restrict S3 read permission to:

```text
arn:aws:s3:::lambda-s3-website-2026/index.html
```

**Important:** Do not make the S3 bucket public just to allow Lambda to read the file.

<div align="center">

<img width="1917" height="1078" alt="Screenshot 2026-12-27 124813" src="https://github.com/user-attachments/assets/d9824645-762b-489d-b162-22b9d78bf22c" />

**Figure 4: IAM Execution Role and Permissions**

</div>

### Step 4: Configure Lambda Function Code

Configure the Lambda code to:

1. Access the S3 bucket `lambda-s3-website-2026`.
2. Read the object `index.html`.
3. Return the HTML content in the response body.
4. Set the response header to `Content-Type: text/html`.
5. Save and deploy the function code.

> The function runtime and source code must match the implementation used in your practical.

<img width="1917" height="1078" alt="Screenshot 2026-12-27 125004" src="https://github.com/user-attachments/assets/2fe7adb5-f1ff-47be-8c00-5544c97127c6" />


### Step 5: Configure Lambda Function URL

1. Open the `website-function` Lambda function.
2. Select **Configuration**.
3. Open **Function URL**.
4. Create or edit the Function URL.
5. Select **Auth type: NONE** for this public practical.
6. Save the configuration.
7. Copy the generated HTTPS Function URL.

<div align="center">

<img width="1917" height="1078" alt="Screenshot 2026-12-27 124857" src="https://github.com/user-attachments/assets/fb629704-56b6-433c-a087-e7e7e25a4836" />


**Figure 5: Lambda Function URL Configuration**

</div>

### Step 6: Test the Website

1. Copy the Lambda Function URL.
2. Open a new browser tab.
3. Paste the URL into the address bar.
4. Press Enter.
5. Verify that the HTML webpage is displayed.

## 🖥️ 6. Final Output

<div align="center">

<img width="1920" height="1020" alt="2026-12-27" src="https://github.com/user-attachments/assets/92a557cd-bffc-4946-97f8-c4f78e722560" />


### ✅ Successfully Displayed — Welcome to AWS Lambda

**My First Lambda Practical.**

</div>

### 🌈 Expected Result

The browser displays a webpage containing:

- Green-to-purple gradient background.
- Centered webpage content panel.
- Heading: **Welcome to AWS Lambda**
- Message: **My First Lambda Practical.**

## 🔁 7. Complete Working Flow

| No. | Operation | Result |
|---:|---|---|
| 1 | Upload `index.html` to Amazon S3 | Website file stored |
| 2 | Create `website-function` | Lambda function created |
| 3 | Configure IAM role | Required permissions assigned |
| 4 | Configure Lambda code | HTML file read from S3 |
| 5 | Create Lambda Function URL | HTTPS endpoint generated |
| 6 | Open URL in browser | Website displayed |

## 🔒 8. Security Considerations

- ⚠️ `Auth type: NONE` makes the Function URL publicly accessible.
- 🔐 Apply least-privilege IAM permissions.
- 🪣 Keep the S3 bucket private.
- 📊 Monitor Lambda invocations, logs, and AWS billing.
- 🧹 Delete unused resources after completing the practical.
- 🏢 For production use, evaluate authentication, abuse protection, monitoring, and cost controls.

## 🧹 9. Resource Cleanup

To avoid unwanted AWS charges after the practical:

1. Remove or delete the Lambda Function URL if it is no longer needed.
2. Delete the Lambda function if it is no longer required.
3. Delete the S3 object `index.html`.
4. Delete the S3 bucket if it is no longer required and empty.
5. Review the IAM role and remove project-specific permissions if unused.
6. Check AWS Billing and Cost Management for remaining resources.

## 📚 10. Learning Outcomes

After completing this practical, the following concepts are demonstrated:

- Understanding serverless computing.
- Creating and using an Amazon S3 bucket.
- Creating and configuring an AWS Lambda function.
- Understanding IAM execution roles and permissions.
- Creating a Lambda Function URL.
- Returning HTML content through an HTTP response.
- Accessing a serverless webpage using a browser.

## 💼 11. Skills Demonstrated

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Lambda-orange" />
  <img src="https://img.shields.io/badge/Amazon-S3-green" />
  <img src="https://img.shields.io/badge/IAM-Security-purple" />
  <img src="https://img.shields.io/badge/Serverless-Computing-blue" />
  <img src="https://img.shields.io/badge/CloudWatch-Monitoring-orange" />
</p>

- AWS Lambda Function Configuration
- Amazon S3 Bucket Management
- IAM Role and Policy Configuration
- Serverless Website Hosting
- Lambda Function URL
- Basic Cloud Security
- CloudWatch Logging

## 📁 12. Project Folder Structure

```text
aws-lambda-website-hosting/
│
├── README.md
│
└── screenshots/
    ├── 01-architecture-diagram.png
    ├── 02-lambda-function-url.png
    ├── 03-iam-execution-role.png
    ├── 04-lambda-function-overview.png
    ├── 05-website-output.png
    └── 06-s3-bucket-index-file.png
```

## 🏁 13. Conclusion

In this practical, a simple website was served using AWS Lambda and Amazon S3. The HTML file was stored in an S3 bucket, retrieved by the Lambda function, and returned to the browser through a Lambda Function URL.

This practical demonstrates a basic serverless website delivery workflow **without using Amazon API Gateway**.

---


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
