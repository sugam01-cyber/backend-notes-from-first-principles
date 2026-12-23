# Backend Fundamentals — Day 1 Notes

## Core Layers

- **Client vs Server** — Client asks, server answers. Backend = server-side logic.
- **Endpoint** — A specific URL tied to an action (e.g. `GET /products/8822`). The specific thing you're searching for (like "hand sanitizer") is usually passed as a *parameter*, not hardcoded into the URL path:
  ```
  GET /products?search=hand+sanitizer   ← search via query param
  GET /products/8822                     ← one specific product by ID
  POST /cart                             ← add item to cart
  ```

## What an API Actually Is

**API** = Application Programming Interface.

It's a **contract**: "if you send me a request shaped like *this*, I'll give you a response shaped like *that*."

- API = request + response, always.
- Client → sends a **request** (URL + method + maybe data)
- Server → sends back a **response** (status code + data)
- No response = broken API.

### REST API vs API

- **API** = the general concept (any contract between two programs)
- **REST API** = *one popular style* of designing APIs using:
  - URLs representing *resources* (`/users`, `/products`)
  - HTTP methods representing *actions* (GET, POST…)
  - Usually JSON responses

**All REST APIs are APIs — not all APIs are REST.** (Other styles: GraphQL, gRPC, SOAP.)

## HTTP Methods

| Method | Meaning |
|---|---|
| `GET` | read data |
| `POST` | create data |
| `PUT/PATCH` | update data |
| `DELETE` | remove data |

## Status Codes

| Code | Meaning |
|---|---|
| `200` | OK |
| `201` | Created |
| `400` | Bad request (client's fault) |
| `401/403` | Not allowed |
| `404` | Server understood the request, but nothing matches that URL/resource |
| `500` | Server broke (server's fault) |

**404 ≠ "backend broken"** — the server is working fine, it just found no matching resource at that address. `500` is the one that means the server itself errored.

## Data Side

- **Schema** — The **structure/blueprint** of data, not the data itself. Defines field names + types that every record must follow.
  ```
  User schema:
    id: integer
    username: string
    email: string
    created_at: datetime
  ```
  Schema = the form template. Data = what someone actually wrote in the form.

- **SQL vs NoSQL** — SQL = structured tables (rows/columns). NoSQL = flexible, document-based (JSON-like blobs).

- **ORM** — Object Relational Mapper. Translates your code (e.g. Python) into SQL so you don't write raw SQL by hand.

  | Language | ORM |
  |---|---|
  | Python | **SQLAlchemy** (industry standard), Django ORM |
  | JavaScript/Node | Prisma, TypeORM, Sequelize |
  | Java | Hibernate |
  | Go | GORM |

  Professionally, for Python backend/AI roles: **SQLAlchemy** is the standard (Django ORM mainly if the company uses Django specifically).

## Full Forms

- **JSON** = JavaScript Object Notation
- **ORM** = Object Relational Mapper
- **SQL** = Structured Query Language

## Identity & Safety

- **Authentication (AuthN)** — *Who are you?* (login)
- **Authorization (AuthZ)** — *What are you allowed to do?* (permissions) — happens **after** authentication.
- **Hashing** — one-way scrambling of passwords so even the server doesn't store/know the real password.

### JWT (JSON Web Token)

Flow after login:
1. User logs in (username/password)
2. Backend verifies → generates a **JWT**
3. Backend sends JWT back to user
4. User stores it and attaches it to every future request (like an ID badge)
5. Backend checks: valid + not expired? → lets them in, without re-checking the password every time

**Structure — 3 parts separated by dots:**

```
HEADER.PAYLOAD.SIGNATURE
```

| Part | Contains | Example |
|---|---|---|
| Header | Algorithm info | `{"alg": "HS256", "typ": "JWT"}` |
| Payload | Actual data/claims | `{"user_id": 12, "username": "ram", "exp": 1764000000}` |
| Signature | Hash of header+payload+secret key | unforgeable — breaks if payload is tampered with |

**Critical nuance:** Header and Payload are only **encoded**, not encrypted — anyone can decode and read them. Only the signature is secret-protected. **Never put passwords or sensitive data inside a JWT payload.**

## Architecture Terms (quick reference)

- **Middleware** — code that runs *between* an incoming request and your actual logic (e.g. checking auth before letting the request through).
- **Environment Variables (.env)** — secrets (API keys, passwords) kept out of your code.
- **Monolith vs Microservices** — one big app vs. many small apps talking to each other. Start with monolith.
- **Caching** — storing a quick-access copy of data to avoid redoing expensive work (e.g. Redis).
- **Async / Concurrency** — handling multiple things without idle waiting — important for AI backend work since model API calls are slow.