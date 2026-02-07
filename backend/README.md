<!-- # Todo App Backend

This directory contains the backend for the Todo Application, built with FastAPI.

## Setup

1.  **Install dependencies:**
    Make sure you have Python 3.9+ and pip installed. It's recommended to use a virtual environment.

    ```bash
    pip install -r requirements.txt
    ```

2.  **Configure environment variables:**
    Create a `.env` file in this directory by copying the `.env.example` file.

    ```bash
    cp .env.example .env
    ```

    Update the `.env` file with your database connection string and a strong JWT secret.

## How to Run

To run the backend server for development, use the following command:

```bash
uvicorn backend.main:app --reload
```

The server will be available at `http://localhost:8000`.

## API Documentation

Once the server is running, you can access the interactive API documentation (Swagger UI) at:

[http://localhost:8000/docs](http://localhost:8000/docs)

This interface allows you to explore and test all the API endpoints. -->

---
title: Todo API Backend
emoji: ✅
colorFrom: blue
colorTo: green
sdk: docker
pinned: false
app_port: 7860
---

# Todo App Backend

FastAPI-based Todo Application with JWT authentication and PostgreSQL database.

## 🚀 Features

- User registration and authentication (JWT)
- Task CRUD operations (Create, Read, Update, Delete)
- Task completion toggle
- PostgreSQL database integration
- CORS enabled for frontend integration
- Interactive API documentation (Swagger UI)

## 📋 API Endpoints

### Authentication (`/api/v1/auth`)
- `POST /register` - Register new user
- `POST /login` - User login (returns JWT token)
- `GET /me` - Get current user info

### Tasks (`/api/v1/{user_id}/tasks`)
- `GET /{user_id}/tasks` - Get all tasks for user
- `POST /{user_id}/tasks` - Create new task
- `GET /{user_id}/tasks/{id}` - Get specific task
- `PUT /{user_id}/tasks/{id}` - Update task
- `DELETE /{user_id}/tasks/{id}` - Delete task
- `PATCH /{user_id}/tasks/{id}/complete` - Toggle task completion

## 🔧 Environment Variables Required

Set these in Hugging Face Space Settings → Repository Secrets:
```bash
DATABASE_URL=postgresql://username:password@host:5432/database_name
JWT_SECRET=your-super-secret-jwt-key-minimum-32-characters
BACKEND_CORS_ORIGINS=["https://your-frontend-url.com","http://localhost:3000"]
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

## 📚 API Documentation

Once deployed, visit `/docs` for interactive Swagger UI documentation.

## 🛠️ Tech Stack

- **FastAPI** - Modern Python web framework
- **SQLModel** - ORM with SQLAlchemy
- **PostgreSQL** - Database
- **JWT** - Authentication
- **Uvicorn** - ASGI server

## 🔒 Security

- Bcrypt password hashing
- JWT token-based authentication
- CORS protection
- SQL injection prevention via ORM

## 📦 Local Development
```bash
# Install dependencies
pip install -r requirements.txt

# Create .env file
cp .env.example .env

# Run development server
uvicorn backend.main:app --reload --port 8000
```

Server runs at: `http://localhost:8000`

## 🌐 Deployed Instance

This Space is running the production API. Connect your frontend using:
```
https://your-username-todo-backend.hf.space
```

---

Built with ❤️ using FastAPI
