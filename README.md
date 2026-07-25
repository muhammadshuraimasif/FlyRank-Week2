# Task API

A small in-memory CRUD API for managing a to-do list, built with Node.js and Express.
Data lives only in memory — it resets when the server restarts (that's expected; no database yet).

## How to run

```bash
npm install
npm start
```

Server runs at `http://localhost:3000`.
Interactive docs (Swagger UI) at `http://localhost:3000/docs`.

## Endpoints

| Method | Path         | Description                        | Success | Errors        |
|--------|--------------|-------------------------------------|---------|---------------|
| GET    | `/`          | API info                            | 200     | —             |
| GET    | `/health`    | Health check                        | 200     | —             |
| GET    | `/tasks`     | List all tasks                      | 200     | —             |
| GET    | `/tasks/:id` | Get one task                        | 200     | 404           |
| POST   | `/tasks`     | Create a task (`{ "title": "..." }`)| 201     | 400           |
| PUT    | `/tasks/:id` | Update a task's title and/or done   | 200     | 400, 404      |
| DELETE | `/tasks/:id` | Delete a task                       | 204     | 404           |
| GET    | `/stats`     | Task counts (total/done/open)       | 200     | —             |
| POST   | `/reset`     | Reset tasks to the 3 seed examples  | 200     | —             |

## Example: curl -i output

```
$ curl -i -X POST http://localhost:3000/tasks -H "Content-Type: application/json" -d '{"title":"Buy milk"}'

HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8

{"id":4,"title":"Buy milk","done":false}
```

## Swagger UI

![Swagger UI screenshot](swagger-screenshot.png)

*(Replace this with your own screenshot: open `/docs`, run through Create → List → Update → Delete with "Try it out", then screenshot the page and save it here as `swagger-screenshot.png`.)*

## The mortality experiment

Restarting the server resets all tasks back to the 3 seed examples — anything created, updated,
or deleted during the previous run is gone. That's because tasks are stored in a plain in-memory
array, not written to disk or a database, so nothing survives the process exiting.

## AI vs me

*(Fill this in if you do Stage 7 — the bonus AI rematch.)*
