# Mobile Store API

REST API for an online store, built with Express and MongoDB. Users register against a store, admins manage stores and products, and logged-in users place orders. Authentication is JWT, delivered in a cookie.

## Stack

Node.js, Express 4, MongoDB with Mongoose, JWT (`jsonwebtoken`) and `bcrypt` password hashing, Joi request validation, Multer image uploads, morgan logging, nodemon for development.

## Requirements

- Node.js 18 or newer
- A MongoDB database (local or MongoDB Atlas)

## Setup

```bash
git clone https://github.com/Ah-med1911/mobile-store-api.git
cd mobile-store-api
npm install
cp .env.example .env   # then fill in the values below
npm run dev            # or: npm start
```

| `.env` key | Meaning |
| --- | --- |
| `PORT` | Port to listen on. Defaults to `5000` |
| `DB_URL` | MongoDB connection string |
| `SECRET_TOKEN` | Secret used to sign JWTs |

The server listens on `http://localhost:5000` unless `PORT` is set. Every route is mounted under `/api`.

## Auth

`POST /api/auth/login` returns `{ "token": "..." }` and sets a cookie named `access-token` whose value is `Barear <token>`. Protected routes read that cookie only, not an `Authorization` header, so send it back as:

```
Cookie: access-token=Barear <token>
```

Tokens expire after 7 days. Admin routes also need the user's `isAdmin` field to be `true`.

## Endpoints

| Method | Path | Access | Body / notes |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | public | `name`, `email`, `password` (8+ chars, upper + lower + digit), `address`, `nationalId` (14 digits), `phone` (`01xxxxxxxxx`), `store` (Store id) |
| POST | `/api/auth/login` | public | `email`, `password`. Returns the token and sets the cookie |
| GET | `/api/user/data` | user | Current user |
| GET | `/api/user/data/all` | admin | All users |
| POST | `/api/user/new-user` | admin | Same fields as register, optional `isAdmin` |
| PATCH | `/api/user` | user | User fields, including `_id` |
| DELETE | `/api/user/:id` | admin | Delete a user |
| POST | `/api/store/add-store` | admin | `multipart/form-data`: `name`, `address`, `phone`, `logo` (jpg, jpeg, png, gif, svg, max 5 MB) |
| DELETE | `/api/store/:id` | admin | Delete the store and its logo file |
| POST | `/api/product/add-product` | admin | `name`, `category`, `price` |
| POST | `/api/product/all-products` | user | All products |
| POST | `/api/order/add-order` | user | `product` (Product id). The user comes from the token |
| POST | `/api/order/all-orders` | user | All orders, with user and product populated |

## Folder structure

```
server.js          app setup, DB connection, port
routes/            route definitions and middleware wiring
controllers/       request handlers
models/            Mongoose schemas: User, Store, Product, Order
services/          JWT auth, token generation, validation, image upload
validations/       Joi schemas
uploads/store/     uploaded store logos (folder kept by .gitkeep, contents ignored)
```

## Notes

- `uploads/store` must exist, because Multer writes uploaded logos there. The folder is kept in git with a `.gitkeep`; the image files are ignored.
- Uploaded logos are saved as `/api/images/store/<file>`, but no static route serves `/api/images` yet.
- Two rough edges in the current code: the order controller imports the model as `order` but uses `Order`, so both order routes fail at runtime, and `GET /api/user/data` reads `req.params.id` although that route has no `:id` parameter.
