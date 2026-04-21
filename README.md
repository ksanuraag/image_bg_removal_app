# Image Background Removal App

A full-stack web application that allows users to upload images and automatically remove backgrounds using an AI-powered backend.

---

## Overview

* Upload an image
* Backend processes it using AI
* Background is removed
* Result is stored and returned to user

---

## 🛠️ Tech Stack

### 🔹 Frontend

* React.js
* HTML, CSS, JavaScript
* Axios

### 🔹 Backend

* Django
* Django REST Framework
* Python
* AI Background Removal

---

## 📁 Project Structure

```bash
image-bg-removal/
├── backend/      # Django API + image processing
├── frontend/     # React UI
└── README.md
```

---

## ⚙️ Installation & Setup

### 🔸 Backend

```bash
cd backend
python -m venv venv

# Activate virtual environment
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

---

### 🔸 Frontend

```bash
cd frontend
npm install
npm start
```

---

## 🔗 API Example

```
POST /api/remove-bg/
```

---

## ✨ Features

* 📤 Upload images
* 🤖 AI-based background removal
* ☁️ Store images in AWS S3
* ⚡ Fast processing
* 📥 Download processed images
* 📱 Responsive UI

---

## ☁️ Deployment (AWS)

This project is deployed using **Amazon Web Services (AWS)** with both frontend and backend hosted on EC2 and file storage handled via S3.

### 🔹 Backend (EC2)

* Hosted on AWS EC2
* Configured with:

  * Gunicorn (WSGI server)
  * Nginx (reverse proxy)
* Handles API requests and AI processing

### 🔹 Frontend (EC2)

* React app is built and served from EC2
* Nginx is used to serve static frontend files

### 🔹 File Storage (S3)

* AWS S3 is used to store:

  * Uploaded images
  * Processed output images
* Provides scalable and reliable storage

---

## 🧠 Architecture

```
User → EC2 (Frontend - React via Nginx)
     → EC2 (Backend - Django API)
     → Process Image
     → Store in S3
     → Return Image URL
```

---

## 🔒 Security & Handling

* File validation before processing
* Secure API handling
* Safe storage using AWS S3

---

## 📈 Future Improvements

* User authentication
* Image history
* Drag & drop upload
* CloudFront (CDN) integration
* Docker-based deployment
* CI/CD pipeline

---

## 💬 Interview Explanation

> I developed a full-stack AI-based image background removal system using Django and React. Both frontend and backend are deployed on AWS EC2 instances with Nginx and Gunicorn. I integrated AWS S3 for storing uploaded and processed images, ensuring scalability and efficient file handling.

---

## 👨‍💻 Author

**Anuraag K S**
Python Developer | Django | React

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
