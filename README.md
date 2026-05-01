# 🚀 AccessPortal
Developed by Kervin Philippe (TekProdige)

---

## 🧠 Overview

AccessPortal is a backend-first application designed to simulate real-world access control systems. It allows users to register, authenticate, and access resources based on their assigned roles (e.g., admin, user).

This project focuses on building secure backend systems with authentication, authorization, and protected routes, while also providing a minimal frontend interface.

---

## 🔐 Features

- User registration and login  
- Password hashing using bcrypt  
- JWT-based authentication  
- Role-based access control (RBAC)  
- Protected routes with middleware  
- Role-based authorization (admin vs user)  
- Modular backend architecture  

---

## 🧱 Tech Stack

### Backend
- Node.js  
- TypeScript  
- Express  
- JSON Web Tokens (JWT)  
- bcrypt  

### Frontend
- React (minimal UI)  

---

## 📁 Project Structure
```text
accessportal/
│
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   └── index.ts
│
├── frontend/
│   ├── src/
```


---

## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/access-portal.git
cd access-portal/backend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Run the server

```bash
npx ts-node-dev src/index.ts
```

### 4. Open in browser

```bash
http://localhost:3000
```


---

## 🚧 Future Improvements

- Refresh tokens
- Database integration (PostgreSQL)
- User role management UI
- Deployment (Docker / cloud)