<div align="center">

<img src="assets/banner.svg" alt="SecurePass Pro: zero-knowledge encrypted password vault" width="100%">

<br>

**A zero-knowledge, client-side `AES-256-GCM` password manager and security audit suite powered by React, TypeScript & FastAPI.**

![React](https://img.shields.io/badge/React-18_%2B_TypeScript-2563EB?style=for-the-badge&logo=react&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-0F766E?style=for-the-badge&logo=fastapi&logoColor=white)
![Encryption](https://img.shields.io/badge/Encryption-AES--256--GCM-7C3AED?style=for-the-badge)
![KDF](https://img.shields.io/badge/KDF-PBKDF2--SHA256-D97706?style=for-the-badge)
![Auth](https://img.shields.io/badge/Auth-JWT_(python--jose)-0284C7?style=for-the-badge)

[**🚀 Quick Start**](#-quick-start) &nbsp;•&nbsp; [**✨ Features**](#-features) &nbsp;•&nbsp; [**🔐 Security**](#-security-model) &nbsp;•&nbsp; [**🧩 Architecture**](#-architecture)

</div>

---

## 💡 Overview

**SecurePass Pro** (`password-vault`) is a full-stack password manager built around **client-side Web Crypto encryption**. Your master password never leaves the browser: key derivation, AES-GCM vault encryption, password generation, and decryption all happen locally on your device, while the FastAPI + SQLite backend only stores ciphertext and verification hashes.

> [!TIP]
> **Built-In Offline Sandbox:** If the FastAPI backend on `http://localhost:8000` is unavailable, `AuthContext` automatically switches to local browser simulation mode (`localStorage`) so you can explore the full UI immediately.

---

## 🧭 Zero-Knowledge Auth & Encryption Flow

```mermaid
flowchart LR
    A(["🔑 Master Password<br/>Browser Input"]) --> B(["🧬 WebCrypto PBKDF2<br/>100,000 iter SHA-256"])
    B --> C(["🗝️ 256-bit AES Key<br/>Kept Only in Memory"])
    B --> D(["🛡️ Auth Verifier<br/>SHA-256 Digest"])
    C --> E(["🔒 AES-256-GCM<br/>Random 12B IV Encrypt"])
    D -->|"POST /auth/login"| F(["⚡ FastAPI Auth<br/>PBKDF2-260k + HS256 JWT"])
    E -->|"Ciphertext Only"| G(["🗄️ SQLite Vault<br/>securepass.db"])
    F -->|"Bearer Token"| G
    classDef blue fill:#2563eb,stroke:#93c5fd,color:#fff
    classDef violet fill:#7c3aed,stroke:#c4b5fd,color:#fff
    classDef amber fill:#d97706,stroke:#fcd34d,color:#fff
    classDef teal fill:#0f766e,stroke:#5eead4,color:#fff
    class A,B blue
    class C,E violet
    class D,F amber
    class G teal
```

---

## ✨ Features

### 🔒 Vault & Credential Management

<table>
<tr>
<td width="50%" valign="top">

#### 🔐 Client-Side AES-GCM Vault
Create, search, edit, categorize (`14` built-in categories), tag, and favorite credentials. Secrets are encrypted locally as `ivBase64.ciphertextBase64` before leaving the browser (`frontend/src/utils/crypto.ts`).

</td>
<td width="50%" valign="top">

#### 📤 Multi-Format Vault Export
Decrypt and export saved credentials locally into **JSON**, **CSV**, or **TXT** directly from `Vault.tsx` without server-side plaintext exposure.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🎲 Password & Passphrase Generators
CSPRNG-backed (`window.crypto.getRandomValues`) password generator (custom length, character sets, exclude similar characters) and diceware-style mnemonic passphrase generator with bit-entropy telemetry.

</td>
<td width="50%" valign="top">

#### 📊 Security Command Center
Interactive dashboard with circular security score gauge, vault item statistics, favorites summary, and encrypted password generation history (`PasswordHistoryPage`).

</td>
</tr>
</table>

### 🛡️ Auditing, Policy & UI

| Module | Source File | What It Does |
| :--- | :--- | :--- |
| **Password Analyzer** | `frontend/src/pages/PasswordAnalyzer.tsx` | Computes character-class entropy, estimates GPU brute-force crack times (`10^12` guesses/sec), and flags triple repeats or common sequences |
| **Breach Checker** | `frontend/src/pages/BreachChecker.tsx` | Queries an embedded local compromised-password dictionary (`BREACHED_DB`) without transmitting secrets externally |
| **Policy Builder** | `frontend/src/pages/PolicyBuilder.tsx` | Configures compliance rules (`min_length`, uppercase/lowercase/digit/symbol rules, exclude-similar) |
| **Templates & Tips** | `Templates.tsx`, `SecurityTips.tsx` | Quick-reference credential templates and security hygiene guidance |
| **Cyberpunk UI** | `MatrixRain.tsx`, `ThemeContext.tsx` | Glassmorphic Tailwind CSS interface, Framer Motion animations, Lucide icons, and Matrix digital rain canvas |

---

## 🔐 Security Model

- **Split Master Key Derivation (`frontend/src/utils/crypto.ts`):** `deriveMasterKeys()` runs `PBKDF2-HMAC-SHA256` (`100,000` iterations, 16-byte random salt) to derive `512` bits: the first `256` bits become the in-memory `AES-GCM` encryption key, and the remaining `256` bits are hashed with `SHA-256` into `authVerifierHex`.
- **Server-Side Verifier Hardening (`backend/app/core/security.py`):** The backend re-hashes the incoming verifier using `PBKDF2-HMAC-SHA256` (`260,000` iterations, 32-byte `os.urandom` salt) and compares digests in constant time with `hmac.compare_digest` (avoiding `bcrypt`'s 72-byte truncation limit).
- **Bearer JWT Sessions:** Authenticated endpoints (`/vault/*`, `/history/*`, `/auth/me`, `/auth/verify-verifier`) validate `HS256` JWTs via `python-jose` with 24-hour expiration.

---

## 🚀 Quick Start

### Prerequisites
- **Python 3.10+** (backend dependencies in `backend/requirements.txt`)
- **Node.js 18+** and **npm** (or a local `node-portable/node-v20.11.1-win-x64` directory, which `setup.bat` checks automatically)

### 🪟 Windows One-Click Setup & Launch

1. Double-click **`setup.bat`** to install Python (`fastapi`, `uvicorn`, `sqlalchemy`, `python-jose`, etc.) and frontend `npm` packages.
2. Double-click **`start_project.bat`** to start both servers and open `http://localhost:5173`.

<details>
<summary><b>🐧 🍎 Manual Cross-Platform Setup</b></summary>

<br>

**1. Start FastAPI Backend (`http://localhost:8000`)**

```bash
cd backend
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

**2. Start React + Vite Frontend (`http://localhost:5173`)**

```bash
cd frontend
npm install
npm run dev
```

API docs are served automatically at `http://localhost:8000/docs` (Swagger UI) and `http://localhost:8000/redoc`.

</details>

---

## 🧩 Architecture

```mermaid
flowchart LR
    UI["⚛️ React 18 + Vite SPA<br/>localhost:5173"] <-->|"Bearer JWT + JSON<br/>/auth, /vault, /history"| API["⚡ FastAPI Backend<br/>localhost:8000"]
    UI <--> CRYPTO["🔐 WebCrypto Module<br/>crypto.ts: PBKDF2 + AES-GCM"]
    UI -.->|"Fallback if API Offline"| SIM["🧪 Local Sandbox<br/>browser localStorage"]
    API <--> ORM["🧱 SQLAlchemy ORM<br/>User, VaultItem, PasswordHistory"]
    ORM <--> DB["🗄️ SQLite Database<br/>backend/securepass.db"]
    classDef blue fill:#2563eb,stroke:#93c5fd,color:#fff
    classDef violet fill:#7c3aed,stroke:#c4b5fd,color:#fff
    classDef amber fill:#d97706,stroke:#fcd34d,color:#fff
    classDef teal fill:#0f766e,stroke:#5eead4,color:#fff
    class UI blue
    class CRYPTO,SIM violet
    class API,ORM amber
    class DB teal
```

<details>
<summary><b>📁 Project Structure</b></summary>

<br>

```text
password-vault/
├── assets/
│   └── banner.svg                 # Custom 1200x360 SecurePass Pro SVG banner
├── backend/
│   ├── app/
│   │   ├── core/security.py       # PBKDF2-SHA256 (260k) + python-jose HS256 JWT auth
│   │   ├── database/
│   │   │   ├── database.py        # SQLite SQLAlchemy engine (securepass.db)
│   │   │   └── models.py          # User, VaultItem, PasswordHistory tables
│   │   ├── routers/
│   │   │   ├── auth.py            # /auth/salt, /register, /login, /verify-verifier, /me
│   │   │   ├── vault.py           # /vault/ CRUD, /favorites, /stats
│   │   │   └── history.py         # /history/ generation log endpoints
│   │   ├── schemas/schemas.py     # Pydantic v2 request/response models
│   │   └── main.py                # FastAPI app, CORS, router registration, /health
│   ├── requirements.txt           # Pinned Python packages
│   └── start_backend.bat          # Uvicorn launcher script
├── frontend/
│   ├── public/                    # Favicon and SVG icon sprites
│   ├── src/
│   │   ├── components/            # Header, Sidebar, LayoutWrapper, MatrixRain, PassStrengthMeter
│   │   ├── context/               # AuthContext (API + offline simulation), ThemeContext
│   │   ├── pages/                 # Landing, Login, Signup, Dashboard, Vault, Generators, Analyzer, etc.
│   │   ├── utils/crypto.ts        # WebCrypto PBKDF2 (100k) + AES-256-GCM encrypt/decrypt
│   │   └── App.tsx                # React Router routes & ProtectedRoute guard
│   ├── package.json               # React 18, Vite 5, Tailwind 3, Framer Motion 11
│   ├── start_frontend.bat         # Vite dev server launcher
│   └── vite.config.ts / tailwind.config.js / tsconfig.json
├── .gitignore                     # Excludes node_modules/, node-portable/, dist/, *.db, .env
├── Recording 2026-08-12 010459.zip
├── setup.bat                      # One-click backend + frontend dependency installer
├── start_project.bat              # Unified Windows launcher for API + UI
└── README.md
```

</details>

---

<div align="center">

**SecurePass Pro — Zero-Knowledge Client-Side Password Security** 🔐

</div>
