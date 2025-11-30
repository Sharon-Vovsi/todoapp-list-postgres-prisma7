
# Todo List API (server)

Small Express + PostgreSQL backend for the ToDo List project. This README explains how to configure, run and test the server locally.

## Table of Contents
- About
- Prerequisites
- Environment
- Install
- Database
- Run
- API Endpoints
- Development notes
- License

## About

This is the server component of the ToDo-List-Postgres project. It exposes a small REST API backed by PostgreSQL to create, read, update and delete todo items.

## Prerequisites

- Node.js (v18+ recommended)
- npm (comes with Node)
- PostgreSQL server running and accessible

## Environment

Create a `.env` file in the `server/` folder (don't commit it). You can copy from `.env.example` if present.

Required environment variables:

- `PORT` — server port (default: `3000`)
- `PG_USER` — Postgres user
- `PG_PASSWORD` — Postgres password
- `PG_HOST` — Postgres host (e.g. `localhost`)
- `PG_PORT` — Postgres port (default: `5432`)
- `PG_DATABASE` — Postgres database name

Example `.env` (do NOT commit real secrets):

```
PORT=3000
PG_USER=postgres
PG_PASSWORD=example
PG_HOST=localhost
PG_PORT=5432
PG_DATABASE=todos_db
```

## Install

From the project root or the `server` folder:

```bash
cd server
npm install
```

## Database

Create the database and table used by the server. Example SQL (run in psql or your DB tool):

```sql
CREATE DATABASE todos_db;
\c todos_db

CREATE TABLE todo_table (
	todo_id SERIAL PRIMARY KEY,
	todo_desc TEXT NOT NULL,
	todo_completed BOOLEAN DEFAULT FALSE
);
```

Adjust names/credentials to match your `.env`.

## Run server

Start in development:

```bash
# from server/
node index.js
# or if you have nodemon:
nodemon index.js
```

The server listens on `http://localhost:3000` by default (or the PORT you set).

## API Endpoints

All endpoints are JSON-based.

- GET `/todos` — list all todos
- GET `/todos/:id` — get single todo
- POST `/todos` — create todo (body: `{ desc: string, completed: boolean }`)
- PUT `/todos/:id` — update todo (body: `{ desc: string, completed: boolean }`)
- DELETE `/todos/:id` — delete a single todo
- DELETE `/todos` — delete all todos
- DELETE `/delete` — alias to delete all todos (keeps compatibility with client)

Example create request using `curl`:

```bash
curl -X POST http://localhost:3000/todos \
	-H 'Content-Type: application/json' \
	-d '{"desc":"Buy milk","completed":false}'
```

## Development notes

- The DB connection is in `server/db.js`. Use environment variables instead of committing credentials.
- If you accidentally committed secrets, rotate them and remove them from git history before pushing.

## License

Add a license file if you plan to publish the repo (e.g. `LICENSE` with MIT text).

