# SecurePay – A Simple and Secure Digital Payment System 💳🔒

<div align="center">

<img src="https://img.shields.io/badge/build-passing-brightgreen" alt="build" />
<img src="https://img.shields.io/badge/license-MIT-blue" alt="license" />
<img src="https://img.shields.io/badge/PRs-welcome-purple" alt="prs welcome" />
<img src="https://img.shields.io/badge/made%20with-💙-lightgrey" alt="made with love" />

</div>

<div align="center">

<img src="https://dummyimage.com/1000x200/0a0a0a/ffffff&text=SecurePay+%7C+Digital+Payment+%2B+Security" alt="Project Banner" />

</div>

> SecurePay is an academic demonstration of a digital payment platform built with standard web technologies. It focuses on secure authentication, balance management, transaction flow, and ledger-style history tracking.

<div align="center">

<a href="https://react.dev/"><img src="https://img.shields.io/badge/React-Frontend-blue" alt="React" /></a>
<a href="https://nodejs.org/"><img src="https://img.shields.io/badge/Node.js-Backend-green" alt="Node.js" /></a>
<a href="https://expressjs.com/"><img src="https://img.shields.io/badge/Express-API-black" alt="Express" /></a>
<a href="https://www.postgresql.org/"><img src="https://img.shields.io/badge/PostgreSQL-DB-336791" alt="PostgreSQL" /></a>
<a href="https://www.mongodb.com/"><img src="https://img.shields.io/badge/MongoDB-NoSQL-4DB33D" alt="MongoDB" /></a>
<a href="https://jwt.io/"><img src="https://img.shields.io/badge/JWT-Auth-orange" alt="JWT" /></a>

</div>

---

### Table of Contents 📑

- [1) Introduction](#1-introduction-)
- [2) Project and Team Information](#2-project-and-team-information)
- [3) Motivation](#3-motivation)
- [4) State of the Art](#4-state-of-the-art)
- [5) Technology Stack](#5-technology-stack)
- [6) Goals](#6-goals)
- [7) Project Approach](#7-project-approach)
- [8) System Architecture](#8-system-architecture)
- [9) Workflow](#9-workflow)
- [10) Visuals & Metrics](#9-visuals--metrics-)
- [11) Project Outcome & Deliverables](#10-project-outcome--deliverables)
- [12) Assumptions](#11-assumptions)
- [13) References](#12-references)
- [14) Installation & Setup](#13-installation--setup)
- [15) License](#14-license)
- [Maintainers](#maintainers)
- [Contact](#contact)

---

### 1) Introduction 🌐

SecurePay aims to provide a simplified, secure digital payment system to demonstrate how web applications manage users, authentication, transactions, and records. This educational project is for the WebSlinger team.

---

### 2) Project Overview 🧑‍💻

- Project: SecurePay – A Simple and Secure Digital Payment System
- Team: WebSlinger
- Members: Mahi Kesiyal, Rohan Pharswan, Rishabh Nauni, Devansh Verma

---

### 3) Motivation 💡

Digital payments are increasingly becoming fundamental. Many small-scale projects fail to reveal the core flow for authentication, transaction handling, and persistence.

SecurePay provides an end-to-end learning project where users can:
- Register and log in
- View balance
- Send money to other users
- Check transaction history

The focus is on secure transfer mechanics, safe data storage, and consistent backend-frontend interactions.

---

### 4) State of the Art / Current Solution 📈

Modern payment systems use strong encryption, multi-factor authentication, fraud detection, and distributed ledger monitoring. For an academic system, we target core operations:
- User authentication
- Balance management
- Transaction recording

This is a simplified reference implementation, not a commercial-grade banking backend.

---

### 5) Technology Stack 🧱

| Layer | Technologies |
|---|---|
| Frontend | React, HTML5, CSS3, JavaScript |
| Backend | Node.js, Express |
| Authentication | JWT, bcrypt |
| Database | PostgreSQL, MongoDB |
| DevOps (Optional) | Docker, GitHub Actions |

---

### 6) Goals 🎯

- Build a functional digital payment web app.
- Implement secure user registration and login.
- Enable user-to-user money transfer.
- Maintain accurate transaction history.
- Ensure proper frontend-backend integration.

---

### 7) Project Approach 🛠️

Architecture:
- Frontend: React (or other JS framework)
- Backend: Node.js + Express
- Database: PostgreSQL / MongoDB

Transaction flow:
1. Request hits backend.
2. Backend authenticates user.
3. Balance updates occur.
4. Transaction gets recorded.
5. Response returns to frontend.

Team task distribution:
- Backend logic
- Frontend UI
- Database handling
- Testing and documentation

---

### 8) System Architecture 🏗️

```mermaid
flowchart LR
  subgraph WebApp
    FE[Frontend UI]
    FE --> BE[Backend API]
  end

  subgraph Backend
    BE --> Auth[JWT Auth]
    BE --> Logic[Transaction Logic]
    BE --> DB[(Database)]
  end

  DB --> Postgres[PostgreSQL]
  DB --> Mongo[MongoDB]

  用户((User)) --> FE
```

---

### 9) Workflow 🔄

1. User registration/login
2. Dashboard shows current balance and history
3. Initiate transfer
4. Backend authentication & validation
5. Decrement sender & increment receiver
6. Create transaction entry
7. Update UI with result

---

### 9) Visuals & Metrics 📊

#### Transaction Path Flow

```mermaid
flowchart LR
    A[User UI] --> B[API Gateway]
    B --> C{Auth Module}
    C -->|valid| D[Transaction Service]
    C -->|invalid| E[Reject]
    D --> F[Database]
    F --> G[History Service]
    G --> H[UI Response]
```

#### Tech Stack Distribution

```mermaid
pie title Tech stack focus
    "Frontend (React)" : 30
    "Backend (Node.js/Express)" : 35
    "Database (PostgreSQL/MongoDB)" : 20
    "Security (JWT/bcrypt)" : 10
    "Testing/Docs" : 5
```

---

### 10) Project Outcome / Deliverables 🧾

- Working SecurePay prototype
- User auth system
- Money transfer feature
- Transaction history view
- Documentation and final report
- Final presentation

---

### 11) Assumptions 📝

- Academic demo only.
- Transactions are simulated in database.
- No real banking integration.
- Basic security offers scope-based protection.

---

### 12) References 📚

- Backend framework docs
- Database docs
- Web development tutorials
- Digital payment design guides

---

### 13) Installation & Setup 🛠️

```bash
git clone https://github.com/yourusername/SecurePay.git
cd SecurePay

# Backend setup
cd backend
npm install
cp .env.example .env
# set DB_URL, JWT_SECRET, etc.
node server.js

# Frontend setup
cd ../frontend
npm install
npm start
```

---

### 14) License 📄

MIT License.

---

### Maintainers 👥

- Mahi Kesiyal
- Rohan Pharswan
- Rishabh Nauni
- Devansh Verma

---

### Contact 📧

- mahikesiyal15@gmail.com
- rohanpharswan11@gmail.com
- rishabhnauni970@gmail.com
- dv.devansh0123@gmail.com

---
