<div align="center">

<img src="client/public/logo.png" alt="Aura Health Logo" width="120" />

# Aura Health

**A privacy-first, AI-powered women's health platform combining cycle & symptom tracking, personalized daily routines, and consent-gated sharing for patients, partners, guardians, and clinicians.**

[![Repo](https://img.shields.io/badge/GitHub-Bilalyzr%2FAura--Health-181717?logo=github)](https://github.com/Bilalyzr/Aura-Health)
[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18.x-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-8.x-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#-contributing)

[**Report Bug**](https://github.com/Bilalyzr/Aura-Health/issues/new?labels=bug) · [**Request Feature**](https://github.com/Bilalyzr/Aura-Health/issues/new?labels=enhancement) · [**Architecture**](#-architecture) · [**Getting Started**](#-getting-started)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Testing & Verification](#-testing--verification)
- [Deployment](#-deployment)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)
- [Acknowledgments](#-acknowledgments)

---

## 🔍 Overview

### The Problem
Women managing chronic reproductive conditions such as PCOS, Endometriosis, and PMDD often rely on fragmented period trackers that lack clinical context, AI-guided daily routines, and safe ways to share selective health updates with partners, guardians, or gynecologists without compromising privacy.

### The Solution
**Aura Health** unifies cycle prediction, multi-symptom logging, an AI health companion (**Luna**), community support forums, menstrual leave workflows, and analytics reports into a single full-stack platform—backed by granular, revocable consent controls aligned with India's Digital Personal Data Protection (DPDP) Act.

### Key Capabilities at a Glance
- 👥 **5 distinct role views** (Patient, Partner, Guardian, Doctor, Admin) seeded across **13 PRD personas**
- 🔐 **Field-level consent & OTP verification** with instant revocation and append-only `AuditLog` trails
- 🤖 **Hybrid AI engine** combining multi-provider LLM support (Gemini, OpenAI, Anthropic) with a deterministic rule engine fallback

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔐 **Role-Based Auth & OTP** | JWT authentication with bcryptjs password hashing, trusted login, and OTP-verified consent flows |
| 📅 **Cycle & Symptom Tracking** | Cycle logging, flow updates, phase predictions, and interactive timeline visualization |
| 🤖 **Luna AI Companion & Routines** | Personalized daily routines via `ruleEngine.js` and conversational AI via `llmClient.js` |
| 🤝 **Partner & Guardian Views** | Consent-gated dashboards (`PartnerRoom`) with cycle phase summaries, support tips, and minor safety alerts |
| 🩺 **Doctor Analytics & Reports** | Clinical pain charts, symptom trends, and downloadable health analytics (`Reports`) |
| 🏢 **Menstrual Leave Support** | Dedicated workflow (`MenstrualLeave`) for workplace/academic leave tracking |
| 💬 **Moderated Community Forum** | Condition-tagged discussion threads, replies, upvotes, and admin moderation queues |
| 🛡️ **DPDP Act Compliance** | Granular field-level sharing consents, soft deletion (`deletedAt`), and append-only audit logs |

---

## 🛠 Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite 8, Lucide React, CSS Design Tokens |
| **Backend** | Node.js, Express 4, JWT (`jsonwebtoken`), `bcryptjs`, `dotenv`, `cors` |
| **Database** | MongoDB, Mongoose 8 |
| **AI & Rules** | Custom Rule Engine + Multi-Provider LLM Client (Gemini / OpenAI / Anthropic) |
| **Tooling** | `oxlint`, `nodemon`, `concurrently` |

---

## 🏗 Architecture

```mermaid
flowchart LR
    Client["React + Vite Client (:5173)"] -->|REST JSON + JWT| API["Express API Server (:5000)"]
    API --> Auth["Auth & Role Middleware"]
    API --> AI["AI Layer (Luna LLM + Rule Engine)"]
    API --> DB[("MongoDB (Mongoose Models)")]
    API --> Audit[("Append-Only AuditLog")]
```

**Key design decisions:**
- **Why a hybrid AI layer (`llmClient.js` + `ruleEngine.js`)?** External LLM APIs add latency and require API keys; pairing them with a deterministic rule engine guarantees personalized daily routines work offline or without LLM credentials.
- **Why MongoDB with Mongoose?** Health logs, symptom payloads, survey answers, and granular consent scopes evolve rapidly across conditions (PCOS, Endometriosis, PMDD), making schema-flexible documents with strong Mongoose validation ideal.
- **Why an append-only `AuditLog` + `Consent` model?** To enforce India DPDP Act principles—every login, consent grant/revocation, and moderation action is traceable, and data sharing is enforced server-side per field.

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) `>= 18.x`
- [MongoDB](https://www.mongodb.com/) running locally (e.g., `mongodb://127.0.0.1:27017`) or a MongoDB Atlas URI

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Bilalyzr/Aura-Health.git
cd Aura-Health

# 2. Install root, client, and server dependencies
npm install
npm --prefix server install
npm --prefix client install

# 3. Configure environment variables in server/.env
# (see Environment Variables table below)

# 4. Seed the database with preconfigured persona accounts
npm run seed

# 5. Start both the Express server (:5000) and Vite client (:5173)
npm run dev
```

The frontend will be available at `http://localhost:5173` and the API server at `http://localhost:5000`.

You can also run them separately:

```bash
npm run server-dev   # Express backend with nodemon on port 5000
npm run client       # Vite React frontend on port 5173
```

### Environment Variables

Create `server/.env` with the following variables:

| Variable | Description | Required | Default |
|---|---|:---:|---|
| `MONGODB_URI` | MongoDB connection string | ✅ | — |
| `JWT_SECRET` | Secret key for signing JWT tokens | ✅ | — |
| `PORT` | Express server port | ❌ | `5000` |
| `GEMINI_API_KEY` | Google Gemini API key for Luna AI | ❌ | — |
| `OPENAI_API_KEY` | OpenAI API key for Luna AI | ❌ | — |
| `OPENAI_API_BASE` | Custom OpenAI-compatible base URL | ❌ | — |
| `ANTHROPIC_API_KEY` | Anthropic API key for Luna AI | ❌ | — |
| `AI_MODEL` | Override default LLM model identifier | ❌ | — |

> ⚠️ Never commit your `.env` file.

---

## 💻 Usage

### Basic API Example

```bash
# Authenticate with a seeded account
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "pcos@aura.com", "password": "Password123!"}'
```

**Response:**

```json
{
  "token": "<jwt_token>",
  "user": {
    "id": "...",
    "name": "Ananya Sharma",
    "email": "pcos@aura.com",
    "role": "patient"
  }
}
```

<details>
<summary><b>👥 Pre-seeded Test Accounts (Password: <code>Password123!</code>)</b></summary>

| Persona Role | Name | Email | Initial Seeded State / Configured Views |
|---|---|---|---|
| **Patient (PCOS)** | Ananya Sharma | `pcos@aura.com` | Day 10 of current cycle; 1 historic cycle; 7 days of mood, hydration & back pain logs. Shares data with Rohan & Dr. Meera. |
| **Patient (Endometriosis)** | Priya Patel | `endo@aura.com` | Endometriosis profile; posted a forum thread regarding flare-ups. |
| **Patient (PMDD)** | Kriti Sen | `pmdd@aura.com` | PMDD profile with mood fluctuation logs. |
| **Partner** | Rohan Sharma | `partner@aura.com` | Linked to Ananya; displays cycle phase, mood summary, and daily partner support tips. |
| **Guardian** | Sunita Sharma | `guardian@aura.com` | Linked parent profile for minor alerts and safety flags. |
| **Doctor (Gynecologist)** | Dr. Meera Rao | `doctor@aura.com` | Clinical profile; view Ananya's symptom logs and pain charts. |
| **Administrator** | Aura Admin | `admin@aura.com` | User directory (with suspension controls) and moderation flag queues. |

</details>

---

## 📁 Project Structure

```
Aura-Health/
├── client/                     # React Frontend (Vite)
│   ├── public/
│   │   └── logo.png
│   ├── src/
│   │   ├── assets/             # Static visual assets
│   │   ├── components/         # LunaChat, PatientDashboard, PartnerRoom, Timeline, Reports, MenstrualLeave
│   │   ├── App.jsx             # Main application routing & view manager
│   │   ├── App.css             # Layout styles
│   │   ├── index.css           # Theme tokens & global styles
│   │   └── main.jsx            # Vite entrypoint
│   └── package.json
├── server/                     # Express Backend API
│   ├── src/
│   │   ├── ai/                 # llmClient.js & ruleEngine.js
│   │   ├── config/             # db.js (Mongoose connection)
│   │   ├── middleware/         # auth.js (JWT & role-based access)
│   │   ├── models/             # User, Cycle, Log, Routine, Thread, Consent, AuditLog, OtpRequest
│   │   ├── index.js            # Express app & API route definitions
│   │   └── seed.js             # Database seeder for 13 PRD personas
│   └── package.json
├── package.json                # Root orchestration scripts
└── README.md
```

---

## 🧪 Testing & Verification

```bash
npm --prefix client run lint   # Run oxlint on the React client
npm run build                  # Build production frontend bundle
npm run seed                   # Verify database seeding & persona fixtures
```

---

## 📦 Deployment

- **Frontend (`client/`):** Build static assets with `npm run build` (`client/dist/`) and host on Vercel, Netlify, or any static CDN.
- **Backend (`server/`):** Run `npm run server` on Node.js hosting (Render, Railway, AWS ECS, or VM) with `MONGODB_URI` and `JWT_SECRET` configured.

---

## 🗺 Roadmap

- [x] Role-based authentication & OTP-verified consent flows
- [x] Cycle tracking, predictions, and symptom logging
- [x] Luna AI companion & deterministic routine rule engine
- [x] Partner, Guardian, Doctor, and Admin dashboards
- [x] Community forum with moderation queue & audit logging
- [ ] Automated unit & E2E test suite
- [ ] Docker Compose setup for one-command local deployment
- [ ] Multi-language localization support

See [open issues](https://github.com/Bilalyzr/Aura-Health/issues) for the full list.

---

## 🤝 Contributing

Contributions are welcome! Here's how:

1. Fork the project
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "feat: add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 📄 License

This project is open source. Check the repository for license details.

---

## 📬 Contact

Project Link: [https://github.com/Bilalyzr/Aura-Health](https://github.com/Bilalyzr/Aura-Health)

---

## 🙏 Acknowledgments

- [React](https://react.dev/) & [Vite](https://vite.dev/)
- [Express](https://expressjs.com/) & [Mongoose](https://mongoosejs.com/)
- [Lucide Icons](https://lucide.dev/)

<div align="center">

⭐ **If you found this useful, consider giving it a star!** ⭐

</div>
