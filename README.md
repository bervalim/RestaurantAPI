# RestaurantAPI

REST API for restaurant reservations, built with Node.js, Express, TypeORM and PostgreSQL. Clients can register, log in and book a table at a restaurant. Administrators manage restaurants and categories and can see the bookings of each restaurant.

## Tech stack

- Node.js and TypeScript
- Express, with express-async-errors
- TypeORM with PostgreSQL
- Zod for request body validation
- JSON Web Tokens for authentication
- bcryptjs for password hashing

## Features

- Client registration, login, profile update and soft delete.
- Restaurant and category management by administrators.
- Bookings made by authenticated clients.
- Entity relationship diagram included (`DER.png`).

## API endpoints

| Method | Endpoint | Description | Authentication and authorization |
|---|---|---|---|
| POST | /clients | Register a new client | Public |
| GET | /clients | List all clients | Admins only |
| PATCH | /clients/:id | Update a client | Admins and the account owner |
| DELETE | /clients/:id | Soft delete a client | Admins and the account owner |
| POST | /login | Generate an authentication token | Public |
| POST | /categories | Create a restaurant category | Admins only |
| GET | /categories | List all categories | Public |
| GET | /categories/:id/restaurant | List all restaurants in a category | Public |
| POST | /restaurant | Create a restaurant | Admins only |
| GET | /restaurant | List all restaurants | Public |
| POST | /bookings | Book a table at a restaurant | Authenticated clients |
| GET | /bookings/restaurant/:id | List all bookings of a restaurant | Admins only |

## Business rules

- Bookings are only accepted between 11:00 and 23:00.
- The booking date cannot fall on a Monday.
- A client cannot have two bookings at the same date and time.
- Two clients cannot register with the same email.
- Two categories cannot have the same name.
- Two restaurants cannot be registered with the same address.
- Client deletion is a soft delete.

## Entity relationship diagram

![DER](./DER.png)

## Getting started

Prerequisites: Node.js and a PostgreSQL database.

```bash
git clone https://github.com/bervalim/RestaurantAPI.git
cd RestaurantAPI
npm install
```

Create a `.env` file based on `.env.example`:

```
PORT=application_run_port
DATABASE_URL=postgres://<username>:<password>@<host>:<port>/<database>
SECRET_KEY=jwt_secret_key
EXPIRES_IN=jwt_expires_in
```

Run the migrations and start the server:

```bash
npm run typeorm migration:run -- -d ./src/data-source
npm run dev
```

The server listens on the port set in `PORT`, or 3000 by default.

