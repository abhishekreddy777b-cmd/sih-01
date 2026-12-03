# VELORA — Capacity Connect
### AI-Driven Digital Capacity-Building & Skill Gap Ecosystem

**Smart India Hackathon 2026 (SIH 2026) • Problem Statement ID: SIH26075**  
**Ministry / Organization:** Ministry of Earth Sciences (MoES) / India Meteorological Department (IMD)

---

## Project Description

**VELORA — Capacity Connect** is a role-based digital learning, competency mapping, and skill gap resolution platform built for the **Ministry of Earth Sciences (MoES)** and its constituent institutes (**IMD, INCOIS, IITM, NCMRWF, NIOT**).

The platform automates the complete personnel capacity-building lifecycle:

```text
PROFILE ──▶ ASSESS ──▶ ANALYZE ──▶ IDENTIFY SKILL GAP ──▶ RECOMMEND ──▶ LEARN ──▶ PRACTICE ──▶ REASSESS ──▶ CERTIFY
```

By comparing personnel competency scores against MoES operational benchmarks, VELORA identifies skill deficits, recommends targeted micro-courses and senior domain trainers, tracks progress through live classrooms and assessments, and issues verifiable digital credentials.

---

## Technologies Used

### Frontend
- **Framework & Build Tool:** React 18, Vite 5
- **Routing:** React Router DOM v6
- **Data Visualization:** Recharts (Radar charts, bar charts, readiness analytics)
- **Icons & Utilities:** Lucide React, date-fns
- **Styling:** Custom CSS design system (responsive layout, glassmorphic dark UI)

### Backend
- **Runtime & Framework:** Node.js, Express.js
- **Database:** SQLite via `sql.js` (WebAssembly SQLite driver with zero native build dependencies)
- **Authentication & Security:** JSON Web Tokens (`jsonwebtoken`), `bcryptjs` password hashing
- **File Uploads & Utilities:** `multer`, `uuid`, `dotenv`, `cors`

---

## Key Features

### Role-Based Portals
- **Trainee Portal:** Competency radar matrix, automated skill gap alerts, personalized course & trainer recommendations, interactive micro-lessons, timed assessments, personal study notes, bookmarks, and earned certificates.
- **Trainer Portal:** Micro-course & module builder, lesson authoring/editing, resource file uploads, assignment creation and grading, question bank management, live classroom hosting with real-time chat and polls, and trainee progress tracking.
- **Admin Director Portal:** Institutional readiness analytics across departments, CSV report exports, system-wide announcement broadcasts, and user personnel moderation (`active`, `inactive`, `suspended`, `flagged`).

### Core Platform Engines
1. **Dynamic Skill Gap Engine (`/api/skill-gaps`):** Calculates competency deficits ($Gap = Target - Current$) against domain benchmarks and assigns severity levels.
2. **Recommendation Engine (`/api/recommendations`):** Maps identified skill gaps to relevant micro-courses and senior subject-matter trainers.
3. **Timed Assessment Engine (`/api/assessments`):** Evaluates timed quizzes, computes scores, updates competency levels in real time, and triggers skill gap recalculations.
4. **Live Classroom & Collaboration (`/api/live-classes`, `/api/messages`):** Supports live sessions with interactive polls, real-time chat, direct messaging, announcements, and notifications.
5. **Verifiable Credentials (`/api/certificates`):** Generates unique certificate IDs with a public verification endpoint for tamper-evident credential validation.

---

## Project Structure

```text
SIH-main/
├── backend/
│   ├── config/          # Database initialization & connection wrapper
│   ├── database/
│   │   ├── schema/      # Database table setup scripts
│   │   └── seed/        # Demo data seeding script (30+ tables)
│   ├── middleware/      # JWT authentication & role authorization
│   ├── routes/          # 20+ modular REST API route handlers
│   └── server.js        # Express application entry point
└── frontend/
    ├── src/
    │   ├── components/  # Reusable Navbar, Sidebar, Footer, and UI components
    │   ├── context/     # AuthContext and ToastContext providers
    │   ├── pages/       # Role dashboards, course builder, assessment & live class views
    │   └── services/    # Centralized API client
    └── vite.config.js   # Vite dev server & /api proxy configuration
```

---

## Execution Instructions

### Prerequisites
- **Node.js** (v18 or higher)
- **npm**

### 1. Start the Backend Server
Open a terminal and run:

```bash
cd backend
npm install
npm run seed
npm start
```
- `npm run seed` initializes the SQLite database (`database/velora.sqlite`) and populates all tables with demo users, competencies, courses, and assessments.
- The backend API server runs on **`http://localhost:5000`**.

### 2. Start the Frontend Application
Open a second terminal and run:

```bash
cd frontend
npm install
npm run dev
```
- The Vite development server runs on **`http://localhost:3000`** and automatically proxies `/api` requests to port `5000`.

### 3. Access the Application
Open **`http://localhost:3000`** in your browser. You can use the one-click role switcher on the landing page/navbar or log in manually with the seeded demo credentials:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Trainee** | `trainee@velora.demo` | `Demo@123` |
| **Trainer** | `trainer@velora.demo` | `Demo@123` |
| **Admin** | `admin@velora.demo` | `Demo@123` |
