# HimShakti AI Product Description Generator

## Description

HimShakti AI Product Description Generator is an AI-powered full-stack web application that helps generate SEO-friendly and engaging product descriptions for food products. Users can register, log in securely, upload product details (including images), and generate professional product descriptions using Google's Gemini AI.

---

# Live Deployment

## Frontend (Vercel)

https://himshakti-ai-product-description-ge.vercel.app

## Backend (Render)

https://himshakti-backend-j6uf.onrender.com

---

# Tech Stack

## Frontend

- React.js
- Vite
- Tailwind CSS
- React Router DOM
- Axios
- Framer Motion

## Backend

- FastAPI
- Python
- JWT Authentication
- Passlib (Password Hashing)
- SlowAPI (Rate Limiting)

## Database

- MongoDB Atlas
- PyMongo

## AI Integration

- Google Gemini API

## Deployment

- Vercel (Frontend)
- Render (Backend)

---

# Features

- User Registration
- Secure Login using JWT Authentication
- AI Product Description Generation
- Product Image Upload
- CRUD Operations for Products
- Search Products
- Protected Dashboard
- Responsive User Interface

---

# Database Choice

This project uses **MongoDB Atlas** as the cloud database.

### Reasons

- NoSQL document database
- Easy integration with FastAPI using PyMongo
- Flexible schema for storing product information
- Cloud-hosted and scalable
- Free tier available for development

---

# Database Schema

## Product Collection

| Field | Type |
|--------|------|
| id | Integer |
| name | String |
| ingredients | String |
| weight | String |
| features | String |
| tone | String |
| description | String |
| price | Float |
| image | String |

---

## User Collection

| Field | Type |
|--------|------|
| name | String |
| email | String |
| password | String (Hashed) |

---

# Setup Instructions

## Clone the Repository

```bash
git clone <your-github-repository-url>
cd HimShakti-AI-Product-Description-Generator
```

## Backend Setup

```bash
cd backend
pip install -r requirements.txt
```

Create a `.env` file inside the backend directory.

```env
MONGO_URI=your_mongodb_connection_string
SECRET_KEY=your_secret_key
GEMINI_API_KEY=your_gemini_api_key
```

Run the backend:

```bash
uvicorn app.main:app --reload
```

---

## Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

# API Features

- User Registration
- User Login
- JWT Authentication
- Product CRUD APIs
- AI Description Generation
- Image Upload
- Product Search

---

# Known Limitations (Free Tier)

- The backend is deployed on **Render Free Tier**.
- Render automatically puts the backend service to sleep after approximately **15 minutes of inactivity**.
- The first request after inactivity may take **30–60 seconds** while the backend wakes up.
- Once the service is active, the application functions normally.

---

# Database Schema Diagram

The following diagram represents the MongoDB database schema used in the project.

![Database Schema](images/schema_diagram.png)

---

# Deployment

## Frontend

Hosted on **Vercel**

https://himshakti-ai-product-description-ge.vercel.app

## Backend

Hosted on **Render**

https://himshakti-backend-j6uf.onrender.com

## Database

Hosted on **MongoDB Atlas**

