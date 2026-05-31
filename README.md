# 🌿 Myths and Legends Website WWM&L

[![React](https://img.shields.io/badge/Frontend-React-blue?logo=react)](https://react.dev/)
[![Netlify](https://img.shields.io/badge/Deploy-Netlify-00C7B7?logo=netlify)](https://www.netlify.com/)
[![Node.js](https://img.shields.io/badge/Backend-Node.js-green?logo=node.js)](https://nodejs.org/)
[![Status](https://img.shields.io/badge/status-in%20development-yellow)]()

A modular full-stack web application with a React frontend, evolving backend API layer, and a temporary JSON-based data system designed for rapid iteration and future scalability.

---

# 🧠 Architecture Overview
---

## 🧩 System Design

```text
┌──────────────────────────────┐
│        🌐 Frontend           |
│        React (Netlify)       |
│                              │
│  • Login screens             │
│  • Deity browsing            │
│  • Comments UI               │
└──────────────┬───────────────┘
               │ API calls
               ▼
┌──────────────────────────────┐
│     ⚙️ Backend API Layer      │
│   Node.js / Choreo service   │
│                              │
│  • Authentication            │
│  • CRUD operations           │
│  • User management           │
│  • Comments handling         │
└──────────────┬───────────────┘
               │ reads/writes
               ▼
┌──────────────────────────────┐
│      🗄️ Data Layer           │
│        JSON file             │
│                              │
│  • Temporary storage         │
│  • Mock database             │
│                              │
│  Future: Postgres / MongoDB  │
└──────────────────────────────┘
```