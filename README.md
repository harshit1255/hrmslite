# HRMS Lite — Human Resource Management System

A lightweight, production-grade HR management tool for tracking employees and daily attendance.

---

## Live Demo

|                 | URL                                           |
| --------------- | --------------------------------------------- |
| **Frontend**    | _(Deploy to Vercel — see instructions below)_ |
| **Backend API** | _(Deploy to Render — see instructions below)_ |
| **API Docs**    | `<backend-url>/docs`                          |

---

## Tech Stack

| Layer          | Technology                                 |
| -------------- | ------------------------------------------ |
| **Frontend**   | React 18 + Vite                            |
| **Backend**    | Python 3.11 + FastAPI                      |
| **Database**   | In-memory (easily swappable to PostgreSQL) |
| **Styling**    | Pure CSS (no UI library)                   |
| **Fonts**      | Sora + JetBrains Mono (Google Fonts)       |
| **Deployment** | Vercel (frontend) + Render (backend)       |

---

## Features

### Core

- Add, view, and delete employees (ID, name, email, department)
- Mark daily attendance (Present / Absent) per employee
- View all attendance records with filters (by employee, by date)
- Server-side validation (required fields, email format, duplicate detection)
- Proper HTTP status codes and error messages

### Bonus

- Dashboard with department breakdown and today's summary
- Attendance statistics per employee (total days, present %, color-coded bars)
- Search employees by name, ID, or department
- Toast notifications for all actions
- Fully responsive (mobile-friendly sidebar)
- Loading, empty, and error states throughout

---

## Running Locally

### Prerequisites

- Node.js 18+
- Python 3.11+

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/hrms-lite.git
cd hrms-lite
```

### 2. Start the Backend

```bash
cd hrms-backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

API will be available at: `http://localhost:8000`  
Swagger docs: `http://localhost:8000/docs`

### 3. Start the Frontend

```bash
cd hrms-frontend
npm install
# Create .env.local
echo "VITE_API_URL=http://localhost:8000" > .env.local
npm run dev
```

App will be available at: `http://localhost:3000`

---

## API Reference

### Employees

| Method   | Endpoint          | Description                               |
| -------- | ----------------- | ----------------------------------------- |
| `GET`    | `/employees`      | List all employees                        |
| `POST`   | `/employees`      | Create a new employee                     |
| `GET`    | `/employees/{id}` | Get employee by ID                        |
| `DELETE` | `/employees/{id}` | Delete employee (also removes attendance) |

**Create Employee payload:**

```json
{
  "employee_id": "EMP001",
  "full_name": "Priya Sharma",
  "email": "priya@company.com",
  "department": "Engineering"
}
```

### Attendance

| Method | Endpoint      | Description                                      |
| ------ | ------------- | ------------------------------------------------ |
| `GET`  | `/attendance` | List all records (filter: `?employee_id=&date=`) |
| `POST` | `/attendance` | Mark attendance (upserts same employee+date)     |

**Mark Attendance payload:**

```json
{
  "employee_id": "EMP001",
  "date": "2026-02-25",
  "status": "Present"
}
```

### Error Responses

All errors follow the format:

```json
{ "detail": "Human-readable error message" }
```

Common status codes:

- `400` — Validation error
- `404` — Resource not found
- `409` — Duplicate (employee ID or email already exists)
- `422` — Unprocessable entity (missing/malformed fields)

---

## Deployment

### Backend → Render

1. Push `hrms-backend/` folder to GitHub
2. Go to [render.com](https://render.com) → New Web Service
3. Connect your repo, set:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
4. Deploy. Copy the URL.

### Frontend → Vercel

1. Push `hrms-frontend/` folder to GitHub
2. Go to [vercel.com](https://vercel.com) → New Project
3. Import the repo, set:
   - **Environment Variable:** `VITE_API_URL` = `https://your-render-app.onrender.com`
4. Deploy.

---

## Project Structure

```
hrms-lite/
├── hrms-backend/
│   ├── main.py              # FastAPI app with all routes
│   ├── requirements.txt
│   └── render.yaml          # Render deployment config
│
├── hrms-frontend/
│   ├── index.html
│   ├── vite.config.js
│   ├── package.json
│   └── src/
│       ├── main.jsx          # React entry point
│       └── App.jsx           # Single-file React app
│
└── README.md
```

---

## Assumptions & Limitations

- **Single admin user** — No authentication required (as specified)
- **Attendance upsert** — Marking attendance for the same employee on the same date updates the existing record
- **No leave/payroll** — Out of scope per requirements
- **Departments** — Predefined list (Engineering, Product, Design, Marketing, HR, Finance, Operations, Sales); easily configurable

---

## Upgrading to PostgreSQL

```bash
pip install sqlalchemy psycopg2-binary alembic
```

Set `DATABASE_URL` environment variable on Render and update `main.py` accordingly.
