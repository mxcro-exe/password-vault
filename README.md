<div align="center">

<img src="assets/banner.svg" alt="SecurePass Pro password-vault zero-knowledge blueprint banner" width="100%">

<br><br>

**Zero-Knowledge Password Manager & Security Toolkit** — Browser-Side **`AES-256-GCM` + `PBKDF2-100K`**, Server **`PBKDF2-260K` + `HS256 JWT`**, Local **Breach Dictionary**, **Entropy Analyzer**, and **Offline Sandbox Fallback**

[![React 18 + TS](https://img.shields.io/badge/Frontend-React_18_%2B_TypeScript-0D1117?style=for-the-badge&logo=react&logoColor=38BDF8)](frontend/package.json)
[![FastAPI 0.115](https://img.shields.io/badge/Backend-FastAPI_0.115-0D1117?style=for-the-badge&logo=fastapi&logoColor=F59E0B)](backend/requirements.txt)
[![WebCrypto](https://img.shields.io/badge/Client-AES--256--GCM_%2B_PBKDF2_100K-0D1117?style=for-the-badge&logoColor=38BDF8)](frontend/src/utils/crypto.ts)
[![Server Auth](https://img.shields.io/badge/Server-PBKDF2_260K_%2B_HS256_JWT-0D1117?style=for-the-badge&logoColor=F59E0B)](backend/app/core/security.py)
[![SQLAlchemy](https://img.shields.io/badge/Database-SQLAlchemy_%2B_SQLite-0D1117?style=for-the-badge&logo=sqlite&logoColor=60A5FA)](backend/app/database/models.py)

[**🔐 Zero-Knowledge Flow**](#-zero-knowledge-authentication--vault-flow) &nbsp;•&nbsp; [**⚖️ Crypto Spec**](#️-client-vs-server-cryptography-specification) &nbsp;•&nbsp; [**🧰 Vault Tools**](#-vault-tools--api-surface) &nbsp;•&nbsp; [**🚀 Quick Launch**](#-quick-launch)

</div>

---

## 🔐 Zero-Knowledge Authentication & Vault Flow

Every secret is derived and encrypted inside the browser via [`frontend/src/utils/crypto.ts`](frontend/src/utils/crypto.ts) before any HTTP request leaves the tab. [`AuthContext.tsx`](frontend/src/context/AuthContext.tsx) holds the 256-bit `AES-GCM` key strictly in React RAM and seamlessly switches to local browser simulation if the FastAPI server is offline.

```mermaid
sequenceDiagram
    autonumber
    actor User as 👤 User
    participant Browser as 🌐 Browser (crypto.ts + AuthContext)
    participant API as ⚡ FastAPI + SQLite (security.py)

    User->>Browser: Enter email & master password
    Browser->>API: GET /auth/salt?email=... (or generateSalt() 16B on signup)
    API-->>Browser: 16-byte hex salt

    Note over Browser: WebCrypto PBKDF2-HMAC-SHA256 (100,000 iter, 512 bits)<br/>Bytes 0..31 -> encryptionKeyHex (RAM only)<br/>Bytes 32..63 -> SHA-256 -> authVerifierHex

    alt FastAPI Backend Online (http://localhost:8000)
        Browser->>API: POST /auth/login (email + authVerifierHex)
        API->>API: verify_password(): PBKDF2-SHA256 (260,000 iter, 32B salt, hmac.compare_digest)
        API-->>Browser: 24h HS256 Bearer JWT
        Browser->>Browser: encryptDataLocal() -> AES-256-GCM + 12B random IV -> iv.ciphertext
        Browser->>API: POST /vault/ (encrypted_password blob + Bearer JWT)
        API-->>Browser: Persist ciphertext row in SQLite (securepass.db)
    else Backend Offline (1500ms timeout in AuthContext)
        Browser->>Browser: Switch isSimulated = true -> localStorage (sim_users, sim_vault_items)
    end
```

---

## ⚖️ Client vs. Server Cryptography Specification

| Layer | 🌐 Browser Client (`frontend/src/utils/crypto.ts`) | ⚡ FastAPI Backend (`backend/app/core/security.py`) |
| :--- | :--- | :--- |
| **🔑 Key Derivation / Hashing** | `PBKDF2-HMAC-SHA256`, **`100,000` iterations**, 512-bit split (`deriveMasterKeys`) | `PBKDF2-HMAC-SHA256`, **`260,000` iterations**, constant-time `hmac.compare_digest` |
| **🎲 Salt Entropy** | 16 random bytes (`window.crypto.getRandomValues` via `generateSalt`) | 32 random bytes per verifier (`os.urandom(32)` stored as `<hex_salt>:<hex_hash>`) |
| **🔒 Cipher / Auth Token** | `AES-256-GCM` with fresh 12-byte IV per entry (`ivBase64.ciphertextBase64`) | `HS256` JWT via `python-jose` (`24h` TTL) guarding `/vault/*`, `/history/*`, `/auth/me` |
| **🚧 Zero-Knowledge Boundary** | `encryptionKeyHex` stays strictly in React state memory; never transmitted | Stores only `authVerifierHex` + ciphertext (`securepass.db`); zero plaintext visibility |
| **🔄 Offline Continuity** | `AuthContext.tsx` probes `GET /` (`1500ms` timeout) → `localStorage` sandbox (`sim_*`) | OpenAPI Swagger (`/docs`) & ReDoc (`/redoc`) active whenever backend runs |

---

## 🧰 Vault Tools & API Surface

<table>
<tr>
<th width="52%" align="left">🖥️ Security Tools & Pages (`frontend/src/pages/`)</th>
<th width="48%" align="left">🔌 Backend Routers (`backend/app/routers/`)</th>
</tr>
<tr>
<td valign="top">

- 🔐 **Encrypted Vault (`Vault.tsx`):** Search, favorites, **14 categories** (`Google`, `Microsoft`, `GitHub`, `Banking`, `Development`, etc.), inline `getRandomValues` generator & **JSON / CSV / TXT** decrypted export
- 🕵️ **Local Breach Checker (`BreachChecker.tsx`):** Checks passwords against an embedded local `BREACHED_DB` dictionary with zero external lookups
- 📊 **Entropy Analyzer (`PasswordAnalyzer.tsx`):** Computes bit entropy, estimates GPU crack time at $10^{12}$ guesses/sec, and detects triple repeats `(.)\1\1` & sequences
- 🎲 **Generators & Policy:** `PasswordGenerator`, `PassphraseGenerator`, `PolicyBuilder`, `Templates`, `History`, `Favorites`, `Settings`, & `SecurityTips`

</td>
<td valign="top">

- **`auth.py`:** `GET /auth/salt`, `POST /auth/register`, `POST /auth/login`, `POST /auth/verify-verifier`, `GET /auth/me`
- **`vault.py`:** `GET/POST /vault/`, `PUT/DELETE /vault/{item_id}`, `GET /vault/favorites`, `GET /vault/stats`
- **`history.py`:** `GET/POST /history/`, `DELETE /history/{item_id}`, `DELETE /history/`
- **Stack:** `FastAPI 0.115`, `Uvicorn 0.30`, `SQLAlchemy 2.0`, `python-jose`, `React 18`, `Framer Motion 11`, `Tailwind CSS`, `Lucide`

</td>
</tr>
</table>

---

## 🚀 Quick Launch

<details open>
<summary><b>🪟 Windows One-Click Launchers (`setup.bat` & `start_project.bat`)</b></summary>

```bat
:: 1️⃣ Validate Python 3.10+ & Node.js (auto-uses bundled node-portable if present)
setup.bat

:: 2️⃣ Start FastAPI (:8000) & Vite (:5173), poll readiness, and open browser
start_project.bat
```

</details>

<details>
<summary><b>💻 Manual Cross-Platform Setup & Repo Layout</b></summary>

```bash
# Terminal 1 — FastAPI Backend (http://localhost:8000/docs)
cd backend
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

# Terminal 2 — React + Vite Frontend (http://localhost:5173)
cd frontend
npm install && npm run dev
```

```text
password-vault/
├── assets/banner.svg                 # 🔐 Concentric combination safe-dial banner
├── backend/                          # ⚡ FastAPI, SQLAlchemy ORM, PBKDF2-260K + JWT
├── frontend/                         # 🌐 React 18 SPA, WebCrypto AES-GCM, 15 security views
└── setup.bat & start_project.bat     # 🪟 Automated Windows bootstrap & launcher
```

</details>
