<div align="center">

<img src="assets/banner.svg" alt="SecurePass Pro password-vault zero-knowledge blueprint banner" width="100%">

<br><br>

[![React 18 + TS](https://img.shields.io/badge/Frontend-React_18_%2B_TypeScript-0D1117?style=for-the-badge&logo=react&logoColor=38BDF8)](frontend/package.json)
[![FastAPI 0.115](https://img.shields.io/badge/Backend-FastAPI_0.115-0D1117?style=for-the-badge&logo=fastapi&logoColor=F59E0B)](backend/requirements.txt)
[![WebCrypto](https://img.shields.io/badge/Client-AES--256--GCM_%2B_PBKDF2_100K-0D1117?style=for-the-badge&logoColor=38BDF8)](frontend/src/utils/crypto.ts)
[![Server Auth](https://img.shields.io/badge/Server-PBKDF2_260K_%2B_HS256_JWT-0D1117?style=for-the-badge&logoColor=F59E0B)](backend/app/core/security.py)

</div>

---

## Zero-Knowledge Authentication & Vault Flow

Every secret is derived and encrypted inside the browser via [`frontend/src/utils/crypto.ts`](frontend/src/utils/crypto.ts) before any network request leaves the tab. [`AuthContext.tsx`](frontend/src/context/AuthContext.tsx) holds the 256-bit `AES-GCM` key strictly in React state memory and falls back seamlessly to local browser simulation if the API is unreachable.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Browser as "Browser (crypto.ts + AuthContext)"
    participant API as "FastAPI + SQLite (security.py)"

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

## Client vs. Server Cryptography Specification

| Layer | Browser Client (`frontend/src/utils/crypto.ts`) | FastAPI Backend (`backend/app/core/security.py`) |
| :--- | :--- | :--- |
| **Key Derivation / Hashing** | `PBKDF2-HMAC-SHA256`, **`100,000` iterations**, 512-bit split (`deriveMasterKeys`) | `PBKDF2-HMAC-SHA256`, **`260,000` iterations**, constant-time `hmac.compare_digest` (`hash_password` / `verify_password`) |
| **Salt Generation** | 16 random bytes (`window.crypto.getRandomValues` via `generateSalt`) | 32 random bytes per verifier (`os.urandom(32)` stored as `<hex_salt>:<hex_hash>`) |
| **Vault Cipher / Session** | `AES-256-GCM` with fresh 12-byte IV per secret (`ivBase64.ciphertextBase64`) | `HS256` JWT via `python-jose` (`24h` TTL) guarding `/vault/*`, `/history/*`, `/auth/me`, `/auth/verify-verifier` |
| **Key Custody Boundary** | `encryptionKeyHex` resides only in memory; never sent over HTTP | Receives only `authVerifierHex` & ciphertext (`securepass.db`); zero access to plaintext secrets |
| **Offline Continuity** | `AuthContext.tsx` probes `GET /` (`1500ms` timeout) -> `localStorage` sandbox (`sim_*`) | Stateless when offline; Swagger `/docs` & ReDoc `/redoc` available when running |

---

## Vault Modules & Security Tooling

- **Encrypted Credential Vault ([`Vault.tsx`](frontend/src/pages/Vault.tsx)):** Full CRUD with search, favorites, tags, **14 categories** (`Google`, `Microsoft`, `GitHub`, `Banking`, `Development`, etc.), inline `getRandomValues` password generator, and client-side **JSON / CSV / TXT** decrypted vault export (`handleExport`).
- **Local Breach Checker ([`BreachChecker.tsx`](frontend/src/pages/BreachChecker.tsx)):** Checks candidate passwords against an embedded local `BREACHED_DB` dictionary with zero external API transmission.
- **Entropy & Brute-Force Analyzer ([`PasswordAnalyzer.tsx`](frontend/src/pages/PasswordAnalyzer.tsx)):** Calculates character-class bit entropy, estimates GPU cluster crack time at $10^{12}$ guesses/sec, and flags alphabetic-only, numeric-only, triple-repeat (`(.)\1\1`), and common sequence patterns.
- **Generators, History & Policy:** Dedicated routes in [`App.tsx`](frontend/src/App.tsx) for `PasswordGenerator`, `PassphraseGenerator`, `PolicyBuilder` (persisted in `localStorage` / policy configuration), `Templates`, `History` (`/history/` encrypted generation log), `Favorites`, `Settings`, and `SecurityTips`.

---

## Quick Launch

### Windows One-Click Scripts

```bat
:: 1. Validate Python 3.10+ & Node.js (auto-detects bundled node-portable\node-v20.11.1-win-x64 if present)
setup.bat

:: 2. Start FastAPI (:8000) & Vite (:5173), poll readiness, and open browser
start_project.bat
```

### Manual Setup (Cross-Platform)

```bash
# Terminal 1 — FastAPI Backend (http://localhost:8000/docs)
cd backend
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

# Terminal 2 — React + Vite Frontend (http://localhost:5173)
cd frontend
npm install
npm run dev
```

<details>
<summary><b>Repository Blueprint Map</b></summary>

```text
password-vault/
├── assets/banner.svg                 # 1200x360 safe-dial blueprint banner
├── backend/
│   ├── app/core/security.py          # PBKDF2-SHA256 (260k) + HS256 JWT auth
│   ├── app/database/                 # SQLAlchemy models (User, VaultItem, PasswordHistory) + SQLite
│   ├── app/routers/                  # auth.py, vault.py, history.py
│   ├── app/schemas/schemas.py        # Pydantic v2 schemas
│   └── requirements.txt              # FastAPI 0.115.0, Uvicorn 0.30.6, SQLAlchemy 2.0.35, python-jose
├── frontend/
│   ├── src/context/AuthContext.tsx   # API auth + 1500ms timeout localStorage simulation fallback
│   ├── src/utils/crypto.ts           # WebCrypto PBKDF2 (100k) + AES-256-GCM encryptDataLocal / decryptDataLocal
│   └── src/pages/                    # Vault, BreachChecker, PasswordAnalyzer, Generators, PolicyBuilder
├── setup.bat / start_project.bat     # Windows dependency installer & dual-server launcher
└── README.md
```

</details>
