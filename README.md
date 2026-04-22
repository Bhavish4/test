# Quizitron — Complete Viva Preparation Guide

---

## 1. PROJECT OVERVIEW

**Name:** Quizitron  
**Type:** Full-Stack Mobile Application  
**Platform:** Android-first (React Native / Expo)  
**Purpose:** An AI-powered quiz platform with a dual-portal system — one for **Admins** to manage content, and one for **Students** to learn through gamified quizzes.

**Core Problem It Solves:**  
Traditional quiz apps are static. Quizitron allows admins to instantly generate entire quizzes using AI (Google Gemini), removing the manual effort of question creation. Students get a gamified experience with streaks, quests, and a live leaderboard to stay motivated.

---

## 2. TECH STACK (Full Breakdown)

| Layer | Technology | Why It Was Chosen |
|---|---|---|
| Mobile Framework | React Native + Expo | Cross-platform (Android focus), fast development with Expo Router |
| Navigation | Expo Router (Drawer) | File-based routing; Drawer gives a native side-menu for both portals |
| Auth | Firebase Authentication | Industry-standard, handles OTP/email auth securely out-of-the-box |
| Backend | Node.js + Express | Lightweight, fast, and great ecosystem for REST APIs |
| Primary Database | MySQL | Relational data (users ↔ quizzes ↔ results ↔ rewards) fits SQL perfectly |
| Secondary Database | MongoDB | Used for audit logs (login events) — flexible schema for event data |
| AI Integration | Google Gemini API | Free-tier availability, strong structured JSON output for quiz questions |
| State Management | React Context API | Lightweight for this project; AuthContext holds the session user globally |
| Token Strategy | JWT (JSON Web Tokens) | Stateless authentication; roles embedded in payload for RBAC |

---

## 3. SYSTEM ARCHITECTURE

### 3.1 Authentication Flow (Step by Step)

```
1. User enters email/password on Login screen
2. Firebase SDK calls signInWithEmailAndPassword()
3. Firebase returns a Firebase ID Token (short-lived, ~1 hour)
4. App sends this token to → POST /auth/session (backend)
5. Backend verifies the token using Firebase Admin SDK
6. Backend looks up the user in MySQL by firebase_uid
7. Backend checks if the user is banned → 403 if banned
8. Backend issues a custom JWT (contains userId, role, email)
9. JWT is stored in AsyncStorage on the device
10. All subsequent API calls include JWT in Authorization: Bearer header
```

### 3.2 Role-Based Access Control (RBAC)

Two roles exist: `admin` and `student`. The role is stored in MySQL and embedded in the JWT. When the JWT is decoded on the backend, the `authorizeRoles("admin")` middleware checks if the role matches before allowing the request.

- **Admin** → Routed to `/(admin)/_layout.tsx` → Drawer with: Dashboard, Quizzes, Users, Rewards
- **Student** → Routed to `/(student)/_layout.tsx` → Drawer with: Dashboard, Quizzes, Leaderboard, Profile

### 3.3 Offline Mode

- When a student attempts a quiz without internet, the result is stored locally using `AsyncStorage`.
- A background service (`OfflineSyncService.ts`) detects network reconnection using `expo-network`.
- It automatically replays queued results to `POST /results` when back online.

---

## 4. DATABASE DESIGN

### 4.1 MySQL — Primary Database

**Why MySQL over MongoDB for the main data?**  
Quizzes, users, and results are highly relational. A student result references a quiz, a quiz references questions, and rewards reference results. Relational integrity (foreign keys) ensures clean, consistent data.

#### Key Tables:

**`users`**
```
id, firebase_uid, email, full_name, role (admin/student),
is_banned, streak_count, last_login_date, two_factor_enabled, created_at
```

**`quizzes`**
```
id, title, category, difficulty (easy/medium/hard),
duration_seconds, is_ai_generated, created_at
```

**`questions`**
```
id, quiz_id (FK), question, options (JSON array),
answer_index, points, order_index
```

**`results`**
```
id, user_id (FK), quiz_id (FK), score, total_questions,
accuracy, time_spent_seconds, created_at
```

**`user_rewards`**
```
user_id (FK), coins, total_points
```

**`badges`** + **`user_badges`** — badge definitions and which users earned them

**`reward_rules`** — configurable rules for how many coins/points each accuracy bracket earns

### 4.2 MongoDB — Audit Logs

Used only for `login_events` collection. Every time a user logs in, a document is inserted with `userId`, `email`, `role`, and `createdAt`. This is schema-free intentionally — future fields can be added without migration.

---

## 5. API DESIGN

### RESTful API — Key Endpoints

| Method | Route | Auth Required | Purpose |
|---|---|---|---|
| POST | /auth/session | None | Firebase token → JWT |
| GET | /users | Admin | List all users |
| GET | /users/:id | Admin | User detail + rewards + history |
| PATCH | /users/me | Any | Update own name |
| PATCH | /users/me/2fa | Any | Toggle 2FA flag |
| PATCH | /users/:id | Admin | Edit student name |
| PATCH | /users/:id/role | Admin | Promote/demote |
| PATCH | /users/:id/ban | Admin | Ban/unban |
| GET | /quizzes | Any | List all quizzes |
| POST | /quizzes | Admin | Create quiz |
| GET | /quizzes/:id | Any | Quiz with questions |
| PUT | /quizzes/:id | Admin | Update quiz |
| DELETE | /quizzes/:id | Admin | Delete quiz |
| POST | /quizzes/ai-generate | Admin | Gemini AI question generation |
| POST | /results | Student | Submit result |
| GET | /results/me | Student | My quiz history |
| GET | /leaderboard | Any | Rankings by points |
| GET | /rewards/me | Student | Coins, points, badges |

---

## 6. AI QUIZ GENERATION (Deep Dive)

### How It Works:

1. Admin selects "Generate with AI ✨" on the Create Quiz screen
2. Admin types a topic (e.g., *"JavaScript Closures and Scope"*)
3. Admin picks difficulty and number of questions
4. The frontend calls `POST /quizzes/ai-generate`
5. The backend (`aiService.js`) calls **Google Gemini** with a carefully crafted prompt
6. The prompt instructs Gemini to return a **strict JSON array** of question objects:
   ```json
   [
     {
       "question": "What is a closure in JavaScript?",
       "options": ["A loop", "A function with access to outer scope", "A class", "An array"],
       "answerIndex": 1,
       "points": 10
     }
   ]
   ```
7. The backend parses this JSON, **randomizes the option order** (so the correct answer isn't always option A), and adjusts `answerIndex` accordingly
8. The quiz is then saved to MySQL with `is_ai_generated = true`

**Model used:** `gemini-1.5-pro` (upgraded from `gemini-1.5-flash` due to 404 error in earlier testing)

---

## 7. GAMIFICATION SYSTEM

### 7.1 Coins & Points
- Rules stored in the `reward_rules` MySQL table
- When a student submits a result (`POST /results`), the `rewardService.js` reads the rules
- Coins and points are calculated based on the accuracy percentage
- `user_rewards.coins` and `user_rewards.total_points` are updated accordingly

### 7.2 Badges
- Automatically awarded based on milestones (e.g., "First Step" = first quiz completed)
- Checked inside `awardForResult()` in `rewardService.js` after every quiz submission
- Stored in `user_badges` junction table

### 7.3 Daily Login Streaks
- On every login, `userService.js` runs the streak logic:
  - If `last_login_date` = yesterday → `streak_count + 1`
  - If `last_login_date` = today → no change (already logged in today)
  - Otherwise → reset streak to 1
- `streak_count` and `last_login_date` are updated in MySQL
- The streak count is returned in the auth response and displayed on the Student Dashboard as "🔥 X Day Streak"

### 7.4 Daily Quest
- "Take 3 Quizzes Today" progress bar
- Calculated **client-side** by filtering the student's result history for entries where `created_at` starts with today's date (YYYY-MM-DD)

---

## 8. SECURITY DESIGN

| Threat | Mitigation |
|---|---|
| Unauthorized API access | Every route uses `authenticateJWT` middleware |
| Student accessing admin routes | `authorizeRoles("admin")` middleware blocks non-admins |
| Banned user logging in | `/auth/session` checks `is_banned` before issuing JWT |
| Fake Firebase tokens | Firebase Admin SDK verifies token signature server-side |
| Secrets in source code | `.env` files excluded from Git via `.gitignore` |
| 2FA | `two_factor_enabled` flag stored per user; toggled via secure API |

---

## 9. NAVIGATION ARCHITECTURE

Both portals use **Expo Router Drawer Navigation** (not Tabs).

**Why Drawer over Tabs?**
- Scales better with more menu items
- More professional/admin-appropriate layout
- Consistent UX between Admin and Student portals
- Header includes a Hamburger menu (☰) icon and a Logout button built into `headerRight`

**Sub-screens** (e.g., Edit Quiz, User Profile) are registered as Drawer screens with `headerShown: false` and `drawerItemStyle: { display: 'none' }` — this hides them from the side menu but still allows navigation via `router.push()`.

---

## 10. KEY DESIGN DECISIONS & TRADE-OFFS

| Decision | Why |
|---|---|
| Firebase Auth + MySQL (not just one) | Firebase handles auth complexity (OTP, token expiry); MySQL handles structured app data with relational integrity |
| JWT instead of sessions | Stateless — backend doesn't need to store sessions; scales horizontally |
| Client-side daily quest calculation | Avoids extra backend query; results already fetched on dashboard load |
| MongoDB for logs only | Avoids over-engineering; login events are schema-free documents, not relational |
| `answerIndex` randomization on AI output | Prevents AI from always putting correct answer first; makes quizzes fair |

---

## 11. LIKELY VIVA QUESTIONS & ANSWERS

**Q: What is the difference between Firebase Auth and your custom JWT?**  
A: Firebase Auth handles the identity verification (email/password, OTP). Once verified, Firebase gives us a short-lived ID token (~1 hour). We exchange that for our own custom JWT on the backend, which embeds the user's MySQL ID and role. This custom JWT is what protects all our API routes — Firebase doesn't know about our `admin`/`student` roles.

**Q: Why did you use two databases?**  
A: MySQL is ideal for structured, relational data where referential integrity matters (users → results → quizzes → rewards). MongoDB is used only for login event logs, which are naturally schema-free documents — we don't JOIN on them, just insert and query by userId.

**Q: What happens if the Gemini API is down?**  
A: The `POST /quizzes/ai-generate` call will throw an error. The frontend catches this error via a try/catch block and shows the admin an Alert with the error message. The quiz is NOT saved. The admin can retry.

**Q: How does offline mode work?**  
A: When a student submits a result, `OfflineSyncService` first checks network connectivity. If offline, it stores the result payload in `AsyncStorage`. On next app open, it detects internet connectivity and replays all queued payloads to the backend in order.

**Q: What is RBAC and how is it implemented here?**  
A: RBAC stands for Role-Based Access Control. Roles (`admin`/`student`) are stored in MySQL. When a user logs in, their role is embedded in the JWT payload. On the backend, an `authorizeRoles("admin")` middleware function decodes the JWT and checks the role before allowing access to admin endpoints. On the frontend, expo-router redirects users to the correct portal based on the role returned from the session.

**Q: How is the correct answer stored and retrieved?**  
A: Questions store an `answerIndex` (integer 0–3) which points to the correct element in the `options` JSON array. When the student selects an option, the frontend compares the selected option's index to the `answerIndex`. When AI generates questions, the backend randomizes the order of options and recalculates the `answerIndex` before saving.

**Q: How does streak tracking work?**  
A: The `users` table has `streak_count` and `last_login_date` columns. In `userService.js`, on every login, we compare today's date to `last_login_date`. If last login was yesterday, streak increments. If it was earlier, streak resets to 1. If it's today already, no change. This logic runs inside `upsertUserFromFirebase()` which is called on every session creation.

**Q: What is Expo Router and how does file-based routing work?**  
A: Expo Router is a file-system-based routing framework built on top of React Navigation. Every file inside the `app/` directory automatically becomes a route. Folders wrapped in parentheses like `(admin)` are route groups that share a layout but don't add a URL segment. `_layout.tsx` in each group defines the navigator (Drawer in our case).

**Q: What is the purpose of `useSafeAreaInsets`?**  
A: On modern phones, the screen has a "safe area" — the status bar at the top (with time, battery, wifi) and home indicator at the bottom. `useSafeAreaInsets` gives us the exact pixel heights of these areas so we can add appropriate padding to our custom headers and prevent content from being hidden under the status bar.

**Q: How is 2FA implemented?**  
A: Currently, the `two_factor_enabled` flag in the MySQL `users` table acts as the toggle. The student can enable/disable it from their Profile screen, which calls `PATCH /users/me/2fa`. In a production app, enabling 2FA would trigger a QR code setup flow (Google Authenticator) and require OTP verification on each login. The flag is the foundation for that future implementation.

---

## 12. PROJECT STATISTICS

- **Frontend Screens:** ~15+ (Auth, Admin Dashboard, Quiz Create/Edit, User Management, Student Dashboard, Quiz Attempt, Results, Leaderboard, Profile, Analytics, History)
- **Backend Endpoints:** ~20+
- **Database Tables:** 8 (MySQL) + 1 collection (MongoDB)
- **AI Integration:** Google Gemini for quiz generation
- **Key npm Packages:** expo-router, @react-navigation/drawer, firebase, axios, @google/generative-ai, mysql2, mongoose, jsonwebtoken, firebase-admin, react-native-chart-kit, i18next
