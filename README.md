# Film Reservation API

A REST backend for a cinema booking system, built with Node.js, Express and PostgreSQL. Users can browse films and showings, reserve specific seats and manage their bookings. Admins can manage films, shows and users, and view revenue stats.

It is designed to be used with the [Film Reservation Frontend](https://github.com/antimonicacid/fr-frontend).

## Features

- JWT authentication with short-lived access tokens (1 hour) and refresh tokens (7 days) stored in an `httpOnly` cookie
- Role-based access control (`User` and `Admin`)
- Film catalogue with genre and title search
- Shows with price, capacity, date and time
- Per-seat reservations with double-booking protection
- Admin revenue stats per show
- Passwords hashed with bcrypt

## Tech stack

- [Express 5](https://expressjs.com/)
- [PostgreSQL](https://www.postgresql.org/) via [postgres.js](https://github.com/porsager/postgres)
- [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken), [bcrypt](https://github.com/kelektiv/node.bcrypt.js), [cookie-parser](https://github.com/expressjs/cookie-parser), [cors](https://github.com/expressjs/cors), [date-fns](https://date-fns.org/)

## Getting started

### Prerequisites

- Node.js
- A running PostgreSQL server with an empty database (the default name is `film_reservation`)

### Installation

```bash
git clone https://github.com/antimonicacid/film-reservation.git
cd film-reservation
npm install
```

### Configuration

Create a `.env` file in the project root:

| Variable | Description | Default |
| --- | --- | --- |
| `DB_USERNAME` | PostgreSQL user | |
| `DB_PASSWORD` | Password for that user | |
| `DB_NAME` | Database name | `film_reservation` |
| `DB_HOST` | Postgres host (optional) | |
| `DB_PORT` | Postgres port | `5432` |
| `ACCESS_TOKEN_SECRET` | Secret used to sign access tokens | |
| `REFRESH_TOKEN_SECRET` | Secret used to sign refresh tokens | |
| `PORT` | Port the API listens on | `3000` |

Then create the CORS whitelist at `config/whitelist.js`. This file is git-ignored, and the server will not start without it. It should export an array of the origins allowed to call the API:

```js
// config/whitelist.js
module.exports = [
    'http://localhost:5173' // your frontend's origin
];
```

Requests with no `Origin` header (e.g. curl or Postman) are always allowed.

### Create the tables

Create the database in PostgreSQL first, then run:

```bash
npm run setup
```

This creates the `users`, `films`, `shows` and `bookings` tables and seeds an admin account:

- **Email:** `admin@admin.com`
- **Password:** `admin`

Change this password (or delete the account after promoting your own) before deploying anywhere public.

### Run

```bash
npm start     # node server.js
npm run dev   # nodemon server.js, restarts on changes
```

The API listens on `http://localhost:3000` by default.

> The refresh token cookie is set with `Secure` and `SameSite=None`, so browsers will only send it over HTTPS (browsers treat `localhost` as secure, but other plain-HTTP hosts will not work).

## Authentication

1. Register with `POST /register`, then log in with `POST /login`.
2. The login response contains an `accessToken`. Send it on every protected request:

   ```
   Authorization: Bearer <accessToken>
   ```
3. When the access token expires, call `GET /refresh` (the `jwt` cookie is sent automatically) to get a new one.

Every route except `/`, `/register`, `/login` and `/refresh` requires a valid access token. Routes marked **Admin** additionally require the user's role to be `Admin`.

Status codes used by the auth layer: `401` for a missing or invalid credential, `403` for an expired/invalid token or insufficient role.

## API reference

All request and response bodies are JSON.

### Auth

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/register` | Public | Create a user account |
| `POST` | `/login` | Public | Log in and receive an access token |
| `GET` | `/refresh` | Public (needs cookie) | Get a new access token |
| `GET` | `/verifyadmin` | Admin | Returns `200` if the caller is an admin, otherwise `403` |

**`POST /register`**

```json
{ "fname": "Ada", "lname": "Lovelace", "email": "ada@example.com", "pwd": "secret" }
```

Returns `201` on success, `400` if a field is missing, `409` if the email is already in use.

**`POST /login`**

```json
{ "email": "ada@example.com", "pwd": "secret" }
```

Returns `{ "accessToken": "..." }` and sets the `jwt` refresh cookie.

### Films

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/film` | User | List films, optionally filtered |
| `POST` | `/film` | Admin | Add a film |
| `PUT` | `/film/:id` | Admin | Update a film |
| `DELETE` | `/film/:id` | Admin | Delete a film (cascades to its shows and bookings) |

**`GET /film`** accepts optional `genre` and `title` filters in the JSON body. Both are partial, `LIKE`-style matches (case-sensitive).

```json
{ "genre": "Sci-Fi", "title": "Alien" }
```

**`POST /film`**

```json
{
  "title": "Alien",
  "desc": "In space, no one can hear you scream.",
  "genre": "Horror",
  "image": "https://example.com/alien.jpg"
}
```

`title`, `desc` and `genre` are required; `image` is optional. Returns `201`.

**`PUT /film/:id`** takes a JSON object whose keys are column names to update (`title`, `description`, `image`, `genre`) and returns the updated row(s).

### Shows

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/show/query` | User | Search upcoming shows |
| `GET` | `/show/query/:id` | User | Get a single show |
| `POST` | `/show` | Admin | Create a show |
| `GET` | `/show/stats` | Admin | Revenue per show |
| `PUT` | `/show/:id` | Admin | Update a show |
| `DELETE` | `/show/:id` | Admin | Delete a show and its bookings |

**`POST /show/query`** — all fields optional:

```json
{ "startDate": "2026-01-01", "endDate": "2026-01-31", "filmId": "3" }
```

`startDate` defaults to today and `endDate` to the far future. Dates use `yyyy-MM-dd`. Results are ordered by date and include the film's title, description and image.

**`POST /show`**

```json
{ "filmId": 3, "price": 8.50, "capacity": 60, "date": "2026-01-15", "time": "18:30" }
```

`filmId`, `price` and `capacity` are required; `date` and `time` are optional. Returns `201`, or `404` if the film doesn't exist.

**`GET /show/stats`** accepts the same optional `startDate` / `endDate` body fields and returns, per show, its capacity, price, `revenue` (price × seats booked) and film details.

**`PUT /show/:id`** takes a JSON object whose keys are column names to update (`price`, `capacity`, `date`, `time`, `film_id`).

### Bookings

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/booking` | User | Reserve seats for a show |
| `GET` | `/booking` | User | List the current user's bookings |
| `GET` | `/booking/:showId` | User | List the seat numbers already booked for a show |
| `DELETE` | `/booking` | User | Cancel the current user's seats for a show |

**`POST /booking`**

```json
{ "showId": 12, "seats": [4, 5, 6] }
```

Returns `200` on success, `404` if the show doesn't exist, `409` if any seat is already reserved, and `400` if a seat number exceeds the show's capacity.

**`DELETE /booking`**

```json
{ "showId": 12, "seats": [5] }
```

Omit `seats` to cancel all of the user's seats for that show. Returns `204`.

### Users

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `PUT` | `/user/:id` | Admin | Promote a user to `Admin` |
| `DELETE` | `/user/:id` | Admin | Delete a user (and their bookings) |

## Database schema

```
users     (id, first_name, last_name, email, password, role, refresh_token)
films     (id, title, description, image, genre)
shows     (id, price, capacity, date, time, film_id -> films.id)
bookings  (id, seat, user_id -> users.id, show_id -> shows.id)
```

Deleting a film, show or user cascades to the rows that depend on it.

## Project structure

```
server.js        # app setup and route mounting
setup.js         # creates tables and the seed admin user
config/          # CORS and PostgreSQL options (plus your own whitelist.js)
controllers/     # request handlers
middleware/      # verifyJWT, verifyAdmin
routes/          # Express routers
```
