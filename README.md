# Week 10 — Authentication & Security

This week's topic is **how websites know who you are, and how they keep
that knowledge safe**. By the end you should be able to:

- Explain why storing passwords is harder than it looks.
- Read a JWT and know which parts matter.
- Implement login / register / protected endpoints in FastAPI.
- Implement a `useAuth()` context and protected routes in React.
- Name the three most common attacks on a web app and how our code
  defends against them.

The codebase is laid out in two progressive snapshots so you can see the
app *before* and *after* each session's changes:

```
week10-web-programming/
├── bytebooks-api/          ← original, pre-auth backend (baseline)
├── bytebooks-frontend/     ← original, pre-auth frontend (baseline)
├── v1/                     ← after Session 1 — backend has JWT auth
│   ├── bytebooks-api/
│   ├── bytebooks-frontend/ ← unchanged clone; see what breaks
│   └── HOW_TO_USE.md       ← backend walkthrough
└── v2/                     ← after Session 2 — frontend has auth UI
    ├── bytebooks-api/
    ├── bytebooks-frontend/
    └── HOW_TO_USE.md       ← frontend walkthrough
```

Work through `v1` first, then `v2`. Each folder has a `HOW_TO_USE.md`
with setup instructions and a guided tour.

---

## 1. Why any of this matters

The original `bytebooks-api/` has no authentication. Anyone who can
reach it can:

- List every book (fine — it's a catalog).
- **Create, update, or delete any book**, no questions asked.
- **Delete any author**.

On the open internet that's an instant self-inflicted disaster: a
bored teenager with `curl` empties your database in 30 seconds. Every
non-trivial app needs a way to say "this action requires proof that
you are someone we know."

That proof is what **authentication** provides.

---

## 2. Password storage: the thing everyone gets wrong

You should never store passwords. Ever. Not even in "just this one
table, it's fine, we'll encrypt the disk." Instead, store a
**one-way hash** — a fingerprint of the password that you can verify
against but can't reverse.

A quick timeline of "is this hash good enough?":

| Year | What people used | What's wrong with it |
|---|---|---|
| 1990s | Plaintext | Any DB leak = game over for every user. |
| 2000s | MD5 | Seconds to brute-force 8-char passwords on a GPU. |
| Early 2010s | SHA-256 (unsalted) | Same speed problem. Plus rainbow tables. |
| Now | **bcrypt**, **scrypt**, **Argon2** | Deliberately slow, salted by default. |

### What bcrypt does for us

- **Salt built in.** Every hash embeds a random 16-byte salt, so two
  users with the same password get different hashes. Rainbow tables
  (precomputed `hash → password` lookup tables) stop working.
- **Adaptive cost factor.** The `12` in `$2b$12$...` is the number of
  rounds, expressed as `2^12 = 4096` iterations. As CPUs get faster we
  bump the cost up. Every verification still takes ~tens of milliseconds.
- **Constant-time comparison.** Can't tell "wrong user" apart from
  "right user, wrong password" by measuring how long verification took.

What the code looks like in v1:

```python
from passlib.context import CryptContext
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(p):  return pwd_context.hash(p)
def verify_password(p, h):  return pwd_context.verify(p, h)
```

That's it. The hash string that goes into the `hashed_password` column
looks like:

```
$2b$12$U64DhJVnI9OsUvvlCgliu.4i7vC6/HpHevoYxqX8nCxRhzqxMnK9K
 ^^^^ cost=12 ~~~~~~~~~~~~~~~~~ salt + hash, base64 encoded
  └── algorithm = bcrypt v2b
```

You never need to parse this by hand; passlib does it for you.

---

## 3. Sessions vs tokens (you only need one)

How does the server remember "this request is from a logged-in user"?
Two common patterns:

### Sessions (stateful)

1. User logs in.
2. Server creates a session row in a server-side store: `session_id →
   user_id`.
3. Server sets a cookie `sessionid=<random id>` on the response.
4. Browser sends the cookie on every subsequent request.
5. Server looks up the session row and knows who the user is.

**Pros**: Revocation is trivial — just delete the row.
**Cons**: Every API node needs access to the session store. Scaling out
means running Redis/similar. Cookies = CSRF concerns.

### Tokens (stateless) — what we use

1. User logs in.
2. Server signs a **JWT** containing the user id and an expiration.
3. Server returns the JWT in the response body.
4. Client stores the JWT and sends it in `Authorization: Bearer <jwt>`
   on every subsequent request.
5. Server verifies the signature (and exp) and knows who the user is.

**Pros**: No server-side state. Any node with the `SECRET_KEY` can verify.
**Cons**: Revocation is harder — a token remains valid until it expires.
Production systems pair short-lived access tokens (e.g. 15 min) with a
refresh token flow to mitigate.

For a learning exercise — and for any app where you can live with up to
`ACCESS_TOKEN_EXPIRE_MINUTES` of stale "logged in" state after a logout —
JWT is the right default.

---

## 4. Anatomy of a JWT

A JWT is three base64url-encoded chunks joined with dots:

```
<header>.<payload>.<signature>
```

Paste this one into https://jwt.io:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxIiwiZXhwIjoxNzc2NjQyNjQ3fQ.3X_WjPj9-MrpWlwLTe3VSNHAhDhP33xU1kw_4INfxho
```

### Header

```json
{"alg": "HS256", "typ": "JWT"}
```

"I was signed with HMAC-SHA256; I'm a JWT."

### Payload

```json
{"sub": "1", "exp": 1776642647}
```

- `sub` = subject. Standard JWT claim. We put the user id here.
- `exp` = expiration (Unix timestamp). A decoder that respects the
  spec will refuse to return the payload if `exp` is in the past.

### Signature

```
HMAC-SHA256(
  base64url(header) + "." + base64url(payload),
  SECRET_KEY
)
```

This is the only part that depends on the secret. Without `SECRET_KEY`
you can't produce a matching signature — so a tampered token fails
verification.

**A JWT is NOT encrypted.** Anyone who sees it can decode the header
and payload. Never put secrets in the payload. (If you need encrypted
tokens, that's JWE, not JWT.)

### Why `sub` is a string

The JWT RFC says `sub` SHOULD be a string. In v1 we stringify the
integer user id: `{"sub": str(user.id)}`. At decode time we parse it
back with `int()`. If you skip this you might get random decoder
complaints.

---

## 5. The login dance

```
┌────────┐                               ┌──────────┐
│ Client │                               │  Server  │
└───┬────┘                               └────┬─────┘
    │  POST /auth/login                        │
    │  {"email": "...", "password": "..."}     │
    ├─────────────────────────────────────────►│
    │                                          │  verify_password(…)
    │                                          │  create_access_token({"sub": id})
    │  200 {"access_token": "eyJ…", "token_type":│
    │◄─────────────────────────────────────────┤     "bearer"}
    │                                          │
    │  localStorage.setItem('token', …)        │
    │                                          │
    │  POST /books                             │
    │  Authorization: Bearer eyJ…              │
    ├─────────────────────────────────────────►│
    │                                          │  get_current_user(token)
    │                                          │  → jwt.decode(token, SECRET_KEY)
    │                                          │  → User row
    │  201 {…book…}                            │
    │◄─────────────────────────────────────────┤
```

---

## 6. Protecting endpoints — FastAPI dependency injection

You've seen `Depends(get_session)` in earlier weeks for database access.
Auth uses the same pattern:

```python
@app.post("/books", response_model=BookResponse, status_code=201)
def create_book(
    book_data: BookCreate,
    session: Session = Depends(get_session),
    current_user: User = Depends(get_current_user),  # ← this line
):
    return BookService.create_book(book_data, session)
```

By the time the body of `create_book` runs, either:

- `current_user` is a real `User` row, OR
- the request has already been rejected with 401.

Route logic stays focused on business rules. Auth enforcement lives in
one place, `dependencies.get_current_user`, and every protected route
just declares the dependency.

---

## 7. Frontend auth — React Context pattern

The server now speaks a dialect: "send me `Authorization: Bearer …` or
I'll reject you." The frontend needs to:

1. Know whether the user is logged in (to adjust the UI).
2. Attach the token to every outgoing request.
3. Handle `401` by scrubbing the token and sending the user back to login.

v2 covers all three with three pieces:

- **`AuthContext`** — a React Context that holds `user`, `token`,
  `login()`, `register()`, `logout()`. Any component can read it via
  `useAuth()`.
- **`authFetch`** — a `fetch` wrapper that attaches the token and
  centralises 401 handling.
- **`ProtectedRoute`** — wraps a route element and redirects to
  `/login` when the user isn't signed in.

### Token storage: `localStorage` vs httpOnly cookie

| | `localStorage` | `httpOnly` cookie |
|---|---|---|
| Read from JavaScript? | ✅ Yes (that's the point) | ❌ No |
| Sent automatically by browser? | ❌ No — you attach it manually | ✅ Yes, on every request |
| Vulnerable to XSS (stolen via injected JS)? | ❌ Yes | ✅ No |
| Vulnerable to CSRF (forged cross-site request)? | ✅ No — attacker can't read it, browser doesn't auto-send it | ❌ Yes — needs CSRF tokens or `SameSite=strict` |

There is no "best" option — just different attack surfaces. Pick one,
design the rest of the app around its constraints.

We chose `localStorage` for v2 because it's straightforward to teach.
For a production app, httpOnly cookies are the usual default when the
team is comfortable adding CSRF defences.

---

## 8. Common attacks and how our code defends

### SQL injection

> Attacker sends `'; DROP TABLE users; --` as their email.

**Our defence**: SQLModel / SQLAlchemy parameterises every query. We
never build SQL strings from user input. All `select(User).where(...)`
and `db.exec(...)` calls use bound parameters.

### Cross-site scripting (XSS)

> Attacker saves `<script>fetch('/steal?t='+localStorage.token)</script>`
> as a book title. When another user views the book list, the script
> runs and emails their token to the attacker.

**Our defence**: React escapes all interpolated text by default. Writing
`{book.title}` in JSX is safe — the browser sees the literal characters
`<script>`, not a script tag. The only way to defeat this is
`dangerouslySetInnerHTML`, which we never use.

### Cross-site request forgery (CSRF)

> Attacker hosts a malicious site. A logged-in ByteBooks user visits.
> Malicious site does `fetch('https://bytebooks/books/1', {method: 'DELETE'})`.

**Our defence**: We use Bearer tokens in `Authorization` headers, not
cookies. Browsers do not auto-attach `Authorization` headers to
cross-origin requests. So the malicious site's DELETE goes out without
credentials and gets a 401. (If we were using cookies we'd need CSRF
tokens.)

### User enumeration

> Attacker wants a list of valid email addresses (for phishing). They
> submit `POST /auth/login` with different emails and a fake password,
> watching for which ones return "wrong password" vs "unknown user".

**Our defence**: `UserService.authenticate` returns the **same** 401
"Invalid credentials" whether the email is unknown or the password is
wrong. No information leak. (See `services.py:305`.)

### Weak passwords

**Our defence**: Pydantic schema `UserCreate.password` has
`min_length=8`. The frontend also checks, but the server is the real
guard. "Defence in depth" — client validation is a UX nicety, server
validation is the source of truth.

### Timing attacks on password verification

bcrypt verification takes roughly the same time whether the password is
right or wrong, because the expensive step is recomputing the hash. We
get this defence for free by using bcrypt.

---

## 9. HTTPS in production

Bearer tokens over plain HTTP are a disaster: anyone on the same coffee
shop Wi-Fi can read the `Authorization` header and impersonate the user.
**Always serve JWT-based APIs over HTTPS in production.** Locally,
`http://localhost` is fine — traffic never leaves your machine.

---

## 10. Hands-on

### In v1

1. Read `v1/HOW_TO_USE.md`.
2. Run the backend.
3. Do the full Swagger flow: register → login → authorize → protected
   POST.
4. Decode your JWT at https://jwt.io. Note the `sub` and `exp`.
5. Flip one character in the token and retry `GET /auth/me` — 401.
6. Try `POST /books` unauthenticated — 401.

### In v2

1. Read `v2/HOW_TO_USE.md`.
2. Run backend + frontend.
3. Register, log in, add a book, refresh (still logged in), log out.
4. With DevTools → Application → Local Storage, delete the `token` and
   refresh. What changes in the UI?
5. Open the Books list while logged out. Why does "Add New Book" not
   appear? Try navigating manually to `/books/new`. What happens and
   why?

### Stretch

- Change `ACCESS_TOKEN_EXPIRE_MINUTES` to `1`. Log in, wait 90 seconds,
  click Delete on a book. What happens and why?
- Add a new endpoint `GET /auth/token-info` that returns the decoded
  JWT payload. Protect it. What can users learn from calling it?
- Add an `is_admin: bool` column to `User`. Guard `DELETE /books` so
  only admins can delete. Where in the code does that check belong?

---

## Further reading

- **OWASP Top 10** — https://owasp.org/www-project-top-ten/
  The canonical list of what tends to go wrong on the web.
- **JWT.io** — https://jwt.io
  Decode any JWT. Bookmark this.
- **FastAPI Security docs** — https://fastapi.tiangolo.com/tutorial/security/
  Official tutorial, goes beyond what we covered.
- **Troy Hunt's blog** — https://www.troyhunt.com
  Running commentary on real-world breaches. Sobering and educational.

Good luck, have fun, don't roll your own crypto.
