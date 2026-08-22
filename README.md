# 🛍️ MERN E-Commerce Platform

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6a11cb,100:2575fc&height=220&section=header&text=Modern%20E-Commerce&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=MERN%20Stack%20%E2%80%A2%20Admin%20Panel%20%E2%80%A2%20Payments%20%E2%80%A2%20Cloudinary&descAlignY=60&descSize=18" width="100%"/>

### 🚀 A Modern, Full-Stack E-Commerce Experience

**Built with the MERN Stack • Secure Authentication • Admin Dashboard • Cloudinary • Payment Gateway**

<br/>

![GitHub stars](https://img.shields.io/github/stars/Vedp6/E-Commerce-App?style=for-the-badge\&logo=github\&color=yellow)
![GitHub forks](https://img.shields.io/github/forks/Vedp6/E-Commerce-App?style=for-the-badge\&logo=github\&color=blue)
![GitHub issues](https://img.shields.io/github/issues/Vedp6/E-Commerce-App?style=for-the-badge\&color=red)
![License](https://img.shields.io/badge/License-MIT-success?style=for-the-badge)

</div>

---

## ✨ About The Project

This is a **modern full-stack e-commerce application** built using the **MERN stack**, designed to provide a smooth shopping experience for customers and a powerful management system for administrators.

The platform includes a complete **customer storefront**, **secure authentication**, **shopping cart**, **order management**, **online payment integration**, **Cloudinary image storage**, and a dedicated **admin panel** for managing the entire store.

> 💡 Designed with a focus on **performance, scalability, security, and an aesthetic modern UI**.

---

## 🎯 Features

### 🛒 Customer Experience

* 🏠 Modern and responsive homepage
* 🔍 Product browsing and search
* 🏷️ Product categories
* 📄 Detailed product pages
* 🛒 Add to cart
* ➕ Increase/decrease product quantity
* ❤️ Product interactions
* 👤 User authentication
* 📦 Order placement
* 💳 Secure online payments
* 📋 Order history
* 📱 Fully responsive design

### 👨‍💼 Admin Panel

* 🔐 Secure admin authentication
* 📊 Admin dashboard
* ➕ Add products
* ✏️ Edit products
* 🗑️ Delete products
* 🖼️ Upload product images
* ☁️ Cloudinary image management
* 📦 Manage orders
* 👥 Manage users
* 📈 Store management
* 🔑 Admin credentials configured through environment variables

### ☁️ Cloudinary Integration

Product images are uploaded and stored securely using **Cloudinary**, eliminating the need to store large image files directly on the application server.

### 💳 Payment Gateway

The application integrates an online payment gateway to provide customers with a secure checkout experience.

Payment flow:

```text
Customer
   ↓
Shopping Cart
   ↓
Checkout
   ↓
Payment Gateway
   ↓
Payment Verification
   ↓
Order Created
   ↓
Order Management
```

---

<div align="center">

### 🎨 Frontend

<img src="https://skillicons.dev/icons?i=react,js,html,css,tailwind,vite,redux&perline=7" />

### ⚙️ Backend

<img src="https://skillicons.dev/icons?i=nodejs,express,js&perline=5" />

### 🗄️ Database

<img src="https://skillicons.dev/icons?i=mongodb&perline=5" />

### ☁️ Cloud & Tools

<img src="https://skillicons.dev/icons?i=cloudinary,git,github,postman&perline=6" />

### 💳 Payment Gateway

<img src="https://cdn.simpleicons.org/stripe/635BFF" width="65" height="65" alt="Stripe"/>

</div>

---

## 🏗️ Architecture

```text
                    ┌──────────────────────┐
                    │      React UI        │
                    │   Customer / Admin   │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │      REST API        │
                    │   Express + Node.js  │
                    └──────────┬───────────┘
                               │
             ┌─────────────────┼─────────────────┐
             ▼                 ▼                 ▼
      ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
      │   MongoDB   │   │ Cloudinary  │   │   Payment   │
      │  Database   │   │   Images    │   │   Gateway   │
      └─────────────┘   └─────────────┘   └─────────────┘
```

---

## 📂 Project Structure

```text
ecommerce/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── hooks/
│       ├── context/
│       ├── services/
│       └── App.jsx
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── server.js
│
├── admin/
│   └── src/
│       ├── components/
│       ├── pages/
│       └── App.jsx
│
├── .gitignore
└── README.md
```

---

## 🔐 Environment Variables

Create a `.env` file inside the backend:

```env
PORT=5000

MONGODB_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

ADMIN_EMAIL=your_admin_email
ADMIN_PASSWORD=your_admin_password

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

PAYMENT_SECRET_KEY=your_payment_secret_key

FRONTEND_URL=http://localhost:5173
```

> ⚠️ **Never commit your `.env` file to GitHub.**

Add it to `.gitignore`:

```gitignore
.env
.env.local
node_modules/
dist/
```

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Vedp6/E-Commerce-App.git

cd E-Commerce-App
```

### 2️⃣ Install Dependencies

#### Frontend

```bash
cd frontend
npm install
```

#### Backend

```bash
cd ../backend
npm install
```

#### Admin

```bash
cd ../admin
npm install
```

---

### 3️⃣ Configure Environment Variables

Create your `.env` file and add:

```env
MONGODB_URI=
JWT_SECRET=

ADMIN_EMAIL=
ADMIN_PASSWORD=

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

PAYMENT_SECRET_KEY=
```

---

### 4️⃣ Start Backend

```bash
npm run dev
```

### 5️⃣ Start Frontend

```bash
npm run dev
```

### 6️⃣ Start Admin Panel

```bash
npm run dev
```

---

## 🔄 Application Flow

```text
             👤 USER
                │
                ▼
        ┌───────────────┐
        │   Frontend    │
        │    React      │
        └───────┬───────┘
                │
                ▼
        ┌───────────────┐
        │  Express API  │
        └───────┬───────┘
                │
        ┌───────┼────────┐
        ▼       ▼        ▼
     MongoDB Cloudinary Payment
        │       │        │
        └───────┼────────┘
                ▼
           📦 ORDER
```

---

## 🔒 Security

The application follows several security practices:

* 🔐 Environment variables for sensitive credentials
* 🔑 Password hashing
* 🛡️ Protected admin routes
* 🔒 Authentication middleware
* ☁️ Secure Cloudinary credentials
* 💳 Secure payment processing
* 🚫 `.env` excluded from Git

---

## 📈 Future Improvements

* [ ] Wishlist functionality
* [ ] Product reviews & ratings
* [ ] Coupon system
* [ ] Advanced product filtering
* [ ] Sales analytics
* [ ] Email order notifications
* [ ] Inventory management
* [ ] Multiple payment methods
* [ ] AI-powered product recommendations
* [ ] Dark mode
* [ ] Advanced admin analytics

---

## 🌐 Deployment

The application can be deployed using services such as:

**Frontend**

* Vercel
* Netlify

**Backend**

* Render
* Railway

**Database**

* MongoDB Atlas

**Images**

* Cloudinary

---

## 👨‍💻 Developer

<div align="center">

### **Vedant**

Full-Stack Web Developer 🚀

<a href="https://github.com/Vedp6">
<img src="https://img.shields.io/badge/GitHub-Vedp6-181717?style=for-the-badge&logo=github"/>
</a>

</div>

---

## ⭐ Support

If you found this project useful or interesting, consider giving it a ⭐ on GitHub!

<div align="center">

### 💜 Built with passion using the MERN Stack

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2575fc,100:6a11cb&height=120&section=footer"/>

</div>
