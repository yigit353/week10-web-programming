# v1 — ByteBooks with JWT Authentication (Backend)

This version adds **session 1** of Week 10 to the original ByteBooks app:
a real authentication system on the backend. Users can register, log in,
receive a signed token, and use that token to call endpoints that now
require proof of identity.

The frontend in this folder is an **unmodified copy** of the pre-auth
frontend — it's here so you can see first-hand what happens when a UI
that doesn't know about auth tries to hit a protected endpoint. (Spoiler:
every "Add Book" / "Delete" / "Edit" click will fail with 401.) Session 2
fixes that; for now the focus is the backend.

---

## What's new

| File | Purpose |
|---|---|
| `bytebooks-api/config.py` | `SECRET_KEY`, `ALGORITHM`, `ACCESS_TOKEN_EXPIRE_MINUTES` |
| `bytebooks-api/auth_utils.py` | `hash_password`, `verify_password`, `create_access_token`, `decode_access_token` |
| `bytebooks-api/dependencies.py` | `get_current_user` (FastAPI dependency) |
| `bytebooks-api/models.py` | + `User` SQLModel table |
| `bytebooks-api/schemas.py` | + `UserCreate`, `UserLogin`, `Token`, `UserResponse` |
| `bytebooks-api/services.py` | + `UserService` (register + authenticate) |
| `bytebooks-api/main.py` | + `POST /auth/register`, `POST /auth/login`, `GET /auth/me`; mutation endpoints now require auth |

New dependencies: `passlib[bcrypt]`, `bcrypt<4.0`,
`python-jose[cryptography]`, `pydantic[email]`.

---

## Run it

Start the backend (port 8000):

```bash
cd v1/bytebooks-api
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Open http://localhost:8000/docs — Swagger UI.

(If you want to *see* the unmodified frontend while you poke the backend,
in another terminal:

```bash
cd v1/bytebooks-frontend
npm install
npm run dev
```

Visit http://localhost:5173. `GET /books` works, but anything mutation
(Add / Edit / Delete) will fail: that's the teaching point.)

---

## The 5-minute Swagger walkthrough

1. **Register**
   `POST /auth/register`
   ```json
   {"username": "alice", "email": "alice@example.com", "password": "password123"}
   ```
   → `201 Created`. Password is hashed with bcrypt before being stored —
   check `bytebooks.db` if you're curious, you'll see `hashed_password`
   starting with `$2b$12$...` (`$2b$` = bcrypt version, `12` = cost
   factor, the rest = salt + hash).

2. **Login**
   `POST /auth/login`
   ```json
   {"email": "alice@example.com", "password": "password123"}
   ```
   → `200 OK` with `{"access_token": "eyJ...", "token_type": "bearer"}`.
   Copy the token string.

3. **Authorize in Swagger**
   Click the 🔒 **Authorize** button in the top-right of `/docs`. Paste
   your token in the *Value* field (no "Bearer " prefix — Swagger adds
   it). Click **Authorize**, then **Close**.

4. **Hit a protected endpoint**
   Try `GET /auth/me` — returns your user record.
   Try `POST /books` with a valid payload — returns 201 and your new book.

5. **Verify protection works**
   Click 🔒 **Authorize** → **Logout** in the dialog, then `POST /books`
   again. Now it's `401 Not authenticated`. Public `GET /books` still
   works without auth.

---

## Concepts, in plain words

### bcrypt

Storing passwords as plaintext is obviously bad. Storing them as
MD5/SHA256 is still bad because modern GPUs can try billions of guesses
per second. **bcrypt** is slow *on purpose* (tens of milliseconds per
hash), and every hash includes its own random salt so two users with the
same password still get different hashes. If `bytebooks.db` leaks, the
attacker gains nothing useful unless they're willing to spend a lot of
compute per guessed password.

### JWT (JSON Web Token)

A string with three dot-separated parts: `header.payload.signature`.

- **Header**: base64url-encoded JSON, e.g. `{"alg": "HS256", "typ": "JWT"}`.
- **Payload**: base64url-encoded JSON, our claims — e.g. `{"sub": "1", "exp": 1776642647}`.
- **Signature**: HMAC-SHA256 over `header.payload` using `SECRET_KEY`.

Anyone can **read** a JWT (base64 is encoding, not encryption) —
paste yours into https://jwt.io. What makes it tamper-proof is that
changing the payload invalidates the signature, and without the secret
you can't forge a new signature.

### Bearer token auth

The `HTTPBearer` dependency in FastAPI sets up the standard "Authorize
with Bearer token" scheme: it reads `Authorization: Bearer <token>` off
each request and gives us the raw token string. Swagger UI renders it
as a single-field Authorize dialog where you paste your JWT.

FastAPI also ships `OAuth2PasswordBearer`, which looks tempting because
it wires `/auth/login` into Swagger's Authorize flow for you. We don't
use it here because OAuth2's password flow expects a form-encoded body
with a `username` field, while our `/auth/login` takes JSON with
`email`. Mixing the two would mean either a confusing double login form
or rewriting our endpoint to speak OAuth2 form-encoding. `HTTPBearer`
sidesteps all of that: the login endpoint stays clean JSON, and you
copy the token manually — which is, by a wide margin, the more honest
depiction of what "log in, then send the token back" actually means.

The `WWW-Authenticate: Bearer` header on our 401 responses tells
well-behaved clients (including Swagger UI) to prompt for credentials.

### Why is `GET /books` still public?

Reading the book catalog has no consequences. Exposing it lets anonymous
visitors browse without signing up — the same trade-off every bookstore
and most SaaS apps make. Mutations are what need auth because they
change shared state.

---

## Where to look in the code

- `auth_utils.py:61` — bcrypt context setup (`pwd_context`)
- `auth_utils.py:77` — `create_access_token` (notice the `exp` claim)
- `dependencies.py:55` — `get_current_user` — the single gatekeeper
- `services.py:305` — `UserService.authenticate` — returns the **same**
  error for unknown email and wrong password (prevents enumeration)
- `main.py:398` — `POST /books` with `Depends(get_current_user)` added
- `main.py:500` onwards — the three `/auth/*` endpoints

---

## Try to break it

- Paste a valid token, then flip a single character in the middle —
  401. The signature no longer matches.
- Wait 60+ minutes and retry an authed endpoint — 401. The `exp` claim
  is in the past.
- Register with `"password": "1234"` — 422 validation error
  (`min_length=8`).
- Try to register two users with the same email — 400 "Email already
  registered".
- Log in with a nonexistent email — 401 **"Invalid credentials"**
  (same message as wrong password, by design).

Once you've seen all that, move on to `v2/` where the frontend learns
about this auth system and the user experience gets civilised.
