# Study Planner (Firebase)
**Student:** Khadija Qureshi
**Roll Number:** S25BDOCS1M01123
**Class:** BS-CS 4th, Section 4M

**Course:** BS-CS 4th – ADBMS (CS208) – Firebase Project Assignment
**Assigned project:** Study Planner — add study sessions, subjects, deadlines and progress.

A small web app where a student signs up, adds subjects with deadlines and target study hours, plans study sessions, marks them done, and sees progress per subject.

## Tech stack
- HTML, CSS, vanilla JavaScript (ES modules, no build step)
- Firebase Authentication (Email/Password)
- Cloud Firestore
- Firebase Spark (free) plan only. No Storage, Functions, SMS auth or billing account.

## Features
- **Authentication:** sign up, sign in, sign out, input validation and friendly error messages.
- **Subjects (CRUD):** add, view, edit, delete. Each has a deadline and target hours. Deleting a subject also deletes its sessions.
- **Study sessions (CRUD):** add, view, edit, delete, and toggle Planned / Done.
- **Progress:** each subject shows a progress bar (done minutes ÷ target hours), days left until the deadline, and overdue warnings. A summary row shows totals.
- **Queries & updates:**
  - Live listeners (`onSnapshot`) update the UI instantly.
  - Filter: `where("uid", "==", currentUser.uid)` plus UI filters by subject and status.
  - Sort: subjects by nearest deadline, sessions by date.
  - Small queries with `limit()`.

## Firestore data model
`subjects/{id}`
| field | type |
|---|---|
| uid | string (owner) |
| name | string (1–60) |
| deadline | string `YYYY-MM-DD` |
| targetHours | number (1–500) |
| createdAt | timestamp |

`sessions/{id}`
| field | type |
|---|---|
| uid | string (owner) |
| subjectId, subjectName | string |
| title | string (1–100) |
| date | string `YYYY-MM-DD` |
| minutes | number (5–600) |
| status | `"planned"` or `"done"` |
| notes | string (≤300) |
| createdAt | timestamp |

## Security rules
See `firestore.rules`.
- Authentication is required for everything.
- Every document stores the owner's `uid`; a user can only read, update or delete documents where `uid == request.auth.uid`, and can only create documents with their own uid.
- The `uid` field cannot be changed on update.
- Field types and ranges are validated.
- All other paths are denied.
- This app has no admin or shared features, so no admin role is needed.

## Run locally
1. Create a Firebase project (Spark plan, no billing account).
2. Enable **Authentication → Email/Password**.
3. Create a **Firestore Database** (production mode) and paste `firestore.rules` into the Rules tab, then Publish.
4. Register a **Web app** in Project settings and copy the config into `firebase-config.js`.
5. Serve the folder (ES modules do not work from `file://`):
   ```
   python -m http.server 8000
   ```
   Open http://localhost:8000

## Deploy
Deployed on Vercel as a static site (framework preset: *Other*, no build command).

## Test account
Create your own account on the sign-up screen. (Add test credentials here if needed. Never share service account keys.)
