go live
# Tracksy

Tracksy is an AI-powered team contribution tracking system. It tracks developer contributions (commits, reviews, docs, meetings) and uses an AI scoring engine to rank members and provide automated insights.

## Prerequisites
- Node.js (v16+ recommended)
- npm or yarn

## Getting Started

### 1. Backend Setup

Open a terminal and navigate to the `backend` directory:
```bash
cd backend
npm install
```

Set up the database and run the seed script:
```bash
npx prisma db push
node db/seed.js
```
*(Note: `npx prisma migrate dev` can also be used, but `db push` is quicker for initial SQLite setup)*

Start the backend server:
```bash
npm run dev
```
The backend will run on `http://localhost:5000`.

### 2. Frontend Setup

Open a new terminal and navigate to the `frontend` directory:
```bash
cd frontend
npm install
```

Start the frontend development server:
```bash
npm run dev
```
The frontend will typically run on `http://localhost:5173`.

## Demo Accounts
Use the following credentials to log in:
- **Email:** `nabiha@tracksy.io` (Admin) or `arjun@tracksy.io` (Member)
- **Password:** `tracksy123`

## Features
- **Face Auth Placeholder**: A simulated biometric login using the camera API.
- **Dashboard**: High-level workspace stats and charts.
- **Analytics**: Deep dive into individual performance with an animated AI score.
- **Team View**: Rankings and fairness index.
- **Task Tracking**: Sprint progress with assignee tracking.

## Tech Stack
- React 18, Vite, TailwindCSS, Recharts
- Node.js, Express, Prisma ORM, SQLite
