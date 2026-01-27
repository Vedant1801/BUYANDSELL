# HBTU Buy & Sell Platform

**HBTU Buy & Sell** is a full-stack web application designed exclusively for **Harcourt Butler Technical University (HBTU) students**. The platform enables students to authenticate using their **official student ID**, list items for sale (old, new, or like-new), and interact with fellow students through a **real-time global chat system**.

The core idea behind this project is to create a **secure, student-only marketplace** within the university ecosystem, ensuring trust, authenticity, and ease of communication. By restricting access to verified students and integrating live chat using **Socket.IO**, the platform promotes safe peer-to-peer transactions and seamless interaction.

This project demonstrates practical implementation of **full‑stack development concepts**, including authentication, REST APIs, real-time communication, database modeling, and scalable frontend architecture.

---

## 🚀 Features

### 🔐 Student Authentication

* Login/Signup using **HBTU Student ID**
* **Email OTP verification using Nodemailer**
* OTP-based account validation for enhanced security
* Secure authentication system with JWT
* Only verified students can access the platform

### 🛒 Marketplace

* List items in categories:

  * 🟢 New
  * 🟡 Like New
  * 🔴 Old
* Product details:

  * Images
  * Price
  * Condition
  * Description
  * Seller details

### 💬 Global Chat System

* Real-time **global chat** using **Socket.IO**
* Student-to-student communication
* Live message updates without refresh

### 📦 Modular Architecture

* Separate **Frontend** and **Backend** folders
* Clean project structure
* Scalable design

---

## 🧠 Tech Stack

### Frontend

* React.js
* Tailwind CSS
* Axios
* Socket.IO Client

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT Authentication
* Socket.IO
* Cloudinary (for image uploads)

---

## 📁 Project Structure

```
BUYANDSELL/
│
├── Backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── socket/
│   ├── utils/
│   └── server.js
│
├── Frontend/
│   ├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   └── main.jsx
│
└── README.md
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/BUYANDSELL.git
cd BUYANDSELL
```

### 2️⃣ Backend Setup

```bash
cd Backend
npm install
```

Create `.env` file:

```
PORT=
MONGO_URI=your_mongodb_url
MTP_EMAIL=
SMTP_PASS=
EMAIL_FROM=
JWT_SECRET=your_secret
CLOUDINARY_CLOUD_NAME=xxx
CLOUDINARY_API_KEY=xxx
CLOUDINARY_API_SECRET=xxx
```

Run backend:

```bash
npm run dev
```

### 3️⃣ Frontend Setup

```bash
cd Frontend
npm install
npm run dev
```

---

## 🔄 Real-Time Chat Flow

* User connects via Socket.IO
* Server maintains socket connections
* Messages broadcast globally
* Live updates without page reload

---

## 🎯 Use Case

This platform is designed for:

* HBTU hostellers
* Day scholars
* Freshers
* Final year students

To exchange:

* Books
* Electronics
* Cycles
* Furniture
* Study material
* Daily-use items

---

## 🔒 Security

* JWT-based authentication
* Protected routes
* Role-based access ready
* Secure password hashing

---

## 📈 Future Enhancements

* 🔔 Notification system
* 💳 Payment gateway integration
* 📍 Location-based product filtering
* 🧾 Order history
* ⭐ Rating system
* 🤖 AI-based product recommendation

---

## 👨‍💻 Developer

**Vedant Gupta**
MCA Student, HBTU Kanpur
Full Stack Developer

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub and help the project grow!

---

## 📜 License

This project is for educational and academic use.
