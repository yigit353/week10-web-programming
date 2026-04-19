# v2 — ByteBooks with Full Auth UI (Frontend)

This version adds **session 2** of Week 10 on top of v1's auth-enabled
backend: the React app now knows what a logged-in user is. It has login
and register pages, a global `AuthContext`, a `ProtectedRoute` for gating
private pages, and every fetch that needs authentication automatically
sends the token.

The backend in `v2/bytebooks-api/` is identical to `v1/bytebooks-api/` —
auth was already added there in session 1. What's new in v2 is all in
`v2/bytebooks-frontend/`.

---

## What's new

### New files

| Path | Role |
|---|---|
| `src/contexts/AuthContext.jsx` | Global user/token state + `login`, `register`, `logout` |
| `src/utils/api.js` | `authFetch` — `fetch` wrapper that attaches the JWT and handles 401 |
| `src/components/ProtectedRoute.jsx` | Redirects unauthenticated users to `/login` |
| `src/pages/LoginPage.jsx` | Login form |
| `src/pages/RegisterPage.jsx` | Registration form with client-side password-confirm check |
| `src/pages/AddBookPage.jsx` | Thin wrapper so `/books/new` has its own URL |
| `src/styles/auth.css` | Shared styles for login + register |
| `.env.local` | `VITE_API_URL=http://localhost:8000` |

### Modified files

| Path | Change |
|---|---|
| `package.json` | Added `react-router-dom@^6` |
| `vite.config.js` | Removed API proxy (we use an explicit absolute URL now) |
| `src/main.jsx` | Wraps the app in `<BrowserRouter>` + `<AuthProvider>` |
| `src/App.jsx` | Replaces state-based navigation with `<Routes>` |
| `src/components/DashboardLayout.jsx` | Uses `<Outlet>`, `<NavLink>`, shows Welcome/Logout when authed, Login/Register when not |
| `src/components/BookList.jsx` | "Add New Book" is a Link to `/books/new` (for logged-in users) |
| `src/components/BookCard.jsx` | Edit/Delete buttons only render when handlers are provided |
| `src/components/AddBookForm.jsx` | Uses `authFetch` |
| `src/components/EditBookForm.jsx` | Uses `authFetch` |
| `src/pages/Dashboard.jsx` | Uses `authFetch`; table actions require auth |
| `src/pages/AuthorsPage.jsx` | Uses `authFetch` |

---

## Run it

Two terminals:

```bash
# Terminal 1 — backend
cd v2/bytebooks-api
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

```bash
# Terminal 2 — frontend
cd v2/bytebooks-frontend
npm install
npm run dev
```

Visit http://localhost:5173.

---

## Manual test walkthrough

1. Hit http://localhost:5173 logged out. The sidebar shows Dashboard /
   Books / Authors (no Add Book). The header shows Login + Register.
2. Click **Register**. Type a username (≥3 chars), an email, a password
   (≥8 chars), and confirm.
3. On success you land on `/` with **"Welcome, {username}"** in the
   header and the **Logout** button visible. The sidebar now shows
   **Add Book**.
4. **Refresh the page.** You stay logged in — the token lives in
   `localStorage` and is verified via `GET /auth/me` on every boot.
5. Click **Add Book** (sidebar). You're at `/books/new`. Fill the form,
   submit. You land on `/books` with your new book visible.
6. **Logout.** Header flips back to Login/Register; Add Book disappears.
   Navigating to `/books/new` redirects you to `/login`.

### Break it on purpose

- Open DevTools → Application → Local Storage → delete `token`. Refresh
  → you're logged out.
- Replace the stored token with `garbage`. Refresh → `/auth/me` returns
  401, AuthContext clears the token, you're logged out.
- Open another tab, logout there, then click Delete on a book in the
  first tab. `authFetch` sees the 401 and redirects you to `/login`.

---

## Concepts, in plain words

### React Context for auth

Auth state (are we logged in? who is the user?) is needed by many
components scattered through the tree (nav, dashboard, pages, forms).
Passing `user` and `token` down as props everywhere would be painful.
`<AuthContext.Provider value={...}>` makes the state available to any
descendant via `useAuth()`. For this amount of state (one object that
rarely changes), Context is the right fit — heavier tools like Redux
would be overkill.

### `authFetch` as the single point of contact

Every API call goes through one function. That function:

1. Attaches `Authorization: Bearer <token>` when we have a token.
2. Redirects to `/login` if the server responds 401 and we *did* send a
   token (i.e. our token was expired or revoked). If we didn't send a
   token in the first place, the caller handles it — `ProtectedRoute`
   is the usual path.

Centralising this means every component gets consistent behaviour for
free. Any new endpoint you add tomorrow works without extra wiring.

### Protected routes, declaratively

```jsx
<Route
  path="books/new"
  element={
    <ProtectedRoute>
      <AddBookPage />
    </ProtectedRoute>
  }
/>
```

`ProtectedRoute` looks at `useAuth()`. If `loading` is true (we're
verifying an existing token at app boot), it shows a spinner — avoiding
the flash-of-login-screen for refreshes. Once loading is done, either
the children render (user present) or we `<Navigate to="/login" />`
(not present). You'll see the same pattern in every large React SPA
that does auth.

### Token storage — `localStorage` vs httpOnly cookies

We use `localStorage` for simplicity. It's easy, works across refreshes,
and doesn't fight the browser about CSRF. The cost: any JavaScript on
your page can read it — so an XSS bug ("oops, we rendered user content
without escaping") becomes an instant account takeover.

The production-grade alternative is an **httpOnly cookie**: the browser
attaches it automatically and JavaScript can't read it, so XSS can't
steal it. But cookies are sent on every request, so you now need CSRF
protection (double-submit tokens, SameSite=strict, etc.). Different
set of trade-offs.

For this course, `localStorage` is the right choice — it's one less
mental model. The top-level `README.md` goes deeper.

### Why no Vite proxy?

Vite's proxy was great in v1 (before auth), where GET routes were the
only thing the frontend cared about. In v2 we need a protected client
route `/books/new`, but the Vite proxy forwarded anything starting with
`/books` to the backend — so navigating to `/books/new` returned a 422
error page instead of our React app. Setting `VITE_API_URL` to an
absolute URL keeps client routes and API paths cleanly separated. The
backend already allows the `http://localhost:5173` origin via CORS, so
cross-origin calls just work.

---

## Where to look in the code

- `src/main.jsx:11` — `<BrowserRouter>` + `<AuthProvider>` wrapping
- `src/App.jsx:25` — the routes table
- `src/contexts/AuthContext.jsx:42` — the boot-time `/auth/me` verify
- `src/contexts/AuthContext.jsx:80` — `login()`: POST /auth/login, store
  token, then fetch `/auth/me`
- `src/utils/api.js:36` — `authFetch` signature
- `src/components/ProtectedRoute.jsx:30` — the classic loading / no-user /
  children gate
- `src/components/DashboardLayout.jsx:72` — conditional header UI

If something feels like magic, read these six files in order — that's
the whole auth system.
