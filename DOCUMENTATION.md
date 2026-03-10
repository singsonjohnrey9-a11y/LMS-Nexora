# 📘 Nexora — Comprehensive System Documentation

## 🔗 Table of Contents

1. [Introduction](#1-introduction)
2. [Problem Statement & Why Nexora Exists](#2-problem-statement--why-nexora-exists)
3. [How It Works](#3-how-it-works)
4. [Why It Works](#4-why-it-works)
5. [Technology Stack](#5-technology-stack)
6. [System Architecture](#6-system-architecture)
7. [Features & Functionalities](#7-features--functionalities)
8. [Core Functions Reference](#8-core-functions-reference)
9. [Database Schema](#9-database-schema)
10. [Security Architecture](#10-security-architecture)
11. [System Flowcharts](#11-system-flowcharts)
12. [How Nexora Helps People & Solves Problems](#12-how-nexora-helps-people--solves-problems)
13. [Deployment & Infrastructure](#13-deployment--infrastructure)
14. [File Structure](#14-file-structure)
15. [Conclusion](#15-conclusion)

---

## 1. Introduction

**Nexora** is a state-of-the-art, gamified academic platform engineered specifically for schools and Information Technology (I.T.) departments. It completely transforms standard learning methodologies into an interactive, competitive, and highly collaborative web-based experience. By combining elements such as real-time PvP code battles, bracketed tournaments, dynamic typing contests, AI-powered quiz generators, and integrated social features, Nexora creates a 360-degree educational ecosystem. Designed to emulate best-in-class e-learning and social platforms, Nexora is the ultimate bridge between academic theory and practical, engaging application.

---

## 2. Problem Statement & Why Nexora Exists

Traditional I.T. education battles several persistent challenges that hinder student growth:
*   **Low Engagement:** Passive learning setups lacking interactivity lead to student disinterest.
*   **Absence of Competitive Motivation:** Standard grading doesn't inspire the drive to excel and out-perform like gamified systems do.
*   **Fragmented Tools:** Students juggle different platforms for coding (IDEs), communication (Messenger), and testing (Canvas/Moodle).
*   **Manual Administrative Overhead:** Teachers lose valuable time manually checking quizzes, grading code submissions, and tracking class analytics.
*   **Lack of Collaboration Ecosystem:** Students struggle to find study buddies or collaborate seamlessly on academically focused platforms.

**Nexora exists to solve these issues head-on.** It centralizes code execution, automated assessments, anti-cheat test environments, and social interactions under one roof. Gamification via streaks, ELO rankings, and achievements gives students a profound reason to keep logging in and improving.

---

## 3. How It Works

Nexora operates through a decoupled **Frontend (React)** and **Backend (Django)** architecture communicating via REST APIs and WebSockets.

*   **For Students:** A student logs into their dashboard, joins their designated Section using a join code, and gains access to their assignments. They can seamlessly jump into the Code Compiler to participate in real-time PvP Battles or Daily Challenges, earning points and climbing the Leaderboard. They can also take timed quizzes, read teacher announcements on the Blog, or find classmates on the Study Buddy page.
*   **For Teachers:** An instructor accesses the Teacher Dashboard to create Sections, publish Blog posts, format Quiz sets (or auto-generate them using AI), and assign them to specific sections. Grading is entirely automated, and analytics are provided immediately.
*   **The Engine:** When a student writes code, the code is sent securely to an isolated **Judge0** execution engine (running in Docker), which compiles the code, tests it against invisible test cases, and returns the result (pass/fail, execution time, memory usage) in real time.

---

## 4. Why It Works

Nexora succeeds because it leverages human psychology and robust technical foundations:
1.  **Instant Gratification & Feedback:** Using Judge0 and WebSockets, students know instantly if their code runs correctly or if they selected the right quiz answer.
2.  **Gamification:** The strategic implementation of an ELO rating system (similar to competitive games like chess or esports) pairs students fairly and drives an intrinsic desire to level up their ranks.
3.  **Frictionless Experience:** Providing an in-browser code editor (Monaco Editor) eliminates the overhead of compiling software locally on diverse, sometimes underpowered student laptops.
4.  **Social Connectivity:** The "Lost & Found" board, "Social Feed," and "Messaging" features inherently keep users returning to the platform for updates beyond just schoolwork.

---

## 5. Technology Stack

*   **Frontend:**
    *   **Core:** React 18, Vite, React Router v6
    *   **Styling & UI:** Vanilla CSS, Lucide-React (Icons)
    *   **Advanced UI:** Monaco Editor (Code Editing), Three.js + React Three Fiber + Rapier 3D (Tower Defense Game)
*   **Backend:**
    *   **Core:** Python 3.12, Django 5.x, Django REST Framework (DRF)
    *   **Real-time & Async:** Django Channels, Daphne Server
    *   **Authentication:** SimpleJWT (JSON Web Tokens)
*   **Database & Infrastructure:**
    *   **Databases:** SQLite (Configurable to PostgreSQL for Production), Redis (for Judge0 & WebSockets)
    *   **Code Execution Engine:** Judge0 CE (Containerized via Docker/Docker Compose)
*   **Third-Party AI Integrations:**
    *   Google Gemini AI & OpenAI GPT (Fallback) for Quiz Generation and Code Explanations.

---

## 6. System Architecture

Nexora utilizes a **Client-Server Architecture** augmented by real-time streams and sandboxed containers.

1.  **Client Tier (React SPA):** Handles all visual interactions. Communicates with the backend using JWTs attached to HTTP headers.
2.  **Application Tier (Django + Channels):** Exposes 12 distinct modular Django apps (e.g., `quiz`, `compiler`, `classroom`, `social`). Channels manages persistent WebSocket connections (`ws/battle/`, `ws/notifications/`) to broadcast instantaneous updates.
3.  **Data Tier (SQLite/PostgreSQL):** Stores persistent application data—users, quiz answers, assignments, social posts.
4.  **Execution Tier (Judge0):** A highly secured sandbox that receives code snippets, safely compiles/runs them against defined test cases across 40+ programming languages, and relays standard out (stdout) and errors securely.

---

## 7. Features & Functionalities

*   **🎓 Gamified Quiz Arena:** Timed quizzes by subject and difficulty. Enforces anti-cheat mechanics (tracking tab-switches).
*   **💻 Code Battle (PvP):** Real-time 1v1 execution battles mapped to ELO ratings and rank progression.
*   **🏆 Tournaments:** Bracket-based automated tournaments where teachers act as admins and students spectate matches live.
*   **⌨️ Typing Contest:** Fast-paced typing tests evaluating WPM (Words Per Minute) and accuracy.
*   **🤖 AI Integrations:** Automated Quiz generation via Gemini AI, and an AI tutor for code explanations.
*   **👨‍🏫 Teacher Classroom:** Effortless Section and student management, auto-grading, and Assignment dispatch.
*   **💬 Integrated Socials:** Complete with a Social Feed, Direct/Group Messaging, Teacher Blog, and an interactive Study Buddy finder.
*   **🎒 Lost & Found:** A digital campus board for items lost or recovered on school grounds.
*   **🎮 Tower Defense Game:** A fully integrated 3D game rewarding student logic and breaks from intensive coding.
*   **📊 Grade Calculator:** Computes final grades using OCR (Optical Character Recognition) to scrape physical test papers directly into the system.

---

## 8. Core Functions Reference

*   `POST /api/auth/login/` - Issues Access and Refresh JWT Tokens.
*   `POST /api/quiz/start/` - Initializes a Quiz Session and returns shuffled questions.
*   `POST /api/quiz/submit/` - Auto-evaluates answers, terminates the timer, and calculates scores.
*   `POST /api/compiler/run/` - Transmits user code to Judge0 for sandbox execution.
*   `POST /api/compiler/battle/start/` - Enqueues a user for WebSocket-enabled matchmaking.
*   `POST /api/classroom/sections/join/` - Maps a student payload to a specific Section ID using a Join Code.

*(WebSockets: `ws/battle/`, `ws/tournament-chat/`, `ws/section-chat/`)*

---

## 9. Database Schema

The database relies on strong relational models grouped by their Django Apps. Highlights include:

*   **Users (`accounts`):** `CustomUser` mapping standard data to Roles (`student`, `teacher`, `admin`).
*   **Learning (`quiz`, `compiler`, `classroom`):**
    *   `Section` -> 1:M `SectionMembership`, 1:M `SectionAssignment`
    *   `Question` -> foreign key to `Subject`. Handled via `QuizSession` and `QuizAnswer`.
    *   `CodeChallenge` evaluates against `TestCase` sets. Tested by student `CodeSubmission`.
*   **Social & Progression (`social`, `leaderboard`):**
    *   `PlayerStats` links 1:1 with `CustomUser` tracking ELO, Streak, and Wins.
    *   `Post`, `Like`, `Comment` to handle timeline generation.

---

## 10. Security Architecture

*   **Authentication & Authorization:** Protected by stateless JSON Web Tokens (SimpleJWT). Endpoints strictly enforce Role-Based Access Control (RBAC) ensuring students cannot access teacher-level views or APIs.
*   **Anti-Cheat Measures:** The frontend continuously listens to `document.visibilityState` to flag Tab Switching offenses during quizzes. Answers are shuffled randomly per session. Questions apply strict TTL (Time to Live) limits.
*   **Safe Execution:** Code is **never** executed on the web server itself. All executions are decoupled to isolated Docker containers running the Judge0 engine.
*   **CORS & CSRF:** Handled native to Django configurations preventing malicious cross-origin forgery.

---

## 11. System Flowcharts

### PvP Code Battle Flow
1. **Matchmaking:** User requests duel -> Joined via `ws/battle/`.
2. **Countdown:** Server synchronizes countdown visually on both clients.
3. **Execution:** Both users fetch identical `CodeChallenge`.
4. **Testing:** Client pushes submission -> Backend sends code to Judge0.
5. **Evaluation:** Judge0 responds -> Backend resolves test cases -> Winner detected.
6. **Broadcasting:** Status broadcasted via WebSocket to end game and allocate ELO shifts.

---

## 12. How Nexora Helps People & Solves Problems

*   **Empowers Teachers:** Drastically reduces overhead surrounding assignments, quiz generation (using AI), and grading, freeing time for active student mentoring.
*   **Motivates Students:** Transforms dreaded coding homework into a pursuit for rank prestige and daily streaks.
*   **Streamlines I.T. Hardware Constraints:** Gives students robust compiling powers through a web browser, negating the requirement for specialized high-spec computing hardware to simply practice algorithms.
*   **Encourages Campus Synergy:** Creates a digital hub spanning all subjects, years, and interests, seamlessly tying academic pursuit with peer socialization.

---

## 13. Deployment & Infrastructure

The application has been deployed using modern CI/CD practices directly originating from GitHub repositories.

*   **Frontend Deployment (Vercel):**
    *   The React/Vite Single Page Application is hosted on Vercel for fast global edge-delivery, seamless SSL routing, and automatic artifact building on push.
*   **Backend Deployment (Railway):**
    *   The Django REST API database and ASGI Channels server are deployed dynamically on Railway. 
    *   Railway securely passes `.env` configurations (e.g., specific `VITE_API_URL` routing strings) at runtime in a scalable containerized form without tracking `.env` to source control.
*   **Third-Party Docker Configurations:**
    *   Judge0 and Redis depend on dedicated instance setups as defined in the associated `docker-compose.yml` for isolated compute capacity.

---

## 14. File Structure

```text
LMS-Nexora/
│
├── backend/                  # Django Python Server
│   ├── accounts/             # Auth & Registration
│   ├── compiler/             # Judge0 REST hooks & WebSockets
│   ├── classroom/            # Section & Assignment APIs
│   ├── quiz/                 # Core Exam Logic
│   ├── config/               # Settings & Entry Points
│   ├── manage.py
│   └── requirements.txt
│
├── frontend/                 # React SPA Client
│   ├── public/
│   ├── src/
│   │   ├── api/              # Axios request handlers
│   │   ├── components/       # Reusable layout fragments
│   │   ├── context/          # React Auth/Theme States
│   │   ├── pages/            # Mapped to Route URLs
│   │   └── styles/           # Global CSS definitions
│   ├── index.html
│   └── package.json
│
├── docker-compose.yml        # Infrastructure definitions for Judge0
└── DOCUMENTATION.md          # This file
```

---

## 15. Conclusion

**Nexora** represents a monumental leap forward for institutional software within Information Technology education. It leaves behind the archaic, rigid mold of standard learning management systems and creates a dynamic, competitive, and highly rewarding universe. Unifying sandboxed code execution, AI content generation, automated analytics, and gamified socialization under a single umbrella—managed easily by Vercel and Railway deployments—Nexora proves that an educational platform can be as thrilling as it is functionally brilliant.
