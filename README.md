
# 📚 Admin-Only Library Management System

A full-fledged **Admin Dashboard for Library Management**, built using **MongoDB**, **Express.js**, **Node.js**, and **HTML/CSS/JavaScript**.  
It features complete control over books, user tracking, issue/return operations, fine payments via **UPI QR code**, and a live **analytics dashboard**.

---

## 🚀 Features

### 📘 Book Management
- Add, edit, and delete books
- Categorize books by title, author, or genre
- Live search and filtering

### 🔄 Issue & Return System
- Admin can issue/return books
- Tracks due dates and return logs
- Shows all currently borrowed books

### 💰 Fine Collection via UPI
- Auto-calculates fine based on overdue days
- Displays dynamic **UPI QR Code** for payment
- Fine status marked as **paid/unpaid**

### 📊 Analytics Dashboard
- Total number of books, issued books, returned books, and total fine collected
- Beautiful UI with live stats for admin

### 🔐 Admin-Only Access
- Only admins can log in and access the full system
- Expandable to multiple roles (student/faculty)

---

## 🛠️ Tech Stack

| Layer       | Technology            |
|-------------|------------------------|
| Frontend    | HTML, CSS, JavaScript |
| Backend     | Node.js, Express.js   |
| Database    | MongoDB + Mongoose    |
| Authentication | JWT + Bcrypt (optional) |
| Payment     | UPI QR Code (dynamic) |
| Hosting     | Firebase (optional)   |

---

## 📸 Screenshot – Admin Dashboard

![Admin Dashboard](https://github.com/rithvikchandan/LIBRARY-MANAGMENT/blob/main/Screenshot%202025-05-09%20091248.png?raw=true)

---

## ⚙️ Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/rithvikchandan/LIBRARY-MANAGMENT.git
cd LIBRARY-MANAGMENT
````

### 2. Install backend dependencies

```bash
cd backend
npm install
```

### 3. Configure the backend

Create or update `backend/.env` with your MongoDB connection string and a private JWT secret:

```env
PORT=3000
MONGODB_URI=your_mongodb_uri
JWT_SECRET=your_secret_key
```

### 4. Start the backend server

```bash
cd backend
node server.js
```

### 5. Open the frontend

Open `dashboard.html` in a browser to preview the library dashboard. The current frontend demo stores its sample data in browser local storage; its pages do not yet call the MongoDB API.

---

## 📂 Folder Structure

```
📁 LIBRARY-MANAGEMENT
├── 📁 backend
│   ├── package.json
│   ├── server.js
│   └── .env
├── dashboard.html
├── books.html
├── members.html
├── transactions.html
├── fines.html
├── reports.html
├── settings.html
└── README.md
```

---

## 🙌 Developed By

Mahindra University


---

## 📄 License

This project is licensed under the **MIT License**.

```

