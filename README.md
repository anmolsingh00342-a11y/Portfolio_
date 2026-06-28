# 🎓 EduTrack — School Management System

A full-stack school management system with **Student** and **Teacher** login, attendance, grades, timetable, and announcements.

---

## Folder Structure

```
school-management-system/
├── backend/
│   ├── config/
│   │   └── db.js                 # SQLite connection + schema bootstrap
│   ├── database/
│   │   ├── schema.sql            # All table definitions
│   │   └── seed.js               # Demo data seeder
│   ├── middleware/
│   │   └── auth.js               # JWT verify + role guard
│   ├── routes/
│   │   ├── auth.routes.js        # /api/auth/*
│   │   ├── class.routes.js       # /api/classes/*
│   │   ├── student.routes.js     # /api/students/*
│   │   ├── attendance.routes.js  # /api/attendance/*
│   │   ├── grade.routes.js       # /api/grades/*
│   │   ├── timetable.routes.js   # /api/timetable/*
│   │   └── announcement.routes.js# /api/announcements/*
│   ├── utils/
│   │   ├── asyncHandler.js       # Async error wrapper
│   │   └── lookups.js            # Shared DB helpers
│   ├── .env.example
│   ├── package.json
│   └── server.js                 # Express entry point
└── frontend/
    ├── index.html                # Login page (student / teacher tabs)
    ├── student-dashboard.html    # Full student portal
    ├── teacher-dashboard.html    # Full teacher portal
    ├── css/
    │   └── dashboard.css         # Shared dashboard styles
    └── js/
        └── api.js                # Shared fetch client + helpers
```

---

## Setup

### 1. Install dependencies
```bash
cd backend
npm install
```

### 2. Configure environment
```bash
cp .env.example .env
# Edit .env and change JWT_SECRET to a long random string
```

### 3. Seed the database (creates demo accounts + sample data)
```bash
npm run seed
```

### 4. Start the server
```bash
npm start         # production
# or
npm run dev       # development with auto-reload (nodemon)
```

Server starts at **http://localhost:5000**

### 5. Open the frontend
Open `frontend/index.html` in any browser (no build step needed).

---

## Demo Accounts

| Role    | Email                   | Password     |
|---------|-------------------------|--------------|
| Admin   | admin@school.test       | Admin@123    |
| Teacher | teacher@school.test     | Teacher@123  |
| Student | student@school.test     | Student@123  |

---

## API Reference

All protected routes require `Authorization: Bearer <token>` header.

### Auth
| Method | Path               | Body / Params                                | Auth     |
|--------|--------------------|----------------------------------------------|----------|
| POST   | /api/auth/login    | `{ email, password }`                        | None     |
| POST   | /api/auth/register | `{ name, email, password, role, …extras }`   | None     |
| GET    | /api/auth/me       |                                               | Any      |

### Classes
| Method | Path                         | Notes              |
|--------|------------------------------|--------------------|
| GET    | /api/classes                 | List all           |
| GET    | /api/classes/:id/students    | Roster             |
| POST   | /api/classes                 | Create             |

### Students
| Method | Path               | Notes          |
|--------|--------------------|----------------|
| GET    | /api/students      | Teacher/admin  |
| GET    | /api/students/:id  | Self or staff  |
| PUT    | /api/students/:id  | Self or staff  |

### Attendance
| Method | Path                            | Notes              |
|--------|---------------------------------|--------------------|
| POST   | /api/attendance                 | Mark (teacher)     |
| GET    | /api/attendance?classId=&date=  | Class view         |
| GET    | /api/attendance/my              | Student's own      |
| GET    | /api/attendance/student/:id     | Staff view         |

### Grades
| Method | Path                        | Notes          |
|--------|-----------------------------|----------------|
| POST   | /api/grades                 | Record (teacher)|
| GET    | /api/grades/my              | Student's own  |
| GET    | /api/grades/student/:id     | Staff view     |
| GET    | /api/grades/class/:classId  | Class summary  |
| DELETE | /api/grades/:id             | Teacher/admin  |

### Timetable
| Method | Path                        | Notes         |
|--------|-----------------------------|---------------|
| GET    | /api/timetable/my           | Personalised  |
| GET    | /api/timetable/class/:id    | By class      |
| POST   | /api/timetable              | Teacher/admin |
| DELETE | /api/timetable/:id          | Teacher/admin |

### Announcements
| Method | Path                   | Notes         |
|--------|------------------------|---------------|
| GET    | /api/announcements     | Filtered list |
| POST   | /api/announcements     | Teacher/admin |
| DELETE | /api/announcements/:id | Teacher/admin |

---

## Tech Stack

- **Backend**: Node.js, Express, better-sqlite3, bcryptjs, jsonwebtoken
- **Database**: SQLite (single file, `backend/database/school.db`)
- **Frontend**: Plain HTML + CSS + Vanilla JS (no framework needed)

---

## Production Tips

1. Change `JWT_SECRET` in `.env` to a cryptographically random string.
2. Restrict `CORS_ORIGIN` to your actual frontend domain.
3. Lock the `/api/auth/register` endpoint behind admin auth once your accounts are created.
4. Use a reverse proxy (nginx / Caddy) in front of the Express server.
5. For larger schools, swap SQLite for PostgreSQL — the queries are standard SQL.
