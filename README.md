# Quantera Technology Backend

Backend server for the Quantera Technology Pvt Ltd website.

## Features

- Serves the main website at `/`
- Public document upload at `/upload-document`
- Role-based portals:
  - User: `/userlogin`
  - Team / Caller: `/teamlogin`
  - Admin: `/backend`
- Public user registration at `/register`
- Admin user management in the admin dashboard
- Contact form API at `/api/contact`
- Document upload/list/download/status APIs
- JSON-file storage for users, documents, inquiries, and sessions

## Run

```bash
npm install
npm start
```

Open `http://localhost:3000`.

## Demo Credentials

- Admin: `admin@quanteratechnology.com` / `Admin@123`
- Team: `team@quanteratechnology.com` / `Team@123`
- User: `user@quanteratechnology.com` / `User@123`

## API Overview

- `GET /api/healthregister`
- `POST /api/auth/`
- `POST /api/contact`ut`
- `GET /api/users` (admin)
- `POST /api/sers` (admin)
- `POST /api/users/:id/rese-password (admin)
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `POST /api/documents` (multipart form-data, field `file`)
- `GET /api/documents`
- `GET /api/documents/:id/download`
- `PATCH /api/documents/:id/status`
- `GET /api/dashboard/stats`
# Qunatera-Technology-Pvt-Ltd
