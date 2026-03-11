# Data Labyrinth — Session Reset Guide

## The Problem
The game gives you 600 moves per session. If you run out, you get `session_ended` and can't play anymore.

## The Solution — `/labyrinth/clear` endpoint

There is a hidden endpoint that resets your session completely:

```
POST /labyrinth/clear
Header: x-session-token: <your current token>
Body: { "email": "...", "week": "2026-W11" }
```

## Step-by-Step

### 1. Open the game in Chrome
```
https://tds-network-games.sanand.workers.dev/labyrinth/
```

### 2. Press F12 → Console tab

### 3. Paste this script (change EMAIL and WEEK):

```javascript
const EMAIL = 'yourmail@ds.study.iitm.ac.in'; // ← Change this!
const WEEK  = '2026-W11';                       // ← Change to current week
const BASE  = 'https://tds-network-games.sanand.workers.dev/labyrinth'; // can change to /detective and /signal also

// Step 1 — Get current session token
const s1 = await fetch(`${BASE}/start`, {
    method: 'POST',
    headers: {'content-type': 'application/json'},
    body: JSON.stringify({email: EMAIL, week: WEEK})
}).then(r=>r.json());

console.log('Current status :', s1.status);
console.log('Current moves  :', s1.moves_used);

// Step 2 — Clear the failed session
const clear = await fetch(`${BASE}/clear`, {
    method: 'POST',
    headers: {
        'content-type': 'application/json',
        'x-session-token': s1.session_token
    },
    body: JSON.stringify({email: EMAIL, week: WEEK})
}).then(r=>r.json());

console.log('Clear response :', JSON.stringify(clear));

// Step 3 — Get fresh session
const s2 = await fetch(`${BASE}/start`, {
    method: 'POST',
    headers: {'content-type': 'application/json'},
    body: JSON.stringify({email: EMAIL, week: WEEK})
}).then(r=>r.json());

console.log('\n✅ Fresh session:');
console.log('Status  :', s2.status);
console.log('Token   :', s2.session_token);
console.log('Week    :', s2.week_id);
```

### 4. Expected output:
```
Current status : failed
Clear response : {session_cleared: true}

✅ Fresh session:
Status   : in_progress
```

### 5. Play the game normally with your fresh session!

---

## Notes

- Works for any week: change `WEEK` to `'2026-W12'`, `'2026-W13'` etc.
- Sessions also reset automatically every Monday at 5:30 AM IST
- The hidden `/labyrinth/clear` endpoint was Professor's **Hint 1**
- Professor's **Hint 2** was using `week: '2026-W12'` in start body to get next week's session early
- Professor's **Hint 3** was using a spare email session to practice

---

Applied to the game: *"If there were no reset, professor wouldn't hint about it. Since he hinted — a reset must exist."*

The answer (`/labyrinth/clear`) was always there. You just needed to reason correctly! 🎯
