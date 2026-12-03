# ⭐ Store Rating Platform

> A role-based full-stack web app where users rate registered stores from 1 to 5, store owners track their feedback, and admins manage the whole platform. Built for the **FullStack Intern Coding Challenge**.

![React](https://img.shields.io/badge/React_19-Vite-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?logo=node.js&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)

---

## 🎯 Overview

One login, three experiences. After signing in, each user is routed to the screens for their role:

| Role | What they can do |
| --- | --- |
| 🛡 **System Administrator** | View platform stats, create users and stores, browse and filter every list, inspect user details |
| 🙋 **Normal User** | Sign up, search stores, submit or update a 1–5 rating per store |
| 🏪 **Store Owner** | See their store's average rating and exactly who rated it and when |

All roles can change their password and log out.

---

## ✨ Features

### System Administrator
- Dashboard with total users, stores and submitted ratings
- Create users of any role (Admin, Normal User, Store Owner) and stores, optionally assigned to an owner
- Store list with name, email, address, rating and owner
- User list with name, email, address and role
- Filters on every list (name, email, address, role)
- User details page (store owners also show their store's rating)

### Normal User
- Sign up and log in
- Browse all stores, searchable by name and address
- Each store shows overall rating, **your** rating, and a control to submit or modify it

### Store Owner
- Dashboard with the store's average rating and total number of ratings
- List of every user who rated the store (name, email, address, rating, date)

### Cross-cutting
- **Server-side sorting** on every table, using column whitelists
- **Dual-layer validation**: identical rules on client and server
- **Role-based access control** enforced in both the API and the UI

---

## 🏗 Architecture

```
┌──────────────────────┐   REST + JWT    ┌──────────────────────────┐    ┌──────────┐
│ React 19 + Vite      │ ──────────────▶ │ Express 5 API            │ ─▶ │ MySQL 8  │
│ Router · Axios       │ ◀────────────── │ authenticate/authorize   │ ◀─ │ pooled   │
│ AuthContext · hooks  │                 │ express-validator        │    │ queries  │
└──────────────────────┘                 └──────────────────────────┘    └──────────┘
```

### Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, React Router, Axios, Vite |
| Backend | Node.js, Express 5, express-validator, JWT, bcryptjs |
| Database | MySQL 8 (MariaDB 10.4+ also works) |
| Security | bcrypt hashing, JWT, Helmet, CORS, parameterised SQL |

### Project Structure

```
backend/
  src/
    config/        env + MySQL connection pool
    controllers/   auth, admin, store (normal user), owner
    db/            schema.sql, init.js (DB + admin), seed.js (demo data)
    middleware/    authenticate/authorize, validation, error handling
    routes/        Express routers per area
    utils/         list filtering/sorting builder, JWT helpers, errors
    validators/    express-validator rules
frontend/
  src/
    api/           Axios client with auth interceptor
    components/    DataTable (sortable), FilterBar, StarRating, Modal, Navbar, route guards
    context/       AuthContext
    hooks/         useListQuery (filter + sort + fetch), useForm, useDebounce
    pages/         Login, Signup, ChangePassword, admin/*, user/*, owner/*
```

---

### Validation Rules

| Field | Rule |
| --- | --- |
| Name | 20–60 characters |
| Address | Required, max 400 characters |
| Password | 8–16 characters, at least one uppercase letter and one special character |
| Email | Valid format, unique |

### Database Schema

```
users    (id PK, name VARCHAR(60), email UNIQUE, password_hash, address VARCHAR(400),
          role ENUM('ADMIN','USER','OWNER'), created_at, updated_at)
stores   (id PK, name VARCHAR(60), email UNIQUE, address VARCHAR(400),
          owner_id FK -> users.id UNIQUE NULL ON DELETE SET NULL, created_at, updated_at)
ratings  (id PK, user_id FK -> users.id ON DELETE CASCADE, store_id FK -> stores.id ON DELETE CASCADE,
          rating TINYINT CHECK (1..5), created_at, updated_at, UNIQUE(user_id, store_id))
```

Full DDL: [`backend/src/db/schema.sql`](backend/src/db/schema.sql)

---

## 🚀 Getting Started

**Prerequisites:** Node.js 18+ and MySQL 8 (or MariaDB 10.4+)

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env     # edit DB_USER / DB_PASSWORD / JWT_SECRET
npm run db:init          # creates the database, tables and admin account
# or: npm run db:seed    # same, plus demo owners, users, stores and ratings
npm run dev              # http://localhost:5000
```

### 2. Frontend

```bash
cd frontend
npm install
cp .env.example .env     # VITE_API_URL=http://localhost:5000/api
npm run dev              # http://localhost:5173
```

### 🔑 Demo Accounts

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@example.com` (set in `.env`) | `Admin@123` |
| Store Owner | `owner1@example.com` … `owner3@example.com` | `Password@1` |
| Normal User | `user1@example.com` … `user3@example.com` | `Password@1` |

Only the admin exists after `db:init`. Owners and users are created by `db:seed`.

---

## 📡 API Reference

All endpoints are prefixed with `/api`. Protected routes expect `Authorization: Bearer <token>`.

| Method | Endpoint | Role | Description |
| --- | --- | --- | --- |
| POST | `/auth/register` | public | Normal-user sign-up |
| POST | `/auth/login` | public | Login for every role |
| GET | `/auth/me` | any | Current user |
| PUT | `/auth/password` | any | Change password |
| GET | `/admin/dashboard` | ADMIN | Totals for users, stores and ratings |
| GET | `/admin/users` | ADMIN | List users (filter: `name, email, address, role`; sort: `sortBy, order`) |
| POST | `/admin/users` | ADMIN | Create a user of any role |
| GET | `/admin/users/:id` | ADMIN | User details |
| GET | `/admin/stores` | ADMIN | List stores (filter: `name, email, address`) |
| POST | `/admin/stores` | ADMIN | Create a store (`ownerId` optional) |
| GET | `/admin/owners/available` | ADMIN | Owners without a store |
| GET | `/stores` | USER | Stores with overall rating and your rating |
| PUT | `/stores/:storeId/rating` | USER | Submit or modify your rating (1–5) |
| GET | `/owner/dashboard` | OWNER | Store, average rating and the users who rated it |

`order` is `asc` or `desc`. Validation errors return `400` as `{ message, errors: { field: message } }`.

---

## 👤 Author

**Samyak K**, 
GitHub: [@Samyakk22](https://github.com/Samyakk22)
