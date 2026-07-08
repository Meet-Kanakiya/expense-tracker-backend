# 💰 Expense Tracker Backend

Backend API for the Expense Tracker application built with **Node.js**, **Express.js**, and **MongoDB**.

## 🚀 Features

- 🔐 JWT Authentication
- 📧 Email OTP Verification
- 👤 User Registration & Login
- 🔑 Forgot Password with OTP
- 💸 Add, Update & Delete Expenses
- 📊 Expense Reports
- ☁️ MongoDB Database
- 🌐 REST API
- 🔒 Password Hashing using bcrypt

## 🛠️ Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- bcrypt
- Nodemailer
- dotenv
- CORS

## 📂 Project Structure

```
expense-tracker-backend/
│
├── models/
├── routes/
├── middleware/
├── utils/
├── .env
├── index.js
├── package.json
└── README.md
```

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/Meet-Kanakiya/expense-tracker-backend.git
```

### Go to Project

```bash
cd expense-tracker-backend
```

### Install Dependencies

```bash
npm install
```

### Create .env File

```env
PORT=5000
MONGODB_URI=YOUR_MONGODB_URI
JWT_SECRET=YOUR_SECRET_KEY
EMAIL_USER=YOUR_EMAIL
EMAIL_PASS=YOUR_EMAIL_PASSWORD
CLIENT_URL=YOUR_FRONTEND_URL
```

### Run Server

```bash
npm start
```

or

```bash
node index.js
```

---

# API Endpoints

## Authentication

| Method | Endpoint |
|--------|----------|
| POST | /api/register |
| POST | /api/login |
| POST | /api/verify-otp |
| POST | /api/forgot-password |
| POST | /api/verify-forgot-otp |
| POST | /api/reset-password |

## Expenses

| Method | Endpoint |
|--------|----------|
| GET | /api/expenses |
| POST | /api/expenses |
| PUT | /api/expenses/:id |
| DELETE | /api/expenses/:id |

## Deployment

**Backend (Render)**

Add Environment Variables before deployment.

## Author

**Meet Kanakiya**

GitHub:
https://github.com/Meet-Kanakiya

---

⭐ If you like this project, don't forget to Star the repository.
