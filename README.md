# MERN CI/CD Pipeline Project 🚀

A full-stack MERN (MongoDB, Express, React, Node.js) application integrated with Docker for containerization and prepared for CI/CD pipeline automation.

## 📌 Project Overview

This project demonstrates how a full-stack application can be built, containerized, and deployed using DevOps practices. The frontend and backend are developed separately and communicate through REST APIs.

The goal of this project is to understand:

* Application deployment workflow
* Docker containerization
* Frontend-backend communication
* Version control with GitHub
* CI/CD pipeline preparation

---

## 🏗 Architecture

```text
Developer → GitHub → Docker Build → Docker Containers → Application Running
```

Flow:

1. Frontend sends API requests to backend.
2. Backend processes requests and sends response.
3. Docker builds images for both frontend and backend.
4. Containers run independently.
5. Application becomes portable and deployable anywhere.

---

## 🛠 Tech Stack

### Frontend

* React.js

### Backend

* Node.js
* Express.js

### DevOps Tools

* Docker
* Git
* GitHub

### Operating System

* Windows
* WSL2

---

## 📂 Project Structure

```bash
mern-cicd-project/
│── frontend/
│   ├── src/
│   ├── public/
│   ├── Dockerfile
│   └── package.json
│
│── backend/
│   ├── server.js
│   ├── Dockerfile
│   └── package.json
│
└── README.md
```

---

## ⚙️ Setup Instructions

### Clone Repository

```bash
git clone https://github.com/Pratik-dev07/mern-cicd-pipeline.git
cd mern-cicd-pipeline
```

---

## Backend Setup

```bash
cd backend
npm install
node server.js
```

Backend runs on:

```text
http://localhost:5000
```

---

## Frontend Setup

```bash
cd frontend
npm install
npm start
```

Frontend runs on:

```text
http://localhost:3000
```

---

## 🐳 Docker Setup

### Build Backend Image

```bash
cd backend
docker build -t backend-app .
docker run -d -p 5000:5000 backend-app
```

---

### Build Frontend Image

```bash
cd frontend
docker build -t frontend-app .
docker run -d -p 3001:3000 frontend-app
```

---

## 🔥 Features

* Full-stack MERN application
* REST API integration
* Dockerized frontend and backend
* Containerized deployment
* Port mapping
* Version control with GitHub
* DevOps workflow simulation

---

## 🚧 Challenges Faced

* Docker installation and WSL setup
* Port conflicts during frontend deployment
* Dockerfile naming issues
* Backend API connection setup
* Container debugging

---

## 📚 Learning Outcomes

Through this project, I learned:

* Docker image creation
* Docker container management
* Port mapping in Docker
* Frontend-backend integration
* GitHub project management
* Deployment troubleshooting

---

## 🔮 Future Improvements

* Add Jenkins CI/CD pipeline
* Add Docker Compose
* Deploy on AWS EC2
* Add Nginx reverse proxy
* Implement monitoring with Prometheus & Grafana

---

## 👨‍💻 Author

**Pratik Singare**
GitHub: https://github.com/Pratik-dev07
LinkedIn : www.linkedin.com/in/pratik-singare-a0065a204


GitHub: https://github.com/Pratik-dev07
LinkedIn: Add your LinkedIn URL here
