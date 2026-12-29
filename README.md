# Hospital & Pharmacy Management System

A full-stack pharmacy and hospital management platform built as a **DBMS course project**. Patients can browse medicines, place orders and view their records; administrators manage stock, orders, patients and hospital contacts.

The repository also keeps the original **Tkinter desktop prototype** (`hospital.py`) that the web app grew out of.

## Features

**Customer portal**
- Sign up, log in (JWT authentication)
- Browse and order medicines
- View order history and records, manage profile

**Admin portal**
- Dashboard with overall statistics
- Stock management for medicines
- Order and patient management
- Hospital contacts directory

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, React Router, Tailwind CSS, Axios, Framer Motion, Lucide icons |
| Backend | FastAPI, SQLAlchemy 2, Pydantic, Uvicorn |
| Auth | JWT (`python-jose`), bcrypt password hashing (`passlib`) |
| Database | MySQL (via PyMySQL) |
| Prototype | Python + Tkinter (`hospital.py`) |

## Database

The schema is in [`schema.sql`](schema.sql): `users`, `patient_profiles`, `medicines`, `orders`, `order_items` and `hospitals`.

## Project structure

```
.
├── backend/               # FastAPI application
│   ├── app/               # routes, models, schemas, auth, CRUD
│   ├── run.py             # starts the API on port 8000
│   ├── seed.py            # creates tables, an admin user and sample data
│   └── requirements.txt
├── pharmacy-frontend/     # React + Vite web app
├── schema.sql             # MySQL schema
└── hospital.py            # original Tkinter desktop prototype
```

## Getting started

### Prerequisites
- Python 3.10+
- Node.js 18+
- A running MySQL server

### 1. Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env             # then edit the values (see below)
python seed.py                   # creates the database objects and sample data
python run.py                    # API on http://localhost:8000
```

Interactive API docs are available at `http://localhost:8000/docs`.

### 2. Frontend

```bash
cd pharmacy-frontend
npm install
npm run dev
```

The Vite dev server proxies API calls to `http://localhost:8000`.

## Configuration

Set these in `backend/.env` (an example file is provided):

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | **Required.** SQLAlchemy URL, e.g. `mysql+pymysql://USER:PASSWORD@localhost:3306/hospital_management_system` |
| `SECRET_KEY` | **Required.** Secret used to sign JWTs. Use a long random value. |
| `ALGORITHM` | JWT algorithm (default `HS256`) |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Token lifetime (default `1440`) |
| `ADMIN_PASSWORD` | Optional password for the seeded admin account |

> **Admin account:** `seed.py` creates `admin@pharmacare.com`. Set `ADMIN_PASSWORD` in `.env` to choose its password; otherwise a random one is generated and printed once when you run the script.

## License

Released under the [MIT License](LICENSE).
