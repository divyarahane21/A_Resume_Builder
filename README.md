# A_Resume_Builder
An AI-powered Resume Builder developed using Python (Flask) and MySQL that enables users to create professional ATS-friendly resumes with customizable templates and PDF export.
# 🤖 AI Resume Builder

## 📌 Project Overview

AI Resume Builder is a web-based application that helps users create professional and ATS-friendly resumes quickly and efficiently. The system allows users to enter their personal details, education, skills, work experience, certifications, and projects. AI-assisted content suggestions help improve resume quality, and users can preview and download their resumes as PDF files.

The application is designed to simplify resume creation for students, freshers, and job seekers.

This project was developed as a BCA Final Year Project.

---

## 🎯 Objectives

* To simplify professional resume creation.
* To generate ATS-friendly resumes.
* To provide AI-assisted content suggestions.
* To reduce the time required to build resumes.
* To allow users to download resumes in PDF format.

---

## 🛠️ Technologies Used

### Frontend

* HTML5
* CSS3
* JavaScript
* Bootstrap

### Backend

* Python (Flask)

### Database

* MySQL

### AI Integration

* OpenAI API (or any AI text generation service)

### Tools

* Visual Studio Code
* MySQL Workbench
* Git & GitHub

---

## ✨ Features

### 👤 User Module

* User Registration
* Secure Login & Logout
* Profile Management
* Add Personal Information
* Add Education Details
* Add Skills
* Add Projects
* Add Work Experience
* Add Certifications
* AI Resume Content Suggestions
* Resume Preview
* Download Resume as PDF
* Multiple Resume Templates

---

### 🔐 Admin Module

* Admin Login
* Dashboard
* Manage Users
* Manage Resume Templates
* Monitor Resume Generation
* View User Statistics

---

## 🤖 AI Features

* AI-generated Professional Summary
* AI-assisted Skills Suggestions
* AI-generated Project Descriptions
* AI Resume Improvement Tips
* ATS-Friendly Resume Formatting

---

## 🗄️ Database Details

**Database Name**

```sql
ai_resume_builder
```

### Main Tables

* admin
* users
* education
* experience
* skills
* projects
* certifications
* resumes

---

## 📂 Project Structure

```text
AI_Resume_Builder

│
├── app.py
├── config.py
├── database.sql
├── requirements.txt
│
├── templates/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── resume_builder.html
│   ├── preview.html
│   └── templates.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── generated_resumes/
│
└── README.md
```

---

## ⚙️ Installation Steps

### 1. Clone Repository

```bash
git clone https://github.com/your-username/AI_Resume_Builder.git
```

### 2. Open Project Folder

```bash
cd AI_Resume_Builder
```

### 3. Create Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

**Windows**

```bash
venv\Scripts\activate
```

### 5. Install Required Packages

```bash
pip install -r requirements.txt
```

### 6. Create Database

```sql
CREATE DATABASE ai_resume_builder;
```

Import the `database.sql` file into MySQL.

### 7. Configure AI API Key

Add your AI API key in the application configuration file.

### 8. Run the Application

```bash
python app.py
```

Open your browser:

```text
http://127.0.0.1:5000/
```

---

## 🔑 Login Details

### Admin

```text
Username: admin
Password: admin123
```

### User

Register a new account and log in using your credentials.

---

## 📊 System Workflow

```text
User Registration
        ↓
Login
        ↓
Enter Resume Details
        ↓
AI Suggests Content
        ↓
Preview Resume
        ↓
Download PDF Resume
```

---

## 📸 Screenshots

Include screenshots of:

* Home Page
* User Registration
* Login Page
* Dashboard
* Resume Builder Form
* Resume Preview
* PDF Download
* Admin Dashboard

---

## 🚀 Future Enhancements

* Multiple Modern Resume Templates
* AI Interview Preparation
* Grammar and Spell Checking
* Job Recommendation System
* LinkedIn Profile Import
* One-Click Resume Sharing
* Multi-Language Resume Support

---

## screenshotes
<img width="1917" height="755" alt="home page" src="https://github.com/user-attachments/assets/d56996af-a7db-4a90-87fd-14c19c5a1ea1" />
<img width="1917" height="880" alt="login page" src="https://github.com/user-attachments/assets/27caf93c-84ec-44fc-9228-84dc3fe6be8a" />
<img width="1917" height="852" alt="register page of user" src="https://github.com/user-attachments/assets/4721dec9-c979-4b67-87b4-8b07ba3e805d" />
<img width="1917" height="906" alt="dashboard" src="https://github.com/user-attachments/assets/32f702ee-4063-4fb9-b190-38ab7de9693d" />
<img width="1901" height="900" alt="create resume 1" src="https://github.com/user-attachments/assets/aedac1a4-bb42-457a-8b7a-34f4809e9491" />
<img width="1896" height="897" alt="create resume 2" src="https://github.com/user-attachments/assets/96738e68-b2df-4a9c-8878-c2eabd420a89" />
<img width="1901" height="912" alt="create resume 3" src="https://github.com/user-attachments/assets/2e75083a-6846-48b2-97a8-5ff6c6904591" />
<img width="1887" height="907" alt="created resume" src="https://github.com/user-attachments/assets/4e1a3a4a-66f2-4db4-8061-6ce262b536a9" />
<img width="1896" height="911" alt="created resume 2" src="https://github.com/user-attachments/assets/5be88e3c-3ac7-4145-a120-e368934c6293" />
<img width="1917" height="882" alt="downlode pdf" src="https://github.com/user-attachments/assets/0cfc8aaf-ebd7-40a3-8e1a-f06d53a692a4" />



## 👩‍💻 Developer

**Divya Rahane**

BCA Science Final Year Project

---

## 📄 License

This project is developed for educational purposes only.
