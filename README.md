# HealthSync

HealthSync is a MERN healthcare appointment system where:

- Patients can register, log in, and book appointments
- Doctors can log in with their name and approve/reject appointments
- Appointment data is stored in MongoDB and status updates are persistent

## Tech Stack

- Frontend: React 18, React Router, Axios, CSS
- Backend: Node.js, Express.js
- Database: MongoDB with Mongoose
- Auth: JWT (patient login)

## Project Structure

```text
HealthSync/
├── backend/
│   ├── server.js
│   ├── models/
│   ├── routes/
│   └── middleware/
└── frontend/
    ├── src/
    └── public/
```

## Environment Setup

### Backend env

1. Go to backend folder:
   ```bash
   cd backend
   ```
2. Copy env example:
   ```bash
   cp .env.example .env
   ```
3. Update `.env` values:
   ```env
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_secret_key
   PORT=5001
   ```

Note:
- If port `5000` is free in your system, you can use `PORT=5000`.
- If port `5000` is busy, keep `PORT=5001`.

### Frontend env

1. Go to frontend folder:
   ```bash
   cd ../frontend
   ```
2. Copy env example:
   ```bash
   cp .env.example .env
   ```
3. Set API base URL to match backend port:
   ```env
   REACT_APP_API_BASE_URL=http://localhost:5001/api
   ```

## Install Dependencies

From the project root:

```bash
cd backend && npm install
cd ../frontend && npm install
```

## Run the Project

Use two terminals from project root.

### Terminal 1: Start backend

```bash
cd backend
npm run dev
```

Expected logs:
- `MongoDB connected successfully`
- `Server running on port ...`

### Terminal 2: Start frontend

```bash
cd frontend
npm start
```

App URLs:
- Frontend: `http://localhost:3000`
- Backend API: `http://localhost:5001/api` (or `5000` if configured)

## Stop the Project

### Normal stop

- In frontend terminal: press `Ctrl + C`
- In backend terminal: press `Ctrl + C`

### Force stop (if needed)

```bash
# stop frontend (3000)
lsof -ti:3000 | xargs kill -9

# stop backend (5001)
lsof -ti:5001 | xargs kill -9
```

## API Endpoints

Base URL: `/api`

### Auth

- `POST /auth/register`
- `POST /auth/login`

### Appointments

- `GET /appointments`
- `POST /appointments`
- `PUT /appointments/:id`

## Functional Workflow

1. Patient registers and logs in.
2. Patient books an appointment.
3. Appointment is saved to MongoDB with status `Pending`.
4. Doctor logs in with doctor name.
5. Doctor sees appointments filtered by doctor name.
6. Doctor approves/rejects appointment.
7. Updated status is saved and shown in UI.

## Login Credentials

### Patient

- No default patient credentials are hardcoded.
- Create patient using Register page, then log in with the same email/password.

### Doctor

- Doctor login is name-based in current version.
- Enter any non-empty doctor name (preferably same name used in appointment doctor field).

## Common Troubleshooting

### Registration failed

Check:

1. Backend is running.
2. Frontend `.env` API URL matches backend port.
3. MongoDB connection string is valid.

### Port conflict

If `5000` is already in use, switch backend to `5001` and update frontend `.env` API URL accordingly.

## Build Frontend

```bash
cd frontend
npm run build
```

## Notes for Project Demo

- Show patient registration and login.
- Show appointment booking and pending status.
- Show doctor login and status update (approve/reject).
- Refresh page to prove data persistence from MongoDB.