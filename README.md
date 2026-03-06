**College Management System**


A web-based application to manage college activities efficiently.<br>
It helps manage students, teachers, classes, attendance, and performance tracking.
---

# About

The **School Management System** is a web application designed to simplify and automate school management tasks.
It allows administrators, teachers, and students to interact through a single platform.

The system helps manage classes, track attendance, evaluate student performance, and improve communication between teachers and students.

---

# Features

### User Roles

The system supports three main users:

* Admin
* Teacher
* Student

Each role has its own dashboard and specific permissions.

### Admin Dashboard

Admin can:

* Add and manage students and teachers
* Create classes and subjects
* Manage user accounts

### Attendance Management

Teachers can:

* Mark students present or absent
* Track and manage attendance records

### Performance Tracking

Teachers can:

* Enter marks
* Provide feedback

Students can:

* View their marks
* Track academic performance

### Communication

Teachers and students can communicate through the system for better coordination.

---

# Technologies Used

**Frontend**

* React.js
* Material UI
* Redux

**Backend**

* Node.js
* Express.js

**Database**

* MongoDB

---

# Installation

Clone the repository:

git clone https://github.com/vaishnavilekawale/College_Management_System

Open the project folder and use two terminals.

---

# Backend Setup

cd backend
npm install

Create a `.env` file in the backend folder and add:

MONGO_URL = mongodb://127.0.0.1/smsproject
SECRET_KEY = your_secret_key

Start backend server:

npm start

Backend runs on:
http://localhost:5000

---

# Frontend Setup

cd frontend
npm install

Create a `.env` file in the frontend folder and add:

REACT_APP_BASE_URL=http://localhost:5000

Start frontend:

npm start

Frontend runs on:
http://localhost:3000

---

# Database Setup

You can use two options.

### Local MongoDB

Install MongoDB Community Server and Compass.

Connection string:

mongodb://127.0.0.1:27017/college_management

Use this as your MONGO_URL.

### MongoDB Atlas (Cloud)

Create a free cluster in MongoDB Atlas and use the connection string:

mongodb+srv://username:password@cluster-url/dbname

Add this to your `.env` file.

---

# Deployment

### Backend Deployment (Render)

Steps:

1. Push code to GitHub
2. Create a Web Service in Render
3. Add environment variables
4. Use start command:

npm start

---

### Frontend Deployment

You can deploy the frontend using:

* Netlify
* Vercel

Build command:

npm run build

Publish directory:

build

Add environment variable:

REACT_APP_BASE_URL=https://your-backend-url

---

# Conclusion

The **School Management System** helps automate school processes and manage academic records efficiently.
It improves communication between students, teachers, and administrators while making school management easier.

---
