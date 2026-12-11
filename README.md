# 🍔 Online Food Ordering System using AWS EC2

## 📌 Project Overview

This project is an Online Food Ordering System hosted on AWS EC2 using the LEMP Stack.

Customers can enter their details, select food items, choose the quantity, provide a delivery address, and place an order. All order details are stored in a MySQL database.

## 🛠️ Technologies Used

- AWS EC2
- Ubuntu Linux
- Nginx Web Server
- PHP
- MySQL Database
- HTML
- CSS

## ✨ Project Features

- Customer registration details
- Food item selection
- Quantity selection
- Delivery address
- Payment method selection
- Automatic total price calculation
- Order confirmation message
- Store orders in MySQL database

## 🏗️ Project Architecture

```text
Customer
   |
   v
Web Browser
   |
   v
AWS EC2 Instance
   |
   v
Nginx Web Server
   |
   v
PHP Application
   |
   v
MySQL Database
   |
   v
Save Customer Orders
```

## 📂 Project Structure

```text
Online-Food-Ordering-System/
│
├── index.php
├── order.php
├── db.php
└── README.md
```

## ⚙️ Installation and Deployment

### Step 1: Launch EC2 Instance

- Launch an Ubuntu EC2 instance.
- Configure the security group.
- Allow SSH (22), HTTP (80), and HTTPS (443).

### Step 2: Connect to EC2

```bash
ssh -i mykey.pem ubuntu@YOUR-PUBLIC-IP
```

### Step 3: Update Ubuntu

```bash
sudo apt update && sudo apt upgrade -y
```

### Step 4: Install LEMP Stack

```bash
sudo apt install nginx mysql-server php-fpm php-mysql -y
```

Start services:

```bash
sudo systemctl enable --now nginx
sudo systemctl enable --now mysql
sudo systemctl enable --now php8.3-fpm
```

Replace the PHP version if required.

### Step 5: Create MySQL Database

```sql
CREATE DATABASE food_order_db;
```

Create the `orders` table and database user as described in the application setup.

### Step 6: Create Project Directory

```bash
sudo mkdir -p /var/www/html/food-order
```

Upload the project files into this directory.

### Step 7: Configure Database

Update `db.php` with your MySQL database name, username, and password.

Do not upload database credentials to GitHub.

### Step 8: Set Permissions

```bash
sudo chown -R ubuntu:www-data /var/www/html/food-order
sudo find /var/www/html/food-order -type d -exec chmod 750 {} \;
sudo find /var/www/html/food-order -type f -exec chmod 640 {} \;
```

### Step 9: Access the Website

Open your EC2 public IP in a browser:

```text
http://YOUR-PUBLIC-IP/food-order/
```

## 📚 What I Learned

- How to launch and connect to AWS EC2.
- How to install and configure the LEMP Stack.
- How to configure Nginx as a web server.
- How to connect PHP with MySQL.
- How to create a food ordering form.
- How to store customer orders in a database.
- How to deploy a web application on AWS EC2.

## 🚀 Future Improvements

- Add an admin dashboard.
- Display customer orders.
- Add food images and categories.
- Integrate an online payment gateway.
- Improve website design.

## 👨‍💻 Author

**Chinmay Kapadnis**

AWS | Linux | Cloud Computing | DevOps

---

⭐ Thanks for visiting my project!
