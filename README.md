# Library Management System


<img width="871" height="711" alt="Screenshot 2026-07-10 103858" src="https://github.com/user-attachments/assets/246b8266-54a8-4238-9c7f-59c1eeeab4b7" />
<img width="1211" height="862" alt="Screenshot 2026-07-10 152047" src="https://github.com/user-attachments/assets/6fa893e5-e840-49e7-bfa4-c4797a49da8d" />
<img width="1632" height="866" alt="Screenshot 2026-07-10 151757" src="https://github.com/user-attachments/assets/06554b03-6505-418c-b1d5-f06108f16a86" />
<img width="1542" height="683" alt="Screenshot 2026-07-09 164125" src="https://github.com/user-attachme<img width="1676" height="800" alt="Screenshot 2026-07-10 152206" src="https://github.com/user-attachments/assets/5c122a07-34e6-4814-820c-64d6e6fa07e0" />
nts/assets/ba811d58-cbfe-459a-8827-541574401b0a" />
<img width="1647" height="740" alt="Screenshot 2026-07-09 164016" src="https://github.com/user-attachments/assets/831e3b3e-1520-42f3-9538-afbede79a7cd" />
<img width="1681" height="881" alt="Screenshot 2026-07-09 163730" src="https://github.com/user-attachments/assets/2da19dea-a002-44fa-a11f-468454fe2d4b" />
<img width="1632" height="866" alt="login" src="https://github.com/user-attachments/assets/a85c0dae-9c42-4fc3-8d94-2e38111df86d" />

A web application built with **Node.js, Express, and MongoDB** on the backend, paired with a dynamic vanilla JavaScript frontend interface. This system provides user authentication through **JSON Web Tokens (JWT)** and a complete **CRUD (Create, Read, Update, Delete)** engine for cataloging books securely.

---

## 🚀 Features

* **User Authentication**: Secure user login with server-backed verification. Authentic sessions grant unique JWT access tokens stored client-side.
* **Protected Operations**: Automated route guards intercept unauthenticated traffic and force access validation before serving sensitive CRUD features.
* **Book Inventory Tracker**: Complete management cycle covering standard catalog ingestion, batch listing retrievals, and targeting specific books for deletion.
* **Persistent Sessions**: Automated configuration syncs matching state contexts via `localStorage` caches across page loads.

---

## 🛠️ Tech Stack

* **Frontend**: HTML5, Vanilla JavaScript (Fetch API), CSS3
* **Backend**: Node.js, Express.js
* **Database**: MongoDB (Object Mapping via Mongoose ODM architecture)
* **Security**: Token-Based Bearer Authentication Architecture (JWT)

---

## 📋 Prerequisites

Before setting up the environment locally, make sure you have installed:
* [Node.js](https://nodejs.org/) (v16.x or newer recommended)
* [MongoDB](https://www.mongodb.com/) (Local instance running at `mongodb://127.0.0.1:27017` or a cloud-hosted MongoDB Atlas URI)

---

## ⚙️ Getting Started

### 1. Structure the Project Files
Ensure your project files follow a structured workspace pattern:
```text
├── backend/
│   ├── index.js             # Express application root gateway
│   ├── models/              # Mongoose database resource entities
│   └── routes/              # Explicit route definitions
├── frontend/
│   ├── index.html           # Main administrative dashboard UI
│   ├── login.html           # User gateway authentication template
│   └── register.html        # Registration entry page template
└── .env                     # Backend configuration variables
```
# Navigate to the backend workspace
cd backend

# Ingest necessary runtime node components
npm install express mongoose jsonwebtoken bcryptjs dotenv cors

# Execute development cluster instances
node index.js

# Environment Setup
Create a .env file in the root directory:

> Code snippet

JWT_SECRET=your_super_secret_jwt_key_here

# To run in production mode
npm start

# To run in development auto-reload mode
npm run dev

# open your localhost:5000 in browser to see UI

### Owner  - muskan
