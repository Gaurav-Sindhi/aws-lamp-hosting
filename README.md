# 🚀 AWS LAMP Stack Hosting Project

## 📌 Overview

This project demonstrates deployment of a PHP application using the LAMP Stack on an AWS EC2 instance.

LAMP Stack includes:

* **Linux** (Ubuntu)
* **Apache**
* **MySQL**
* **PHP**

The application is hosted on an EC2 instance and accessed through the public IP address.

---

# 🧰 AWS Services Used

* Amazon EC2
* Security Groups

---

# 🛠️ Technologies Used

* Ubuntu Linux
* Apache2
* PHP
* MySQL
* AWS EC2

---

# 🏗️ Architecture

```text id="1lampreadme"
User
  ↓
AWS EC2 Instance (Ubuntu)
  ↓
Apache Web Server
  ↓
PHP Application
  ↓
MySQL Database
```

---

# ⚙️ Features

✅ LAMP Stack setup on AWS
✅ Apache web hosting
✅ PHP application deployment
✅ MySQL database installation
✅ Public web access using EC2 IP

---

# ⚙️ Installation Steps

## 1️⃣ Update Ubuntu Server

```bash id="2lampreadme"
sudo apt update && sudo apt upgrade -y
```

---

## 2️⃣ Install Apache

```bash id="3lampreadme"
sudo apt install apache2 -y
```

---

## 3️⃣ Install MySQL

```bash id="4lampreadme"
sudo apt install mysql-server -y
```

---

## 4️⃣ Install PHP

```bash id="5lampreadme"
sudo apt install php libapache2-mod-php php-mysql -y
```

---

## 5️⃣ Start Apache Service

```bash id="6lampreadme"
sudo systemctl start apache2
sudo systemctl enable apache2
```

---

# 🌐 Deployment

The PHP application was deployed successfully on the EC2 public IP.

Example Output:

```text id="7lampreadme"
LAMP Stack Application Deployed on AWS EC2
Project by Gaurav Narayani
```

---

# 📸 Screenshots

## 🔹 EC2 Instance Configuration

![EC2 Instance](Screenshots/Screenshot%202026-05-14%20191421.png)

---

## 🔹 EC2 Instance Connect / Ubuntu Server

![Ubuntu Server](Screenshots/Screenshot%202026-05-14%20191507.png)

---

## 🔹 LAMP Stack Application Running on AWS EC2

![LAMP App](Screenshots/Screenshot%202026-05-14%20191718.png)

---

# 📊 Results

✅ Successfully configured LAMP Stack on AWS EC2
✅ Apache web server running successfully
✅ PHP application deployed successfully
✅ Publicly accessible cloud-hosted application

---

# 💡 Key Learnings

* AWS EC2 setup
* Ubuntu server management
* Apache web server configuration
* PHP deployment
* MySQL installation
* Cloud application hosting

---

# 🚀 Future Improvements

* Add SSL/HTTPS using Let's Encrypt
* Add domain using Route53
* Configure Load Balancer
* Add Auto Scaling
* Containerize using Docker

---

# 📂 Project Structure

```text id="8lampreadme"
aws-lamp-hosting/
│── README.md
│── screenshots/
│     ├── Screenshot 2026-05-14 191421.png
│     ├── Screenshot 2026-05-14 191507.png
│     └── Screenshot 2026-05-14 191718.png
```

---

# 🔗 GitHub Commands

```bash id="9lampreadme"
cd "D:\AWS Projects\aws-lamp-hosting"

echo *.pem > .gitignore

git init
git add .
git commit -m "AWS LAMP Stack Hosting Project"

git branch -M main

git remote add origin https://github.com/Gaurav-Sindhi/aws-lamp-hosting.git

git push -u origin main
```

---

# 🎯 Interview Summary

> Built and deployed a LAMP Stack application on AWS EC2 using Ubuntu, Apache, MySQL, and PHP. Configured cloud-hosted web application infrastructure and public access through EC2.

---

# 👨‍💻 Author

**Gaurav Sindhi**

---
