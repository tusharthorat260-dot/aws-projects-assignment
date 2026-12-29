# ASSIGNMENT NUMBER - 01

# ☁️ PORTFOLIO HOSTING WEBSITE USING AWS S3 AND LAMBDA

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

<img width="1917" height="1078" alt="Screenshot 2026-12-27 125004" src="https://github.com/user-attachments/assets/2fe7adb5-f1ff-47be-8c00-5544c97127c6" />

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

<img width="1078" height="550" alt="WhatsApp Image 2026-12-29 at 5 11 27 PM" src="https://github.com/user-attachments/assets/d1609de8-cdc9-4fdc-bdef-fc5151b54e64" />


### ✅ Successfully Displayed — MY PROTFILIO WEBSITES SUCCESSFULLY DEPLOY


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

# 🚀 Linux Web Server Deployment on AWS EC2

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


## 4. Website Output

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


---

# ASSIGNMENT NUMBER - 03

# ☁️ AWS DYNAMODB STUDENT MANAGEMENT SYSTEM

## 🚀 Student Records Management using Amazon DynamoDB

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Amazon-DynamoDB-blue?logo=amazondynamodb&logoColor=white" />
  <img src="https://img.shields.io/badge/NoSQL-Database-purple" />
  <img src="https://img.shields.io/badge/CRUD-Operations-green" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" />
</p>

<p align="center">
  <b>A practical assignment demonstrating how to create a DynamoDB table, insert, retrieve, update, and delete student records using DynamoDB operations.</b>
</p>

---

## 📌 1. Project Information

| Item | Details |
|---|---|
| **Project Title** | Student Management System |
| **Cloud Provider** | Amazon Web Services (AWS) |
| **Database Service** | Amazon DynamoDB |
| **Database Type** | NoSQL Database |
| **Table Name** | Students |
| **Partition Key** | student_id |
| **Partition Key Type** | Number |
| **Operations** | Create, Insert, Retrieve, Update, Delete |
| **Access Method** | AWS Management Console |

## 🎯 2. Project Objective

The objective of this practical is to create a DynamoDB table for a Student Management System and perform basic database operations.

The practical demonstrates how to define an appropriate partition key, insert student records, retrieve records, update selected student details, and delete a record using Amazon DynamoDB.

### 🌟 Key Features

- 🗄️ Create a DynamoDB table.
- 🔑 Define `student_id` as the partition key.
- ➕ Insert student records.
- 🔍 Retrieve student records.
- ✏️ Update selected student details.
- 🗑️ Delete a student record.
- ☁️ Manage NoSQL data using AWS Console.

## 🏗️ 3. AWS Architecture Diagram

<img width="1536" height="1024" alt="WhatsApp Image 2026-12-29 at 4 27 00 PM" src="https://github.com/user-attachments/assets/f4fffa47-82ed-4ace-81f8-fba160419662" />

**Figure 1: AWS DynamoDB Student Management Architecture**

</div>

### 🔄 Architecture Flow

<div align="center">

<table>
<tr>
<td align="center" bgcolor="#dbeafe">

👨‍💻 **USER / ADMIN**

</td>
</tr>
<tr><td align="center">⬇️</td></tr>
<tr>
<td align="center" bgcolor="#ede9fe">

🖥️ **AWS MANAGEMENT CONSOLE**

</td>
</tr>
<tr><td align="center">⬇️</td></tr>
<tr>
<td align="center" bgcolor="#ffedd5">

☁️ **AMAZON DYNAMODB**

</td>
</tr>
<tr><td align="center">⬇️</td></tr>
<tr>
<td align="center" bgcolor="#dcfce7">

📋 **CREATE STUDENTS TABLE**<br/>
Partition Key: student_id

</td>
</tr>
<tr><td align="center">⬇️</td></tr>
<tr>
<td align="center" bgcolor="#dbeafe">

➕ **INSERT STUDENT RECORDS**<br/>
PutItem

</td>
</tr>
<tr><td align="center">⬇️</td></tr>
<tr>
<td align="center" bgcolor="#fef3c7">

🔍 **RETRIEVE STUDENT RECORDS**<br/>
GetItem / Query / Scan

</td>
</tr>
<tr><td align="center">⬇️</td></tr>
<tr>
<td align="center" bgcolor="#fce7f3">

✏️ **UPDATE STUDENT DETAILS**<br/>
UpdateItem

</td>
</tr>
<tr><td align="center">⬇️</td></tr>
<tr>
<td align="center" bgcolor="#fee2e2">

🗑️ **DELETE STUDENT RECORD**<br/>
DeleteItem

</td>
</tr>
<tr><td align="center">⬇️</td></tr>
<tr>
<td align="center" bgcolor="#dcfce7">

✅ **VERIFY DATABASE CHANGES**

</td>
</tr>
</table>

</div>

## 🧰 4. AWS Services Used

| AWS Service / Feature | Purpose |
|---|---|
| 🟠 **Amazon DynamoDB** | Stores and manages student records. |
| 🔑 **Partition Key** | Uniquely identifies each student item. |
| 🖥️ **AWS Management Console** | Used to create tables and perform database operations. |
| 🔐 **AWS IAM** | Controls access to DynamoDB resources. |

## ⚙️ 5. Implementation — Step by Step

### Step 1: Create a DynamoDB Table

1. Sign in to the AWS Management Console.
2. Open **Amazon DynamoDB**.
3. Select **Tables**.
4. Click **Create table**.
5. Enter Table name: `Students`.
6. Enter Partition key: `student_id`.
7. Select data type: `Number`.
8. Keep the default settings for this practical.
9. Click **Create table**.
10. Wait until the table status becomes Active.

### 📸 Create Table Screenshot

<div align="center">

<img width="1917" height="1078" alt="Screenshot 2026-12-28 161432" src="https://github.com/user-attachments/assets/0b4cce5d-fc15-46a9-b295-e264c106ff8a" />


**Figure 2: Successfully Created Students DynamoDB Table**

</div>

### Step 2: Insert Student Records

1. Open the `Students` table.
2. Select **Explore table items**.
3. Click **Create item**.
4. Add the student attributes.
5. Enter the student details.
6. Click **Create item** to save the record.

**Example Student Record:**

```json
{
  "student_id": 101,
  "student_name": "Tushar",
  "student_address": "Pune",
  "student_age": 20,
  "student_qualification": "MCA"
}
```

You can insert multiple student records using different `student_id` values.

### 📸 Insert Record Screenshot

<div align="center">

<img width="1917" height="1078" alt="Screenshot 2026-12-28 160440" src="https://github.com/user-attachments/assets/cd441b6c-27ee-460e-b0aa-dbe197009031" />


**Figure 3: Inserting Student Records into DynamoDB**

</div>

### Step 3: Retrieve Student Records

1. Open the `Students` table.
2. Select **Explore table items**.
3. Choose **Scan** to view all items, or use **Query** with a partition key value.
4. Enter the required `student_id` for Query.
5. Click **Run**.
6. Verify the retrieved student record.

**Example: GetItem operation**

```text
Operation: GetItem

Table Name: Students

Partition Key:
student_id = 101
```

**Example: Query operation**

```text
Key Condition:
student_id = 101
```

**Note:** GetItem retrieves one item using its complete primary key. Query retrieves items based on key conditions. Scan reads items across the table.

### Step 4: Update Student Record

1. Open the `Students` table.
2. Select **Explore table items**.
3. Find the student record.
4. Select the record to edit.
5. Modify the required attribute.
6. Click **Save changes**.

**Example Update:**

```text
student_id = 101

Old student_address = Pune

New student_address = Mumbai
```

### 📸 Update Record Screenshot

<div align="center">

<img width="1917" height="1078" alt="Screenshot 2026-12-28 160440" src="https://github.com/user-attachments/assets/ba268527-e9dd-485d-9e29-343edabe9176" />


**Figure 4: Updating Selected Student Record**

</div>

### Step 5: Delete Student Record

1. Open the `Students` table.
2. Select **Explore table items**.
3. Find the student record.
4. Select the record.
5. Click **Delete**.
6. Confirm the delete operation.
7. Verify that the selected record is removed.

**Example Delete Operation:**

```text
Table Name: Students

Partition Key:
student_id = 101

Operation: DeleteItem
```

### 📸 Delete Record Screenshot

<div align="center">

<img width="1917" height="1078" alt="Screenshot 2026-12-28 160311" src="https://github.com/user-attachments/assets/7de71d69-d8cf-43d8-b1cf-9f9f464bfba9" />


<img width="1917" height="1078" alt="Screenshot 2026-12-28 160910" src="https://github.com/user-attachments/assets/5f5e3aae-967d-4017-b301-b0dade394653" />


**Figure 5: Successfully Deleted Student Record**

</div>

## 🖥️ 6. DynamoDB Operations Summary

| Operation | DynamoDB Operation | Purpose |
|---|---|---|
| Create Table | CreateTable | Creates Students table |
| Insert Record | PutItem | Adds student details |
| Retrieve Record | GetItem | Retrieves one student |
| Retrieve Multiple | Query / Scan | Finds student records |
| Update Record | UpdateItem | Modifies student details |
| Delete Record | DeleteItem | Removes selected student |

## 📸 7. Practical Screenshots

<div align="center">

<img width="1917" height="1078" alt="Screenshot 2026-12-28 160947" src="https://github.com/user-attachments/assets/118d23bf-bf40-4d76-9fc3-95dbb7c33d20" />

**Figure 6: Student Records in DynamoDB**

</div>

## 🔁 8. Complete Working Flow

| No. | Operation | Result |
|---:|---|---|
| 1 | Create `Students` table | Table created |
| 2 | Define `student_id` partition key | Primary key configured |
| 3 | Insert student records | Records stored |
| 4 | Retrieve student records | Records displayed |
| 5 | Update selected record | Student details modified |
| 6 | Delete selected record | Record removed |

## 🔒 9. Security Considerations

- 🔐 Use IAM permissions to control DynamoDB access.
- 🛡️ Follow the principle of least privilege.
- 🔑 Keep AWS credentials private.
- 📊 Monitor DynamoDB usage and billing.
- 🧹 Delete unused tables after completing the practical.
- ☁️ Use backups when important data must be protected.

## 🧹 10. Resource Cleanup

To avoid unnecessary AWS charges:

1. Open the DynamoDB console.
2. Select the `Students` table.
3. Review the table and its data.
4. Delete the table if it is no longer required.
5. Review backups and other billable resources.
6. Check AWS Billing and Cost Management.

## 📚 11. Learning Outcomes

After completing this practical, the following concepts are demonstrated:

- Understanding Amazon DynamoDB.
- Understanding NoSQL databases.
- Creating a DynamoDB table.
- Defining a partition key.
- Inserting student records using PutItem.
- Retrieving records using GetItem, Query, and Scan.
- Updating records using UpdateItem.
- Deleting records using DeleteItem.
- Managing database items through AWS Console.

## 💼 12. Skills Demonstrated

<p align="center">
  <img src="https://img.shields.io/badge/AWS-DynamoDB-blue" />
  <img src="https://img.shields.io/badge/NoSQL-Database-purple" />
  <img src="https://img.shields.io/badge/CRUD-Operations-green" />
  <img src="https://img.shields.io/badge/AWS_IAM-Security-orange" />
</p>

- Amazon DynamoDB Table Management
- NoSQL Database Operations
- Partition Key Configuration
- CRUD Operations
- AWS Management Console
- Basic Cloud Database Management

## 📁 13. Project Folder Structure

```text
aws-dynamodb-student-management/
│
├── README.md
│
└── screenshots/
    ├── 01-create-table.png
    ├── 02-insert-record.png
    ├── 03-update-record.png
    ├── 04-delete-record.png
    └── 05-student-records-output.png
```

## 🏁 14. Conclusion

In this practical, I successfully created a Student Management table using Amazon DynamoDB and defined `student_id` as the partition key.

I performed essential database operations, including inserting, retrieving, updating, and deleting student records.

This practical demonstrates basic NoSQL database management and hands-on experience with Amazon DynamoDB using the AWS Management Console.

---

---

<div align="center">

# ⭐ AWS CLOUD COMPUTING PRACTICAL PORTFOLIO

### 🚀 Hands-on AWS Projects | Cloud Computing | Linux | Database Management

**👨‍💻 Author: Tushar Thorat**

<p>
  <img src="https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-Administration-black?logo=linux&logoColor=white" />
  <img src="https://img.shields.io/badge/EC2-Compute-orange?logo=amazonec2&logoColor=white" />
  <img src="https://img.shields.io/badge/S3-Storage-green?logo=amazons3&logoColor=white" />
  <img src="https://img.shields.io/badge/Lambda-Serverless-orange?logo=awslambda&logoColor=white" />
  <img src="https://img.shields.io/badge/DynamoDB-NoSQL-blue?logo=amazondynamodb&logoColor=white" />
</p>

---

### 📂 Completed AWS Practical Assignments

| No. | Project | Technologies |
|---|---|---|
| 01 | Serverless Website Hosting | S3, Lambda, IAM |
| 02 | Linux Web Server Deployment | EC2, Linux, Apache, Security Groups |
| 03 | Student Management System | DynamoDB, NoSQL, CRUD Operations |

---

### 💼 Technical Skills

- Amazon Web Services (AWS)
- Amazon EC2 Instance Management
- Amazon S3 Bucket Management
- AWS Lambda & Function URLs
- Amazon DynamoDB & CRUD Operations
- IAM Roles and Permissions
- Linux Server Administration
- Apache Web Server
- Networking & Security Groups
- Cloud Computing Fundamentals

---

### 🎯 Career Objective

Aspiring AWS Cloud / IT Support Professional seeking an opportunity to apply practical knowledge of AWS services, Linux administration, cloud infrastructure, and troubleshooting while continuously developing technical skills.

---

### 🔗 Connect With Me

**GitHub:**  https://github.com/tusharthorat260-dot

---

*Learning • Building • Practicing • Growing in Cloud Computing*

**Thank You!**

</div>
