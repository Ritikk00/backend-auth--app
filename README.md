# User Authentication and Authorization API

This is a Node.js application implementing user authentication and authorization using Bearer tokens (JWT). It follows the MVC pattern and uses MongoDB for data storage.

## Tech Stack

- **Node.js**: Runtime environment
- **Express.js**: Web framework
- **Mongoose**: MongoDB object modeling
- **JWT (JSON Web Token)**: For secure authentication
- **Bcryptjs**: For password hashing

## Project Structure

```
src/
├── config/         # Database configuration
├── controllers/    # Route controllers
├── middleware/     # Custom middleware (Auth)
├── models/         # Mongoose models
├── routes/         # API routes
└── server.js       # Entry point
```

## Setup

1.  **Clone the repository** (if applicable)
2.  **Install dependencies**:
    ```bash
    npm install
    ```
3.  **Environment Variables**:
    Create a `.env` file in the root directory and add the following:
    ```env
    PORT=5000
    MONGO_URI=mongodb://localhost:27017/auth-app
    JWT_SECRET=your_secret_key
    ```
4.  **Run the server**:
    ```bash
    npm start
    # or for development
    npm run dev
    ```

## API Documentation

### 1. Register User

-   **URL**: `/api/auth/register`
-   **Method**: `POST`
-   **Description**: Register a new user.
-   **Body**:
    ```json
    {
      "username": "john_doe",
      "email": "john@example.com",
      "password": "password123"
    }
    ```
-   **Success Response (201)**:
    ```json
    {
      "message": "User registered successfully",
      "_id": "60d0fe4f5311236168a109ca",
      "username": "john_doe",
      "email": "john@example.com",
      "token": "eyJhbGciOiJIUzI1NiIsInR..."
    }
    ```

### 2. Login User

-   **URL**: `/api/auth/login`
-   **Method**: `POST`
-   **Description**: Authenticate user and get token.
-   **Body**:
    ```json
    {
      "email": "john@example.com",
      "password": "password123"
    }
    ```
-   **Success Response (200)**:
    ```json
    {
      "_id": "60d0fe4f5311236168a109ca",
      "username": "john_doe",
      "email": "john@example.com",
      "token": "eyJhbGciOiJIUzI1NiIsInR..."
    }
    ```

### 3. Get User Profile

-   **URL**: `/api/auth/me`
-   **Method**: `GET`
-   **Headers**:
    -   `Authorization`: `Bearer <token>`
-   **Description**: Get current user's profile information.
-   **Success Response (200)**:
    ```json
    {
      "_id": "60d0fe4f5311236168a109ca",
      "username": "john_doe",
      "email": "john@example.com",
      "createdAt": "2021-06-21T10:00:00.000Z",
      "updatedAt": "2021-06-21T10:00:00.000Z",
      "__v": 0
    }
    ```

## Postman Collection

A Postman collection is included in the root directory as `postman_collection.json`. You can import this into Postman to test the API endpoints.
