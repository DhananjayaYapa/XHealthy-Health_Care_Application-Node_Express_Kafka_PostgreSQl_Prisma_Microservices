# User Service

User Service is a **core microservice** in the Healthcare Appointment Platform.  
It is responsible for managing **user authentication and profile management** for patients and administrators.

---

## 🚀 Features

- User registration
- User login with **JWT authentication**
- Profile management
- Secure password hashing
- REST API endpoints for user operations

---

## 🛠 Tech Stack

- **Node.js**
- **Express.js**
- **Prisma ORM**
- **PostgreSQL**
- **JWT Authentication**
- **Docker** (planned)

---

## 📁 Project Structure

```bash
user-service
│
├── src
│   ├── controllers
│   ├── services
│   ├── repositories
│   ├── routes
│   ├── middleware
│   ├── config
│   └── app.js
│
├── prisma
│   └── schema.prisma
│
├── package.json
└── README.md
```

---

## 📌 Responsibilities

This service handles:

- Creating new users
- Authenticating users
- Managing user profile data
- Providing user-related APIs to other services

---

## 🔮 Future Integrations

- Kafka event publishing (`user.created`)
- API Gateway integration
- Notification service integration

---

## ⚙️ Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-repo/user-service.git
cd user-service
```

### 2️⃣ Install Dependencies

```bash
npm install
```

### 3️⃣ Setup Environment Variables

Create a `.env` file in the root directory.

```env
DATABASE_URL="postgresql://user:password@localhost:5432/userservice"
JWT_SECRET="your_secret_key"
PORT=5000
```

### 4️⃣ Run Prisma Migrations

```bash
npx prisma migrate dev
```

### 5️⃣ Start the Server

```bash
npm run dev
```

Server will run on:

```
http://localhost:5000
```

---

## 📬 API Endpoints (Example)

| Method | Endpoint | Description |
|------|------|------|
| POST | /api/users/register | Register a new user |
| POST | /api/users/login | User login |
| GET | /api/users/profile | Get user profile |
| PUT | /api/users/profile | Update user profile |

---

## 🔐 Authentication

This service uses **JWT (JSON Web Tokens)** for authentication.

After login, the client must include the token in the request header:

```
Authorization: Bearer <token>
```

---

## 📄 License

This project is licensed under the **MIT License**.