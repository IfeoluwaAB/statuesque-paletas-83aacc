# AGENTS.md — HabitCircle

## Project Architecture

This is a **zero-build single-file web app**. Everything lives in `index.html`.

```
index.html       ← entire app: HTML + CSS + React JSX
README.md        ← user-facing setup and usage guide
AGENTS.md        ← this file
```

There is no package.json, no node_modules, no build step. The file is deployed by drag-and-drop onto Netlify.

## Key Directories / Paths

All Firebase Realtime Database data is stored under the `habitcircle/` prefix:

| Path | Contents |
|------|----------|
| `habitcircle/users/{username}` | User record: username, passwordHash, isAdmin, joinedAt |
| `habitcircle/sharedHabits/{id}` | Group habits (admin-managed) |
| `habitcircle/personalHabits/{username}/{id}` | Personal habits per user |
| `habitcircle/checkins/{YYYY-MM-DD}/{username}/{habitId}` | Daily check-in booleans |

## Coding Conventions

- All React components are function components using hooks
- Firebase listeners use `.on('value', ...)` for real-time updates and are cleaned up in `useEffect` return functions
- State initialises as `null` (loading) and renders a spinner until data arrives
- No external state library — component-local `useState` + Firebase for shared state
- CSS uses CSS custom properties (`:root` vars) for the colour palette
- No TypeScript, no linting config — plain JS/JSX transpiled by Babel Standalone at runtime

## Non-Obvious Decisions

### Password hashing
Passwords are hashed client-side with a simple polynomial hash (`hashPass`). This is intentional — Firebase Realtime Database has no server-side auth for custom usernames without Firebase Auth. For a private friend group this is acceptable. The hash prevents plaintext storage but is not cryptographically secure.

### First-user-is-admin pattern
On register, the app reads `habitcircle/users` and grants admin status if the result is empty. There is a small race window if two people register simultaneously; for a friend group this is acceptable.

### Daily key
`todayKey()` returns `new Date().toISOString().slice(0, 10)` — a UTC date string. All group members must be in the same timezone for "today" to be consistent, or at least close enough that UTC midnight doesn't cause confusion. This is by design to avoid timezone complexity in a zero-backend app.

### Firebase config
The config is pasted directly into the `<script>` block. This is normal for Firebase web apps — the config is not secret (Firebase security is enforced by Database Rules, not by keeping the config private).

## Adding Features

- **New habit types**: add a new path under `habitcircle/` and follow the sharedHabits pattern
- **Streaks**: store per-user streak counters at `habitcircle/streaks/{username}` updated on check-in
- **Push notifications**: would require a service worker and a backend function — out of scope for single-file
- **Theming**: all colours are CSS variables in `:root` — easy to override
