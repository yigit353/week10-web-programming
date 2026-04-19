Add authentication UI to the ByteBooks React frontend, including login/register pages, auth state management, protected routes, and conditional UI elements based on authentication status.

## Requirements

### 1. Create AuthContext for State Management

Create `src/contexts/AuthContext.jsx`:

**AuthContext should provide:**
- `user`: Current user object (null if not authenticated)
- `token`: JWT token string (null if not authenticated)
- `login(email, password)`: Async function that calls /auth/login, stores token, fetches user data
- `register(username, email, password)`: Async function that calls /auth/register, then auto-login
- `logout()`: Function that clears token and user, removes from localStorage
- `loading`: Boolean indicating if auth check is in progress

**Implementation details:**
- Store token in localStorage: `localStorage.setItem('token', token)` on login
- On component mount, check if token exists in localStorage:
  - If exists, verify token by calling GET /auth/me
  - If valid, set user and token state
  - If invalid (401), remove token from localStorage
- Wrap state in Context.Provider with value object
- Export `useAuth` custom hook: `const useAuth = () => useContext(AuthContext)`

### 2. Wrap App with AuthProvider

In `src/main.jsx` or `src/App.jsx`:
```jsx
import { AuthProvider } from './contexts/AuthContext';

<AuthProvider>
  <App />
</AuthProvider>
```

### 3. Create Login Page

Create `src/pages/LoginPage.jsx`:

**UI elements:**
- Page title: "Login to ByteBooks"
- Email input field (type="email", required, placeholder="Email")
- Password input field (type="password", required, placeholder="Password")
- "Login" submit button
- Link to register page: "Don't have an account? Register here"
- Error message display (if login fails)

**Functionality:**
- Use controlled form (useState for email and password)
- On submit:
  - Prevent default form submission
  - Call `login(email, password)` from useAuth
  - If successful: redirect to "/" using react-router's `useNavigate`
  - If error: display error message (e.g., "Invalid credentials")
- If user is already logged in (check `user` from useAuth), redirect to "/"

**Styling:**
- Center the form on the page
- White card background with padding, rounded corners, shadow
- Input fields with borders, padding, focus states
- Button with primary color background, hover effect
- Error message in red
- Responsive design

### 4. Create Register Page

Create `src/pages/RegisterPage.jsx`:

**UI elements:**
- Page title: "Create Your Account"
- Username input field (type="text", required, minLength=3, placeholder="Username")
- Email input field (type="email", required, placeholder="Email")
- Password input field (type="password", required, minLength=8, placeholder="Password (min 8 characters)")
- Confirm password input field (type="password", required, placeholder="Confirm Password")
- "Register" submit button
- Link to login page: "Already have an account? Login here"
- Error message display

**Functionality:**
- Use controlled form (useState for all fields)
- Client-side validation before submit:
  - Check password and confirm password match (if not, show error: "Passwords don't match")
  - Check password length >= 8 (if not, show error: "Password must be at least 8 characters")
- On submit:
  - Prevent default
  - Call `register(username, email, password)` from useAuth
  - If successful: auto-login and redirect to "/"
  - If error: display error (e.g., "Email already registered", "Username taken")
- If user is already logged in, redirect to "/"

**Styling:**
- Match LoginPage styling for consistency
- Additional field for confirm password

### 5. Create Protected Route Component

Create `src/components/ProtectedRoute.jsx`:

**Implementation:**
```jsx
import { Navigate } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';

function ProtectedRoute({ children }) {
  const { user, loading } = useAuth();

  if (loading) {
    return <div>Loading...</div>; // Or a spinner component
  }

  if (!user) {
    return <Navigate to="/login" replace />;
  }

  return children;
}

export default ProtectedRoute;
```

**Purpose:** Wraps routes that require authentication, redirects to login if not authenticated

### 6. Update Router with Auth Routes

In your existing router configuration (e.g., `src/App.jsx` or `src/router.jsx`):

**Add public routes:**
- `/login` → LoginPage
- `/register` → RegisterPage

**Protect routes that require authentication:**
- `/books/new` → Wrap AddBookPage in ProtectedRoute
- Any other routes that should be protected

**Example:**
```jsx
import ProtectedRoute from './components/ProtectedRoute';

<Routes>
  <Route path="/" element={<HomePage />} />
  <Route path="/books" element={<BookListPage />} />
  <Route path="/login" element={<LoginPage />} />
  <Route path="/register" element={<RegisterPage />} />
  <Route
    path="/books/new"
    element={
      <ProtectedRoute>
        <AddBookPage />
      </ProtectedRoute>
    }
  />
</Routes>
```

### 7. Update API Calls to Include Token

Create a utility function `src/utils/api.js`:

**authFetch function:**
```javascript
export async function authFetch(url, options = {}) {
  const token = localStorage.getItem('token');

  const headers = {
    'Content-Type': 'application/json',
    ...options.headers,
  };

  if (token) {
    headers['Authorization'] = `Bearer ${token}`;
  }

  const response = await fetch(`http://localhost:8000${url}`, {
    ...options,
    headers,
  });

  if (!response.ok) {
    if (response.status === 401) {
      // Token expired or invalid — clear auth
      localStorage.removeItem('token');
      window.location.href = '/login';
    }
    throw new Error(`HTTP error! status: ${response.status}`);
  }

  return response.json();
}
```

**Update all existing API calls:**
- Replace `fetch()` calls with `authFetch()`
- Example: `authFetch('/api/books', { method: 'POST', body: JSON.stringify(book) })`

### 8. Update Navigation Component

Modify your existing navigation component (e.g., `src/components/Navigation.jsx`):

**Show different UI based on auth state:**

```jsx
import { Link } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';

function Navigation() {
  const { user, logout } = useAuth();

  return (
    <nav>
      <Link to="/">ByteBooks</Link>
      <Link to="/books">Books</Link>

      {user ? (
        <>
          <Link to="/books/new">Add Book</Link>
          <span>Welcome, {user.username}</span>
          <button onClick={logout}>Logout</button>
        </>
      ) : (
        <>
          <Link to="/login">Login</Link>
          <Link to="/register">Register</Link>
        </>
      )}
    </nav>
  );
}
```

**Styling:**
- Navigation bar at top with logo on left, links in center, auth UI on right
- Use flexbox for layout
- Logout button styled differently from links (button appearance)
- Username displayed with distinct styling

### 9. Conditionally Show Add Book Form

In your BookListPage or wherever the "Add Book" functionality is:

**Option A:** Remove inline add form, make it a separate protected page at `/books/new`

**Option B:** Show/hide the form based on auth:
```jsx
const { user } = useAuth();

return (
  <div>
    <h1>Books</h1>

    {user && (
      <div>
        <h2>Add a Book</h2>
        {/* Add book form here */}
      </div>
    )}

    {!user && (
      <p>
        <Link to="/login">Login</Link> to add books
      </p>
    )}

    {/* Book list */}
  </div>
);
```

Choose the approach that fits your existing UI structure.

### 10. Add Loading States

**During initial auth check:**
- While AuthContext is verifying the token (on app load), show a loading spinner
- Prevent flash of login page when user is actually authenticated

**During login/register:**
- Disable submit button while request is in progress
- Show loading text: "Logging in..." or "Creating account..."
- Use useState to track loading state in form components

### 11. Error Handling

**AuthContext:**
- Catch errors from login/register API calls
- Store error in state: `const [error, setError] = useState(null)`
- Expose error in context value
- Clear error when user navigates away

**Login/Register pages:**
- Display error message if login/register fails
- Different messages for different errors:
  - "Invalid credentials" (401)
  - "Email already registered" (400)
  - "Network error" (fetch failed)

**API calls:**
- Handle 401 responses globally (token expired → logout and redirect)
- Handle other errors gracefully (show user-friendly messages)

### 12. User Feedback

**Successful actions:**
- After registration: Show success message and redirect
- After login: Redirect to home page
- After logout: Redirect to login page

**Failed actions:**
- Show clear error messages
- Don't reveal too much info (e.g., "Invalid credentials" not "Email not found" or "Wrong password")

## Testing the Implementation

### Manual Testing Checklist

1. **Registration flow:**
   - Navigate to /register
   - Try submitting with mismatched passwords → should show error
   - Try submitting with short password → should show error
   - Register with valid data → should auto-login and redirect to home
   - Try registering with same email → should show "Email already registered"

2. **Login flow:**
   - Navigate to /login
   - Try wrong password → should show "Invalid credentials"
   - Try correct credentials → should login and redirect
   - Verify username appears in navigation
   - Verify "Add Book" link appears

3. **Protected routes:**
   - While logged out, try navigating to /books/new → should redirect to /login
   - While logged in, navigate to /books/new → should show page

4. **Logout:**
   - Click logout button
   - Verify redirected to login page
   - Verify "Add Book" link disappears
   - Verify username disappears from navigation

5. **Token persistence:**
   - Login
   - Refresh the page → should stay logged in (token from localStorage)
   - Manually clear localStorage in DevTools → refresh → should redirect to login

6. **Protected API calls:**
   - While logged out, try to access protected endpoint (should fail)
   - While logged in, create/update/delete book (should succeed)
   - Logout in another tab → try API call → should redirect to login (401 handling)

## Security Notes

**localStorage vs httpOnly cookies:**
- This implementation uses localStorage for simplicity (easier to learn)
- In production, consider httpOnly cookies for better XSS protection
- For this course: localStorage is acceptable, but add a comment explaining the tradeoff

**XSS protection:**
- React escapes content by default (prevents XSS)
- Never use `dangerouslySetInnerHTML` with user content
- Sanitize any user input displayed as raw HTML

**CSRF protection:**
- Not needed for token-based auth (no cookies with auto-send)
- Would be needed if using session cookies

## Code Organization

Suggested file structure:
```
bytebooks-frontend/
├── src/
│   ├── contexts/
│   │   └── AuthContext.jsx
│   ├── pages/
│   │   ├── LoginPage.jsx
│   │   ├── RegisterPage.jsx
│   │   ├── HomePage.jsx
│   │   ├── BookListPage.jsx
│   │   └── AddBookPage.jsx
│   ├── components/
│   │   ├── Navigation.jsx
│   │   └── ProtectedRoute.jsx
│   ├── utils/
│   │   └── api.js
│   ├── App.jsx
│   └── main.jsx
```

## Styling Recommendations

**Consistent theme:**
- Use the same color scheme from previous weeks
- Primary color for buttons and links
- Error messages in red
- Success messages in green
- Neutral background for forms

**Form styling:**
- Input fields: border, padding, rounded corners, focus state (outline or box-shadow)
- Buttons: padding, rounded corners, hover effect (brightness or scale)
- Spacing: adequate margin/padding between elements
- Accessibility: proper labels, placeholder text, error messages

**Responsive design:**
- Forms should be centered and have max-width (e.g., 400px)
- Mobile-friendly: stack elements vertically on small screens
- Touch-friendly button sizes

## Important Notes

- Ensure API base URL is configurable (e.g., `const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:8000'`)
- Add comments explaining token storage tradeoff (localStorage vs httpOnly cookies)
- Handle edge cases: expired tokens, network errors, API downtime
- Consider adding a "Remember Me" checkbox (not required, but good practice)
- Token refresh is not implemented (access tokens expire after 60 min) — acceptable for this exercise

The implementation should be complete, visually polished, and provide a smooth authentication experience that integrates seamlessly with the existing ByteBooks frontend.
