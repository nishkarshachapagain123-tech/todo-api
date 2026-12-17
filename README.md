
# To-Do List REST API

A RESTful API built using Node.js, Express.js, and MongoDB to manage tasks.

## Features

- Create new tasks
- Retrieve all tasks
- Retrieve a task by ID
- Update existing tasks
- Delete tasks
- Filter tasks by completion status
- MongoDB database integration
- Global error handling

## Technologies Used

- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- Postman

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/nishkarshachapagain123-tech/todo-api
```

### 2. Navigate to the project folder

```bash
cd todo-api
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the root directory.

Add:

```env
PORT=5000
MONGO_URI=YOUR_MONGODB_CONNECTION_STRING
```

Replace the MongoDB connection string with your own.

### 5. Start the server

For development:

```bash
npm run dev
```

For normal execution:

```bash
npm start
```

Server runs at:

`http://localhost:5000`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/tasks | Create a task |
| GET | /api/tasks | Get all tasks |
| GET | /api/tasks/:id | Get a task by ID |
| PUT | /api/tasks/:id | Update a task |
| DELETE | /api/tasks/:id | Delete a task |

### Filtering Tasks

Get completed tasks:

`GET /api/tasks?completed=true`

Get incomplete tasks:

`GET /api/tasks?completed=false`

## Task Data Structure

```json
{
  "title": "Learn REST API",
  "description": "Practice backend development",
  "isCompleted": false,
  "dueDate": null
}
```

The database automatically generates the task ID and timestamps.

## Error Handling

The API handles validation errors, invalid task IDs, missing tasks, and unexpected server errors using appropriate HTTP status codes.

## Author

Nishkarsha Chapagain