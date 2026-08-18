# To-Do List REST API

A simple Express + MongoDB REST API for managing tasks.

## Setup

```bash
cd server
npm install
npm start
```

The API runs at `http://localhost:4000`.

## Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/tasks` | Create task |
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/:id` | Get task by ID |
| PATCH | `/api/tasks/:id` | Update task |
| DELETE | `/api/tasks/:id` | Delete task |

## Task Schema

```json
{
  "title": "string (required)",
  "description": "string (optional)",
  "isCompleted": "boolean",
  "dueDate": "date (optional)",
  "createdAt": "date (auto)",
  "updatedAt": "date (auto)"
}
```
- Invalid MongoDB task ID: `400 Bad Request`
- Existing task not found: `404 Not Found`
- Unexpected runtime/database errors: `500 Internal Server Error`
- Invalid JSON body: `400 Bad Request`

The global error handler intentionally returns a clean production-safe message for unexpected 500 errors rather than exposing stack traces.

## Postman

Import `postman/todo-api.postman_collection.json` into Postman. The collection contains sample requests for create, read all, filtered read, read one, update, and delete operations. The collection stores the task ID returned by the create request for subsequent requests.

## Demonstration checklist

For the required 3–5 minute walkthrough, demonstrate:
1. MongoDB connection and server startup.
2. POST task creation and the 201 response.
3. GET all tasks and the 200 response.
4. GET completed tasks using `?completed=true`.
5. GET one task using its URL ID.
6. PATCH task update and the updated response.
7. GET a non-existing ID to show 404.
8. DELETE the task and show the 204 response.
9. Briefly show the Task model and global error middleware.
