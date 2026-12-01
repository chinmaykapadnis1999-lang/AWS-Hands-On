# 🚀 LAMP Stack Deployment on AWS EC2

## 📌 Project Overview

This project demonstrates the deployment of a **LAMP (Linux, Apache, MySQL/MariaDB, PHP) Stack** on AWS EC2 instances.

The objective is to install, configure, and integrate all LAMP components to host a dynamic PHP-based web application connected to a MySQL/MariaDB database.

The project is implemented on two different Linux distributions:

- Ubuntu
- Amazon Linux 2023

It also includes a PHP-based student registration form that allows users to add student records and view data dynamically from the database.

## 🎯 Project Objectives

- Launch and configure AWS EC2 instances.
- Connect to Linux servers using SSH.
- Install and configure Apache Web Server.
- Install PHP and MySQL/MariaDB.
- Create and manage databases, tables, and users.
- Establish PHP-to-MySQL database connectivity.
- Develop a dynamic student registration web application.
- Verify database operations through the web interface.

## 🏗️ Architecture

```text
             User / Web Browser
                     |
                     | HTTP Request
                     |
                Apache Server
                     |
                     | PHP Processing
                     |
                 PHP Script
                     |
                     | SQL Queries
                     |
                MySQL Database
                     |
                HTML Response
                     |
                 Web Browser

       All components hosted on AWS EC2
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud server hosting |
| Ubuntu | Linux operating system |
| Amazon Linux 2023 | Linux operating system |
| Apache | Web server |
| PHP | Server-side scripting |
| MySQL | Relational database |
| MariaDB | Database server |
| SSH | Remote server access |
| Linux Commands | Server administration |
| HTML | Web page structure |

## ☁️ AWS Infrastructure Setup

### Step 1: Launch EC2 Instances

Created two EC2 instances:

1. Ubuntu EC2 Instance
2. Amazon Linux 2023 EC2 Instance

**Security Group Configuration:**

| Port | Protocol | Purpose |
|---|---|---|
| 22 | SSH | Remote server access |
| 80 | HTTP | Web application access |

Connected to the instances using SSH.

**Ubuntu:**
```bash
ssh -i key.pem ubuntu@<public-ip>
```

**Amazon Linux:**
```bash
ssh -i key.pem ec2-user@<public-ip>
```

## ⚙️ LAMP Stack Installation

### Ubuntu Commands

```bash
sudo apt update

sudo apt install -y apache2

sudo apt install -y php libapache2-mod-php php-mysql

sudo apt install -y mysql-server

sudo systemctl enable --now apache2 mysql
```

### Amazon Linux 2023 Commands

```bash
sudo dnf update -y

sudo dnf install -y httpd

sudo dnf install -y php php-mysqlnd

sudo dnf install -y mariadb105-server

sudo systemctl enable --now httpd mariadb
```

## 🧪 PHP Configuration and Testing

Created a PHP information file to verify PHP integration with Apache.

```bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/info.php
```

Accessed the PHP test page:

```text
http://<EC2-Public-IP>/info.php
```

After successful verification, removed the PHP information file for security reasons.

```bash
sudo rm /var/www/html/info.php
```

## 🗄️ Database Configuration

Created a database named `demo` and a table named `students`.

```sql
CREATE DATABASE demo;

USE demo;

CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50)
);

INSERT INTO students (name)
VALUES ('Rahul'), ('Priya');

SELECT * FROM students;
```

Created a separate database user for PHP application connectivity.

```sql
CREATE USER 'appuser'@'localhost'
IDENTIFIED BY 'Pass@123';

GRANT ALL ON demo.* TO 'appuser'@'localhost';

FLUSH PRIVILEGES;
```

## 🔗 PHP and MySQL Integration

Created `index.php` to establish a database connection and retrieve student records.

The application performs three main operations:

1. Connects to the MySQL database.
2. Executes SQL queries.
3. Displays student names dynamically on the web page.

When accessing the application through a browser, student records are retrieved directly from the database.

## 🖥️ Student Registration Web Application

Developed a simple PHP-based web interface using HTML and PHP.

**Features:**

- Add new student records.
- Store student details in MySQL.
- Display all registered students.
- Retrieve records dynamically.
- Validate empty input fields.
- Use prepared statements for database insertion.

**Application URL:**

```text
http://<EC2-Public-IP>/form.php
```

## ✅ Database Verification

Verified the records directly from the database using:

```bash
sudo mysql -e "SELECT * FROM demo.students;"
```

Successfully verified that records submitted through the web application were stored in the database.

## 📸 Project Screenshots

Add your project screenshots in a folder named `screenshots`.

Recommended screenshots:

1. AWS EC2 Instances
2. Security Group Configuration
3. SSH Connection to Linux
4. LAMP Stack Installation
5. PHP Information Test Page
6. MySQL Database and Student Table
7. PHP Student Registration Form
8. Student Records Displayed in Browser

Example:

```text
LAMP-Stack-AWS/
│
├── README.md
│
└── screenshots/
    ├── ec2-instances.png
    ├── security-group.png
    ├── lamp-installation.png
    ├── database.png
    ├── php-application.png
    └── student-registration.png
```

## 📚 Key Learnings

Through this project, I gained practical experience in:

- AWS EC2 instance provisioning.
- Linux server administration.
- Ubuntu and Amazon Linux package management.
- Apache web server configuration.
- PHP installation and configuration.
- MySQL/MariaDB database management.
- SQL queries and database user permissions.
- PHP and MySQL connectivity.
- Hosting dynamic web applications on AWS.

## 🔮 Future Enhancements

- Configure a custom domain using Amazon Route 53.
- Enable HTTPS using SSL/TLS certificates.
- Implement application security improvements.
- Configure automated database backups.
- Deploy the application using separate web and database servers.
- Implement AWS monitoring using CloudWatch.

## 👨‍💻 Author

**Chinmay Kapadnis**

AWS Engineer | Cloud & DevOps Enthusiast

Interested in AWS Cloud, Linux Administration, DevOps, and Infrastructure Automation.

---

