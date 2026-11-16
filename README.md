# MediSlot – Backend

The backend of **MediSlot**, a Doctor Appointment and Healthcare Management System, developed using Node.js, Express.js, and MongoDB.

## Overview

MediSlot provides a platform where patients can find doctors, book appointments, make online payments, and manage their appointments. Doctors can manage their profiles, availability, and appointments, while administrators can manage users and doctors.

This repository contains the backend REST API responsible for authentication, appointment management, payment processing, and database operations.

## Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token (JWT)
- bcrypt
- Multer
- MongoDB GridFS
- Razorpay
- Brevo Email Service
- node-cron

## Features

- User registration and login
- Email account verification
- JWT-based authentication
- Role-based access control (Patient, Doctor, Admin)
- Doctor profile creation and management
- Doctor availability and slot management
- Appointment booking and cancellation
- Online payment integration using Razorpay
- Payment verification and refund management
- Patient and doctor appointment history
- Admin management of users, doctors, and appointments
- Profile image upload and retrieval using GridFS
- Forgot and reset password functionality

## Installation

### 1. Clone the Repository

```bash
git clone YOUR_BACKEND_REPOSITORY_URL
```

### 2. Navigate to the Backend Folder

```bash
cd doctor_be
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the backend root directory.

Add the required environment variables according to your backend configuration:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
FRONTEND_URL=your_frontend_url

RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret

BREVO_API_KEY=your_brevo_api_key
```

Note: Environment variable names must match those used in your backend code. Never commit your actual `.env` file or secret keys to GitHub.

### 5. Run the Server

```bash
npm start
```

For development, if Nodemon is configured:

```bash
npm run dev
```

## API Modules

- Authentication and Authorization
- Doctor Profile Management
- Patient Management
- Slot Management
- Appointment Management
- Payment and Refund Management
- Admin Management

## Payment Integration

Razorpay is integrated to process online appointment payments.

The backend handles:
- Payment order creation
- Payment verification
- Payment status updates
- Refund processing

## Database

MongoDB is used to store application data. Mongoose is used for database schemas and operations.

MongoDB GridFS is used to store and retrieve doctor profile images.

## Security

- Password hashing using bcrypt
- JWT-based authentication
- Role-based authorization
- Protected API routes
- Environment variables for sensitive credentials

## Author

Developed as a learning project to gain practical experience in full-stack web development.

## License

This project is developed for educational and learning purposes.