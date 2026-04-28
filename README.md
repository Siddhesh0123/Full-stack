# 📊 Field Operations Task & Visit Management System

## 🚀 Overview
A complete **full-stack Field Operations Management System** with:

- Role-Based Access Control (RBAC)
- Task & Visit lifecycle management
- Mock AI-powered insights
- SQL-based reporting and analytics

This system simulates real-world field operations workflows where managers assign tasks, field agents perform visits, and auditors monitor system activity.

---

## 🏗️ Architecture

| Layer        | Tech                         | Location      |
|-------------|------------------------------|--------------|
| Backend API | Node.js + Express + SQLite   | `backend/`   |
| Frontend    | React 18 + Vite              | `frontend/`  |
| Database    | SQLite (file-based)          | `backend/db/fieldops.db` |
| Auth        | JWT + bcryptjs               | Stateless |

---

## 🔐 Authentication & RBAC

- JWT authentication (24-hour expiry)
- 5 user roles with granular permissions:

| Role | Access |
|------|-------|
| Admin | Full access (CRUD, global scope) |
| Regional Manager | Region-level access |
| Team Lead | Team-level assignment & monitoring |
| Field Agent | Own tasks and visits only |
| Auditor | Read-only access |

- Scope filtering enforced in SQL queries:
  - Region-based
  - Team-based
  - Self-based

---

## 📋 Task Management

- Create, assign, update, and list tasks
- Priority levels:
  - Critical, High, Medium, Low
- Status workflow:
  - Features:
- Search & filtering
- Task detail page with visit history
- Assignment sidebar

---

## 📍 Visit Tracking

- Visit lifecycle:
  - Features:
- Start & complete visits
- Add visit notes
- Outcome tracking
- Split-panel UI (list + detail)

---

## 🤖 Mock AI Integration

- Implemented via `mockAI.service.js`
- Features:
- Keyword-based risk detection (low/medium/high)
- Topic extraction from notes
- Structured AI output:
  - Summary
  - Follow-up recommendation
  - Risk flag
  - Suggested next action

- Data stored in:
  
---

## 📜 Activity Logging

Tracks:
- Task creation
- Task assignment
- Status changes
- Visit started/completed
- Notes added

Features:
- Filterable logs
- Pagination (20 per page)

---

## 📊 SQL Reporting

### ✔ Required Reports
1. Pending Tasks by Region & Team  
2. Agent Performance (avg completion time, success rate)  
3. Visits Completed in Last 7 Days  

### ⭐ Bonus
- Task Status Distribution by Manager  

---

## 🗄️ Database Schema

Total Tables: **8**

- roles  
- regions  
- teams  
- users  
- employee_profiles  
- tasks  
- visits  
- visit_ai_outputs  
- activity_logs  

---

## 🌱 Seed Data

- 4 Regions: North, South, East, West  
- 8 Teams (2 per region)  
- 10 Users across all roles  
- 14 Tasks  
- 10 Visits  
- 2 AI Outputs  
- 14 Activity Logs  

---

## 🔌 API Endpoints

| Endpoint | Method | Description |
|----------|--------|------------|
| `/api/auth/login` | POST | Login & JWT |
| `/api/auth/me` | GET | Current user |
| `/api/tasks` | GET | List tasks |
| `/api/tasks/:id` | GET | Task detail |
| `/api/tasks` | POST | Create task |
| `/api/tasks/:id` | PUT | Update task |
| `/api/tasks/:id/assign` | PUT | Assign task |
| `/api/tasks/agents/list` | GET | Agents list |
| `/api/visits` | GET/POST | List/Create visits |
| `/api/visits/:id/start` | PUT | Start visit |
| `/api/visits/:id/complete` | PUT | Complete visit |
| `/api/visits/:id/notes` | PUT | Add notes + AI |
| `/api/visits/:id/ai-insights` | GET | AI output |
| `/api/dashboard` | GET | Dashboard stats |
| `/api/reports/*` | GET | Reports |
| `/api/reports/activity-logs` | GET | Logs |

---

## 🎨 Frontend Pages

| Page | Features |
|------|---------|
| Login | Glassmorphism UI, quick login |
| Dashboard | Stats cards, activity feed |
| Task List | Search, filter, create modal |
| Task Detail | Visits, AI insights, assign |
| Visits | Split-panel UI, notes, AI |
| Reports | 4 tabbed analytics views |
| Activity Logs | Filtered audit trail |

---

## ✅ Testing Results

| Test | Result |
|------|-------|
| Health check | ✅ OK |
| Admin login | ✅ JWT generated |
| Dashboard (Admin) | ✅ 14 tasks, 10 visits |
| Tasks (Admin) | ✅ 14 tasks |
| Tasks (Agent) | ✅ Scope filtered |
| RBAC | ✅ 403 enforced |
| Reports | ✅ Working |
| Frontend | ✅ Running on Vite |

---

## ▶️ How to Run

### 🔹 Backend
```bash
cd backend
npm install
node db/seed.js
node server.js


### Demo Credentials
Role	Username	Password
Admin	admin	admin123
Regional Manager	rm_north	rm123
Regional Manager	rm_south	rm123
Team Lead	tl_alpha	tl123
Team Lead	tl_charlie	tl123
Field Agent	agent1	agent123
Field Agent	agent2	agent123
Field Agent	agent3	agent123
Field Agent	agent4	agent123
Auditor	auditor	audit123


🔮 Future Improvements
Deploy backend (Render / Railway)
Deploy frontend (Vercel)
Replace mock AI with real LLM
Add notifications system
Add mobile app support

Author
Siddhesh Gaykar
