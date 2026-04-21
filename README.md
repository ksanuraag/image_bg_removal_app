# Image Background Removal App

A full-stack web application that allows users to upload images and automatically remove backgrounds using an AI-powered backend.

---

## Overview

This project is built using a **monorepo architecture**, combining both frontend and backend in a single repository for easier development and deployment.

* Upload an image
* Process it using AI-based background removal
* Download the processed image

---

## 🛠️ Tech Stack

### 🔹 Frontend

* React.js
* HTML, CSS, JavaScript
* Axios (API communication)

### 🔹 Backend

* Django
* Django REST Framework
* Python
* AI Model (Background Removal)

---

## 📁 Project Structure

```
image-bg-removal/
├── backend/     # Django backend (API + image processing)
├── frontend/    # React frontend (UI)
└── README.md
```

---

## ⚙️ Installation & Setup

### 🔸 1. Clone the Repository

```
git clone https://github.com/yourusername/image-bg-removal.git
cd image-bg-removal
```

---

### 🔸 2. Backend Setup (Django)

```
cd backend
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Backend runs on:
👉 http://127.0.0.1:8000/

---

### 🔸 3. Frontend Setup (React)

Open a new terminal:

```
cd frontend
npm install
npm start
```

Frontend runs on:
👉 http://localhost:3000/

---

## 🔗 API Integration

Make sure the frontend is connected to backend:

Example:

```
http://localhost:8000/api/remove-bg/
```

---

## ✨ Features

* Upload image from device
* Automatic background removal
* Fast processing using AI
* Download processed image
* Clean and responsive UI

---

## 🔒 Security & Handling

* Validates uploaded files
* Handles large image processing safely
* Prevents invalid file uploads

---

## 📸 Future Improvements

* Drag & drop upload
* User authentication
* Image history
* Cloud storage integration (AWS S3)
* Deploy with Docker

---

## 🌐 Deployment (Planned)

* Backend: Render / AWS
* Frontend: Vercel / Netlify

---

## 👨‍💻 Author

**Anuraag K S**
Python Developer | Django | React

---

## ⭐ Show Your Support

If you like this project, give it a ⭐ on GitHub!
