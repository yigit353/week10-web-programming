Add JWT-based authentication to the ByteBooks FastAPI backend. This includes user registration, login, password hashing, token generation, and protecting endpoints.

## Requirements

### 1. Install Required Libraries

Add these dependencies to your project:
```bash
pip install passlib[bcrypt] python-jose[cryptography]
```

- `passlib[bcrypt]`: Password hashing with bcrypt algorithm
- `python-jose[cryptography]`: JWT token creation and validation

### 2. Create User Model

Add a User model to your database schema with these fields:
- `id`: Integer, primary key, auto-increment
- `username`: String (50 chars), unique, indexed, not nullable
- `email`: String (100 chars), unique, indexed, not nullable
- `hashed_password`: String (255 chars), not nullable
- `created_at`: DateTime, default to current UTC time

Use SQLAlchemy declarative base. Add this to your existing models file or create a new `models/user.py`.

### 3. Create Pydantic Schemas for Auth

Create Pydantic models for request/response validation:

**UserCreate** (for registration):
- `username`: str (min length 3, max 50)
- `email`: EmailStr (use Pydantic's EmailStr validator)
- `password`: str (min length 8)

**UserLogin** (for login):
- `email`: EmailStr
- `password`: str

**Token** (for login response):
- `access_token`: str
- `token_type`: str (default "bearer")

**UserResponse** (for /auth/me):
- `id`: int
- `username`: str
- `email`: str
- `created_at`: datetime
- Configure: `from_attributes = True` to work with SQLAlchemy models

### 4. Configuration and Security

Create a `config.py` or add to existing config:
```python
SECRET_KEY = "09d25e094faa6ca2556c818166b7a9563b93f7099f6f0f4caa6cf63b88e8d3e7"
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 60
```

**Note:** In production, load SECRET_KEY from environment variable. For this exercise, hardcoding is acceptable.

### 5. Password Hashing Utilities

Create a `utils/auth.py` file with these functions:

**hash_password(password: str) -> str:**
- Use `passlib.context.CryptContext` with bcrypt scheme
- Hash the password and return the hash string

**verify_password(plain_password: str, hashed_password: str) -> bool:**
- Use the same CryptContext
- Verify the plain password against the hash
- Return True if match, False otherwise

### 6. JWT Token Utilities

In the same `utils/auth.py` file, add:

**create_access_token(data: dict) -> str:**
- Create a copy of the data dictionary
- Add `exp` (expiration) claim: current UTC time + ACCESS_TOKEN_EXPIRE_MINUTES
- Encode the payload using `jose.jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)`
- Return the JWT token string

**decode_access_token(token: str) -> dict:**
- Decode the token using `jose.jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])`
- If decoding fails or token is expired, raise `JWTError`
- Return the payload dictionary

### 7. Dependency for Getting Current User

Create a dependency function `get_current_user` that:
- Uses `HTTPBearer(auto_error=False)` from `fastapi.security` as the
  security scheme. (Why not `OAuth2PasswordBearer`? That scheme tells
  Swagger to POST form-encoded `username`/`password` to the `tokenUrl`,
  but our `/auth/login` takes JSON `{email, password}`. Using
  `HTTPBearer` gives Swagger a single-field "paste your token" Authorize
  dialog, which matches our JSON login flow cleanly. `auto_error=False`
  lets us return the same 401 "Could not validate credentials" for a
  missing header as for a bad token, instead of FastAPI's default 403.)
- Extracts the token from the `Authorization: Bearer <token>` header
  (via `HTTPAuthorizationCredentials.credentials`)
- Decodes the token using `decode_access_token`
- Extracts the user_id from the `sub` claim in the payload
- Queries the database for the user by ID
- If the header is missing, the user is not found, or the token is
  invalid/expired, raise HTTPException 401 "Could not validate
  credentials" with a `WWW-Authenticate: Bearer` header (RFC 6750)
- Returns the User object

Add this to `dependencies/auth.py` or directly in your auth router file.

### 8. Create Auth Router with Endpoints

Create `/routers/auth.py` with these endpoints:

#### POST /auth/register
- Request body: UserCreate schema
- Check if email already exists in database:
  - If exists: raise HTTPException 400 "Email already registered"
- Check if username already exists:
  - If exists: raise HTTPException 400 "Username already taken"
- Hash the password using `hash_password`
- Create new User in database with hashed password
- Return the created user (UserResponse schema)
- Status code: 201 Created

#### POST /auth/login
- Request body: UserLogin schema
- Query database for user by email
- If user not found: raise HTTPException 401 "Invalid credentials"
- Verify password using `verify_password(password, user.hashed_password)`
- If password incorrect: raise HTTPException 401 "Invalid credentials"
- Create JWT token payload: `{"sub": str(user.id)}`
- Generate token using `create_access_token`
- Return Token schema: `{"access_token": token, "token_type": "bearer"}`

#### GET /auth/me
- Requires authentication: Use `Depends(get_current_user)`
- Return the current user (UserResponse schema)
- This endpoint demonstrates how to protect routes

### 9. Update Books Endpoints to Require Authentication

Modify your existing books router:

**Keep these endpoints PUBLIC (no auth required):**
- GET /books (list all books)
- GET /books/{id} (get single book)

**Protect these endpoints (require auth):**
- POST /books (create book) — add `current_user: User = Depends(get_current_user)` parameter
- PUT /books/{id} (update book) — same
- DELETE /books/{id} (delete book) — same

You don't need to enforce ownership (any authenticated user can modify any book) for this exercise. Just require that the user is logged in.

### 10. Update Main Application

In your `main.py`:
- Import and include the auth router: `app.include_router(auth.router, tags=["auth"])`
- Ensure database tables are created (run migrations or use `Base.metadata.create_all()` if using SQLite for development)

### 11. CORS Configuration

Add CORS middleware to allow frontend to call the API:
```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],  # Vite dev server
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## Testing the Implementation

After implementing, test using FastAPI's automatic Swagger UI (http://localhost:8000/docs):

1. **Register a new user:**
   - POST /auth/register
   - Body: `{"username": "testuser", "email": "test@example.com", "password": "password123"}`
   - Should return 201 with user data

2. **Login:**
   - POST /auth/login
   - Body: `{"email": "test@example.com", "password": "password123"}`
   - Should return `{"access_token": "eyJ...", "token_type": "bearer"}`
   - Copy the access_token

3. **Use the Authorize button in Swagger UI:**
   - Click the "Authorize" button at top right
   - You should see a single "Value" field (that's `HTTPBearer`; if you
     see an OAuth2 form with `username`/`client_id`/`client_secret`,
     you used `OAuth2PasswordBearer` instead — switch to `HTTPBearer`)
   - Paste the raw token (no "Bearer " prefix — Swagger adds it)
   - Click "Authorize", then "Close"

4. **Test protected endpoint:**
   - GET /auth/me (should now work and return your user data)
   - POST /books (should now work with authentication)

5. **Test without token:**
   - Click "Logout" in Swagger UI
   - Try POST /books — should get 401 Unauthorized

## Database Migration

If using SQLAlchemy with existing database:
- Create migration for users table (if using Alembic)
- Or drop and recreate database (acceptable for development): `rm bytebooks.db` then restart server

## Error Handling

Ensure proper error responses:
- 400 Bad Request: Email/username already exists, validation errors
- 401 Unauthorized: Invalid credentials, invalid/expired token
- 404 Not Found: User not found
- 422 Unprocessable Entity: Pydantic validation errors (automatic)

## Code Organization

Suggested file structure:
```
bytebooks-api/
├── main.py
├── config.py
├── models/
│   ├── __init__.py
│   ├── user.py
│   └── book.py
├── schemas/
│   ├── __init__.py
│   ├── user.py
│   └── book.py
├── routers/
│   ├── __init__.py
│   ├── auth.py
│   └── books.py
├── utils/
│   ├── __init__.py
│   └── auth.py
└── dependencies/
    ├── __init__.py
    └── auth.py
```

Adapt to your existing project structure. The key is separating concerns: models, schemas, routers, utilities, dependencies.

## Important Notes

- Never log passwords or tokens in production
- Use environment variables for SECRET_KEY in production
- Consider adding rate limiting for login endpoint (not required for this exercise)
- Token expiration is set to 60 minutes — adjust as needed
- This implementation uses access tokens only (no refresh tokens) — sufficient for learning
- Always use HTTPS in production (tokens sent over HTTP can be intercepted)

The implementation should be complete, testable via Swagger UI, and ready for frontend integration in Session 2.
