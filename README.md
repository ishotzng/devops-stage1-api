# DevOps Stage 1 API 🚀

## 📌 Overview

This project is a simple REST API built using Node.js and Express.js and deployed on an AWS EC2 instance. It is part of a DevOps Stage 1 task demonstrating API development, deployment, and reverse proxy configuration using Nginx and process management using PM2.

---

## 🌍 Live Deployment

Base URL:

```
http://54.186.74.187/
```

---

## 📡 API Endpoints

### 1. `GET /`

Returns a simple message confirming the API is running.

**Response:**
```json
{ "message": "API is running" }
```

---

### 2. `GET /health`

Returns the health status of the API.

**Response:**
```json
{ "message": "healthy" }
```

---

### 3. `GET /me`

Returns personal information of the developer.

**Response:**
```json
{
  "name": "Kelv Hanson",
  "email": "kelvhanson@gmail.com",
  "github": "https://github.com/ishotzng"
}
```

---

## ⚙️ Tech Stack

- Node.js
- Express.js
- AWS EC2 (Ubuntu Server)
- Nginx (Reverse Proxy)
- PM2 (Process Manager)
- Git & GitHub (Version Control)

---

## 🏗️ Architecture

```
Client Request → Nginx (Port 80) → Node.js App (Port 3000)
```

---

## 🚀 Deployment Steps Summary

1. Provision AWS EC2 instance
2. Install Node.js and dependencies
3. Build Express API
4. Run application with PM2
5. Configure Nginx reverse proxy
6. Push code to GitHub repository

---

## 📦 How to Run Locally

```bash
git clone https://github.com/ishotzng/devops-stage1-api.git
cd devops-stage1-api
npm install
node index.js
```

---

## 👨‍💻 Author

- **Name:** Kelv Hanson
- **Email:** kelvhanson@gmail.com
- **GitHub:** https://github.com/ishotzng

---

## ✅ Status

✔ API Working &nbsp;|&nbsp; ✔ Deployed on AWS &nbsp;|&nbsp; ✔ Nginx Configured &nbsp;|&nbsp; ✔ PM2 Running &nbsp;|&nbsp; ✔ GitHub Pushed
