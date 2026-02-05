# REST API

A simple REST API for event management built with Go, using Gin framework, SQLite database, and JWT authentication.

## Features

- User registration and login with JWT-based authentication
- CRUD operations for events (Create, Read, Update, Delete)
- User registration and cancellation for events
- Password hashing with bcrypt

## Technologies Used

- **Go** 1.25.6
- **Gin** web framework
- **SQLite** database
- **JWT** for token-based authentication
- **bcrypt** for secure password hashing

## Installation and Setup

1. Clone the repository:

   ```
   git clone https://github.com/sai2001/go-rest-api.git
   cd go-rest-api
   ```

2. Install dependencies:

   ```
   go mod tidy
   ```

3. Run the application:
   ```
   go run main.go
   ```

The server will start on `http://localhost:8080`.

## API Endpoints

### Authentication

- `POST /signup` - Register a new user
- `POST /login` - Login and receive JWT token

### Events (Require Authentication)

- `GET /events` - Get all events
- `GET /events/:id` - Get a specific event by ID
- `POST /events` - Create a new event
- `PUT /events/:id` - Update an existing event
- `DELETE /events/:id` - Delete an event
- `POST /events/:id/register` - Register for an event
- `DELETE /events/:id/register` - Cancel registration for an event

## Database

The application uses SQLite for data persistence. The database file is created automatically on first run.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
