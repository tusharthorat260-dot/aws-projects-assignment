# ASSIGNMENT NUMBER - 03

# ☁️ AWS DYNAMODB STUDENT MANAGEMENT SYSTEM

### 🚀 Student Records Management using Amazon DynamoDB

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

<div align="center">

```text
       👨‍💻 USER / ADMIN
              |
              | AWS Management Console
              |
              ▼
       ☁️ AMAZON DYNAMODB
              |
       📋 STUDENTS TABLE
              |
        🔑 student_id
        (Partition Key)
              |
      ┌───────┼────────┐
      |       |        |
      ▼       ▼        ▼
    INSERT  RETRIEVE  UPDATE
      |       |        |
      └───────┼────────┘
              |
              ▼
          🗑️ DELETE
              |
              ▼
       ✅ RECORD MANAGEMENT
```

**Figure 1: AWS DynamoDB Student Management Architecture**

</div>

### 🔄 Architecture Flow

<div align="center">

<table>
<tr>
<td align="center" bgcolor="#dbeafe">

👨‍💻 <b>USER / ADMIN</b>

</td>
</tr>
<tr><td align="center">⬇️ AWS Console</td></tr>
<tr>
<td align="center" bgcolor="#ede9fe">

☁️ <b>AMAZON DYNAMODB</b>

</td>
</tr>
<tr><td align="center">⬇️ Select Table</td></tr>
<tr>
<td align="center" bgcolor="#ffedd5">

📋 <b>STUDENTS TABLE</b><br/>
Partition Key: student_id

</td>
</tr>
<tr><td align="center">⬇️ Perform Operations</td></tr>
<tr>
<td align="center" bgcolor="#dcfce7">

➕ INSERT | 🔍 RETRIEVE<br/>
✏️ UPDATE | 🗑️ DELETE

</td>
</tr>
<tr><td align="center">⬇️ Database Changes</td></tr>
<tr>
<td align="center" bgcolor="#dbeafe">

✅ <b>STUDENT RECORDS MANAGED</b>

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

<div align="center">

