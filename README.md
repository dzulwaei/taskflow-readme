# taskflow-readme
```md
# TaskFlow - Fullstack Task Management System

## Project Title and Description
TaskFlow is a fullstack web application developed for Assignment 3: Final Fullstack Project.  
It allows users to register an account, log in securely, and manage their personal tasks through a user-friendly interface.

The system demonstrates the integration of:
- a **frontend application**
- a **backend API/server**
- a **persistent database**

This project was built to satisfy the course requirement of a complete fullstack application with connected frontend, backend, and database layers.

---

## Features Implemented

### Core Features
- User registration
- User login
- Create task
- View task list
- Update task
- Delete task
- View user profile

### Advanced Features
- Authentication using JWT
- Search tasks
- Filter tasks by status and priority
- Sort tasks by different fields
- Pagination for task list

### Frontend Features
- Form handling for register, login, and task management
- Loading state display
- Error handling display
- Protected routes for authenticated users
- Responsive and clean interface

### Backend Features
- RESTful API endpoints
- CRUD operations for tasks
- Validation for incoming requests
- HTTP status codes and proper responses
- Middleware for authentication and error handling

### Database Features
- Persistent storage using MongoDB Atlas
- User schema and Task schema
- Relationship between task and user

---

## Tech Stack Used

### Frontend
- React
- Vite
- React Router DOM
- Axios
- CSS

### Backend
- Node.js
- Express.js
- JWT (JSON Web Token)
- bcryptjs
- Morgan
- CORS
- dotenv

### Database
- MongoDB Atlas
- Mongoose

### Deployment
- Vercel (Frontend)
- Render (Backend)

---

## Setup Instructions

### Prerequisites
Before running this project, install the following software:
- Node.js
- npm
- Git
- VS Code
- MongoDB Atlas account

---

## API Endpoint Summary

### Authentication Endpoints
- `POST /api/auth/register` → Register a new user
- `POST /api/auth/login` → Login user
- `GET /api/auth/me` → Get current logged-in user

### Task Endpoints
- `GET /api/tasks` → Get all tasks with search, filter, sort, and pagination
- `POST /api/tasks` → Create new task
- `GET /api/tasks/:id` → Get a specific task
- `PUT /api/tasks/:id` → Update task
- `DELETE /api/tasks/:id` → Delete task

---

## How to Run the Project Locally

### 1. Clone the repositories
```bash
git clone https://github.com/dzulwaei/taskflow-backend.git
git clone https://github.com/dzulwaei/taskflow-frontend.git
```

### 2. Backend setup
```bash
cd taskflow-backend
npm install
```

Create a `.env` file and add:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
CLIENT_URL=http://localhost:5173
```

Run backend:
```bash
npm run dev
```

---

### 3. Frontend setup
```bash
cd taskflow-frontend
npm install
```

Create a `.env` file and add:

```env
VITE_API_URL=http://localhost:5000/api
```

Run frontend:
```bash
npm run dev
```

---

### 4. Open the application
Frontend:
```bash
http://localhost:5173
```

Backend:
```bash
http://localhost:5000
```

---

## Link to Deployed Project

### Frontend
[https://taskflow-frontend-beige.vercel.app](https://taskflow-frontend-beige.vercel.app)

### Backend
[https://taskflow-backend-3a0d.onrender.com](https://taskflow-backend-3a0d.onrender.com)

---

## Author
Muhammad Dzul Wa'ei Bin Mohd Amri

---

## Assignment Information
Assignment 3: Final Fullstack Project
```
