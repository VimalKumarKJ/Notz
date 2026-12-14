# Notz

A small notes application with a React/Vite interface, an Express API and PostgreSQL storage. The app supports adding, listing and deleting notes.

## Components

- `frontend/` contains the React and Material UI client.
- `backend/` contains the Express routes, PostgreSQL connection and the notes table definition.

## Local setup

Create a disposable PostgreSQL database and apply `backend/database.sql` to it. In a local development copy, supply your disposable database’s connection settings to `backend/db.js`. The existing connection file uses literal settings. Keep the local values out of Git.

In `backend/`, install dependencies and start the API.

```sh
npm ci
node index.js
```

In `frontend/`, run the Vite development server.

```sh
npm ci
npm run dev
```

The API listens on port 3000 and the frontend points at that local port. Open the Vite URL and check the add, list and delete flows with synthetic notes.

## API and limits

The API exposes `GET /`, `POST /add` and `DELETE /delete/:id`. It is a local prototype. User accounts, an automated test suite and a deployment configuration are absent from the reviewed code.
