# Graphura Hackathon Platform

Graphura Hackathon is a full-stack hackathon management platform that allows users to register, participate in hackathons, receive problem statements automatically, submit projects, and view results. The platform includes a complete authentication system, admin dashboard, cron jobs for scheduled tasks, and support for both free and paid hackathons.

---

## 🚀 Features

### 👤 User Features

* User Registration & Login
* Secure Authentication System
* Forgot Password / Reset Password
* Participate in Hackathons
* Access Problem Statements Automatically
* View Hackathon Results & Winners

### 🏆 Hackathon System

* Create Free and Paid Hackathons
* Automatic Problem Statement Release before Hackathon Start
* Project Submission by Participants
* Judges Evaluate Projects
* Admin Declares Winners

### 🛠 Admin Panel

* Admin Dashboard Analytics
* View Total Users
* Track Registered Users
* Track Hackathon Participants
* Create / Update / Delete Hackathons
* Manage Hackathon Lifecycle
* Declare Winners

### ⏱ Automation (Cron Jobs)

* Automatic Hackathon Status Updates
* Problem Statement Release Before Start Time
* Scheduled Background Tasks

---

## 🧩 Tech Stack

* **Frontend:** React.js / TailwindCSS
* **Backend:** Node.js / Express.js
* **Database:** MongoDB
* **Authentication:** JWT / Cookies
* **Automation:** Cron Jobs
* **API Architecture:** REST API

---

## 📂 Project Structure

```
Graphura-Hackathon
│
├── backend
│   ├── controllers
│   ├── models
│   ├── routes
│   ├── middlewares
│   ├── services
│   └── cron
│
├── frontend
│   ├── components
│   ├── pages
│   └── features
│
└── README.md
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```
git clone https://github.com/your-username/Graphura-Hackathon.git
```

### 2️⃣ Install Dependencies

```
npm install
```

### 3️⃣ Setup Environment Variables

Create a `.env` file and add:

```
PORT=5000
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_secret_key
```

### 4️⃣ Run the Server

```
npm run dev
```

---

## 📊 Admin Capabilities

The admin can:

* Create Hackathons
* Update Hackathons
* Delete Hackathons
* View Participation Analytics
* Declare Winners
* Monitor User Activity

---

## 🔒 Authentication

The platform implements a secure authentication system including:

* Register
* Login
* Logout
* Password Reset
* Protected Routes

---

## 📌 Future Improvements

* Project submission uploads
* Judge scoring system
* Leaderboard
* Payment gateway for paid hackathons
* Email notifications

---

