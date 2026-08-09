# WEB422 Assignment 3 — User API

Express + MongoDB (Mongoose) API that registers / authenticates users and
persists each user's `favourites` list. Routes are secured with `passport-jwt`.

## Setup

1. `npm install`
2. Copy `.env.example` to `.env` and fill in real values:
   - `MONGO_URL` — your MongoDB Atlas connection string (password substituted, database name added)
   - `JWT_SECRET` — a long, unguessable string
3. `npm start` — listens on `http://localhost:8080`

## Routes

| Method | Route                       | Protected | Body / Params                     |
| ------ | --------------------------- | --------- | --------------------------------- |
| POST   | `/api/user/register`        | no        | `userName`, `password`, `password2` |
| POST   | `/api/user/login`           | no        | `userName`, `password`            |
| GET    | `/api/user/favourites`      | yes       | —                                 |
| PUT    | `/api/user/favourites/:id`  | yes       | `:id` = Open Library work id      |
| DELETE | `/api/user/favourites/:id`  | yes       | `:id` = Open Library work id      |

Protected routes require the header:

```
Authorization: JWT <token>
```

`POST /api/user/login` returns `{ "message": "login successful", "token": "<jwt>" }`.
The JWT payload contains `_id` and `userName`, signed with `process.env.JWT_SECRET`.

## Deploying to Vercel

Push this folder to its own GitHub repository, import it in Vercel, and add
`MONGO_URL` and `JWT_SECRET` under **Environment Variables** before deploying.

The deployed base URL for the Next.js app is:
`https://<your-project>.vercel.app/api/user`
