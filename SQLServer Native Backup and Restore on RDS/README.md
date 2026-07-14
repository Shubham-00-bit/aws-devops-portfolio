# AWS RDS SQL Server Native Backup and Restore using Amazon S3

## Overview

This project demonstrates how to perform native backup and restore operations on an Amazon RDS SQL Server instance using Amazon S3.

The goal was to understand how SQL Server native backups work in AWS without using EC2 or manual file transfers. The project covers the complete setup, including IAM permissions, Option Groups, S3 integration, and executing backup and restore operations using SQLCMD from a Linux machine.

---

## Technologies Used

- Amazon RDS (SQL Server Express 2019)
- Amazon S3
- AWS IAM
- SQLCMD
- Arch Linux
- AWS CLI

---

## Architecture

```
+---------------------+
|  Linux (SQLCMD)     |
+----------+----------+
           |
           |
           v
+---------------------+
| Amazon RDS          |
| SQL Server Express  |
+----------+----------+
           |
           |
 SQLSERVER_BACKUP_RESTORE
           |
           |
     IAM Role
           |
           |
           v
+---------------------+
| Amazon S3 Bucket    |
| TestDB.bak          |
+---------------------+
```

---

## Features

- Native SQL Server backup to Amazon S3
- Native restore from Amazon S3
- IAM Role integration
- Secure access using RDS Option Groups
- Backup monitoring using RDS task status
- Restore verification using SQL queries

---

## Project Structure

```
.
├── README.md
├── screenshots/
│   ├── architecture.png
│   ├── option-group.png
│   ├── iam-role.png
│   ├── backup-success.png
│   ├── s3-backup.png
│   ├── restore-success.png
│   └── data-verification.png
└── scripts/
    ├── backup.sql
    ├── restore.sql
    └── check-status.sql
```

---

## AWS Resources Created

- Amazon RDS SQL Server Express Instance
- Amazon S3 Bucket
- IAM Role for RDS
- IAM Policy for S3 Access
- RDS Option Group
- SQLSERVER_BACKUP_RESTORE Option

---

## Setup

### 1. Create an RDS SQL Server instance

Create a SQL Server Express instance from Amazon RDS.

---

### 2. Create an S3 bucket

Example:

```
shubham-sqlserver-backup-demo
```

---

### 3. Create an IAM Role

Allow Amazon RDS to assume the role.

Attach an S3 policy that allows:

- ListBucket
- GetObject
- PutObject

for the backup bucket.

---

### 4. Create an Option Group

Create an Option Group compatible with the SQL Server version.

Add:

```
SQLSERVER_BACKUP_RESTORE
```

Associate the IAM Role with this option.

Attach the Option Group to the RDS instance.

---

## Creating the Sample Database

```sql
CREATE DATABASE TestDB;
GO

USE TestDB;
GO

CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    Name VARCHAR(50),
    Salary INT
);

INSERT INTO Employees
VALUES
(1,'Shubham',60000);
```

---

## Backup Command

```sql
EXEC msdb.dbo.rds_backup_database
    @source_db_name='TestDB',
    @s3_arn_to_backup_to='arn:aws:s3:::your-bucket/TestDB.bak',
    @overwrite_S3_backup_file=1;
```

---

## Check Backup Status

```sql
EXEC msdb.dbo.rds_task_status
    @db_name='TestDB';
```

Wait until the lifecycle becomes:

```
SUCCESS
```

---

## Restore Command

```sql
EXEC msdb.dbo.rds_restore_database
    @restore_db_name='TestDB_Restored',
    @s3_arn_to_restore_from='arn:aws:s3:::your-bucket/TestDB.bak';
```

---

## Check Restore Status

```sql
EXEC msdb.dbo.rds_task_status
    @db_name='TestDB_Restored';
```

Wait until the lifecycle becomes:

```
SUCCESS
```

---

## Verify the Restored Data

```sql
USE TestDB_Restored;

SELECT *
FROM Employees;
```

Expected output:

```
EmployeeID   Name      Salary
--------------------------------
1            Shubham   60000
```

---

## Challenges Faced

During development I ran into a few issues that required troubleshooting.

- RDS Option Group remained in "Pending Apply" after being attached.
- SQL Server native backup initially failed because it overlapped with the automated RDS backup window.
- Configuring the IAM trust relationship correctly for Amazon RDS.
- Understanding how RDS native backup differs from standard SQL Server backup on self-managed servers.

Working through these issues helped me better understand how Amazon RDS manages SQL Server backups internally.

---

## What I Learned

- Configuring native SQL Server backup on Amazon RDS
- Using IAM Roles instead of access keys
- Managing RDS Option Groups
- Monitoring long-running database tasks
- Integrating Amazon S3 with SQL Server
- Troubleshooting AWS service configuration issues

---

## Future Improvements

- Automate backups using EventBridge and Lambda
- Store backup metadata in DynamoDB
- Add CloudWatch monitoring and alerts
- Automate restore testing
- Create Infrastructure as Code using Terraform

---

## Author

Shubham K. Ahirrao

LinkedIn: www.linkedin.com/in/shubhamahirrao
