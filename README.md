# 🎓 AWS Hosted Virtual Classroom & Learning Platform

A cloud-based Virtual Classroom and Learning Management Platform developed using Flask and AWS services. The application provides a secure environment for students to register, log in, access learning materials, and manage educational content stored in the cloud.

---

## 🚀 Project Overview

The AWS Hosted Virtual Classroom Platform is a web-based learning system designed to demonstrate cloud deployment and modern web application development using AWS infrastructure.

The platform enables:

- User Registration & Authentication
- Secure Login System
- Session Management
- Cloud File Storage using Amazon S3
- MySQL Database Integration using Amazon RDS
- AWS EC2 Deployment
- Learning Material Management

This project showcases how cloud technologies can be integrated with Python Flask to create scalable and secure educational applications.

---

## 🏗️ System Architecture

```text
+------------------+
|  Student/Admin   |
+--------+---------+
         |
         v
+------------------+
| Flask Web App    |
| (AWS EC2)        |
+--------+---------+
         |
    +----+----+
    |         |
    v         v
+--------+ +--------+
| AWS S3 | | AWS RDS|
| Storage| | MySQL  |
+--------+ +--------+
```

---

## ✨ Features

### 👤 User Management
- Student Registration
- Secure Password Hashing
- Login Authentication
- Session Handling
- Logout Functionality

### ☁️ Cloud Storage
- Upload PDF Files
- Upload Images
- Store Learning Resources in Amazon S3
- Retrieve Available Learning Materials

### 🔒 Security Features
- Password Hashing using Werkzeug
- Session Timeout Management
- File Type Validation
- File Size Restrictions

### 📚 Learning Platform
- Access Study Materials
- Cloud-Based Content Delivery
- Responsive User Interface

---

## 🛠️ Technology Stack

### Frontend
- HTML5
- CSS3
- JavaScript
- Bootstrap

### Backend
- Python
- Flask

### Database
- MySQL
- Amazon RDS

### Cloud Services
- Amazon EC2
- Amazon S3
- Amazon RDS

### Libraries
- Flask
- Boto3
- PyMySQL
- Werkzeug

---

## 📂 Project Structure

```text
AWS-hosted-Virtual-Classroom-and-Learning-Platform/
│
├── Documentation/
│   └── Final document.pdf
│
├── static/
│   ├── main.js
│   ├── style.css
│   └── counter.js
│
├── templates/
│   ├── home.html
│   ├── register.html
│   ├── login.html
│   └── content.html
│
├── app.py
├── requirements.txt
└── README.md
```

---

## 🔄 Application Workflow

### Step 1: User Registration
Users create an account by providing credentials.

### Step 2: Authentication
Passwords are securely hashed and stored in Amazon RDS.

### Step 3: Login
Users authenticate using registered credentials.

### Step 4: Access Learning Content
Authenticated users can access learning materials.

### Step 5: File Upload
Authorized users can upload supported files to Amazon S3.

### Step 6: Content Retrieval
Files stored in S3 are displayed inside the platform.

---

## 📸 Application Pages

### 🏠 Home Page
Landing page providing platform information.

### 📝 Registration Page
New users can create accounts.

### 🔐 Login Page
Secure authentication system.

### 📚 Content Page
Displays uploaded educational resources and learning materials.

---

## ⚙️ AWS Services Used

### Amazon EC2
Hosts the Flask web application.

### Amazon S3
Stores educational resources, PDFs, and images.

### Amazon RDS
Stores user credentials and application data.

---

## 🔒 Security Implementation

- Password Hashing
- Session Timeout (15 Minutes)
- Restricted File Upload Types
- Maximum File Size Validation
- Secure User Authentication

---

## 📋 Installation Guide

### Clone Repository

```bash
git clone <repository-url>
cd AWS-hosted-Virtual-Classroom-and-Learning-Platform
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux/Mac

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure AWS Credentials

Update:

- S3 Bucket Name
- AWS Region
- RDS Host
- Database Credentials
- Secret Key

Inside `app.py`

### Run Application

```bash
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

---

## 🎯 Learning Outcomes

This project demonstrates:

- Cloud Computing Concepts
- AWS Service Integration
- Full Stack Web Development
- Database Connectivity
- Authentication Systems
- File Management in Cloud
- Web Application Deployment

---

## 🔮 Future Enhancements

- Video Lectures
- Live Virtual Classes
- Assignment Submission
- Student Dashboard
- Attendance Tracking
- Course Management
- Notifications System
- Role-Based Access Control
- Docker Deployment
- CI/CD Integration

---

## 👨‍💻 Developer

Developed as a Cloud Computing and Web Development Project using Flask and AWS Services.

---

## 📄 License

This project is intended for educational and learning purposes.
