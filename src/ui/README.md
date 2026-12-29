# ToDoApp Frontend

The React frontend for the Spring Boot task-management app. It provides login and registration screens and a Kanban-style task board.

## Requirements

- Node.js and npm
- The ToDoApp backend running at `http://localhost:8080` (the default API base URL)

## Run locally

From this directory:

```sh
npm install
npm start
```

Open <http://localhost:3000>. To use a different backend host, set `REACT_APP_API_URL` before starting or building the app. The default is `http://localhost:8080`; API paths are appended by the frontend.

## Other scripts

```sh
npm test
npm run build
```

See the [main README](../../README.md) for backend, database, and Docker Compose setup.
