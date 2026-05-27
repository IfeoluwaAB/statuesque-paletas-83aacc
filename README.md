# HabitCircle

A group accountability and habit tracker for WhatsApp friend groups. Everyone in the group sees the same real-time data — who's done what, how far along they are, and how they rank for the day.

## Key Technologies

- **React 18** (via CDN, no build step)
- **Babel Standalone** (JSX in-browser transpilation)
- **Firebase Realtime Database** (free tier, real-time sync for all group members)
- **Google Fonts** — Playfair Display + DM Sans
- Single `index.html` — no npm, no terminal, no build tools

## Setup

1. Create a free Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
2. Enable **Realtime Database** in your Firebase project (start in test mode)
3. Copy your Firebase config object
4. Open `index.html` in Notepad and paste your config into the `firebaseConfig` block near the top of the `<script>` tag
5. Drag and drop the file onto [netlify.com/drop](https://app.netlify.com/drop) — you'll get a free live URL instantly

## Firebase Security Rules (recommended)

```json
{
  "rules": {
    "habitcircle": {
      ".read": "auth != null",
      ".write": "auth != null"
    }
  }
}
```

> For a private friend group, "test mode" (open read/write) is fine while you're getting started.

## Running Locally

Just open `index.html` in any browser — no server needed.

## Features

- **Username + password login** (no email required)
- **First registrant becomes admin** automatically
- **Group habits** — added/deleted by admin, visible to everyone
- **Personal habits** — private per user
- **Today tab** — tap habits to check them off, progress bar updates live
- **Circle tab** — real-time leaderboard ranked by daily completion %
- **Habits tab** — manage shared and personal habits with emoji picker
- Daily check-ins reset automatically each new day
