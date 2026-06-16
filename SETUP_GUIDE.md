# Tarbiya — Inspection & Evaluation System
### Setup & Operations Guide

A single-file web application for tracking a study group's **book reading & comprehension tests, daily prayers (Salah), zikr/awrad, duties, and attendance** — with **role-based password login** (Admin / Supervisor / Member) and a **Google Firebase** backend so it runs online for everyone.

Interface languages: **English · Тоҷикӣ (Tajik) · Русский (Russian)** — switch any time from the language buttons on the login screen or sidebar.

---

## 1. What you have

| File | Purpose |
|------|---------|
| `index.html` | The complete application (UI + logic + Firebase). Open it directly to preview. |
| `firestore.rules` | Database security rules enforcing role-based access. Paste into Firebase. |
| `SETUP_GUIDE.md` | This guide. |

> **Try it now:** double-click `index.html`. With no keys entered it runs in **DEMO MODE** (local sample data, nothing saved online). Use the demo to explore the interface, then follow Section 3 to go online.

---

## 2. How the system works

**Roles & access**

| Role | Can do |
|------|--------|
| **Admin** | Everything: create/edit/delete users, manage all groups, enter & view all activities, full reports and ranking, CSV export. |
| **Supervisor** | Manage only the members in **their own group** (`groupId`): record comprehension scores, prayers, zikr, duties, attendance; view their group's dashboard & ranking. |
| **Member** | Log in to view **their own** profile, books/tests, prayers, zikr and duties (and mark duties done / log own prayers & zikr). Members cannot edit their own test scores. |

**Tracked data → Overall Score.** Each member's *Overall Score* is the average of six sub-metrics, each color-coded (Excellent ≥85% · Good ≥70% · Fair ≥50% · Weak <50%):

1. Comprehension — average of test scores (score ÷ max).
2. Prayer consistency — % of the **six** daily prayers performed (Fajr, Dhuhr, Asr, Maghrib, Isha, **Tahajjud**).
3. Zikr achievement — average of count ÷ target per entry.
4. Reading — daily pages logged ÷ the member's reading target.
5. Duty completion — % of assigned duties marked done.
6. Attendance — % of gatherings present.

**Daily targets.** Each member has a *Zikr target/day* and *Reading target (pages)/day* (set on the **Daily Targets** screen or in the member's profile). The Targets screen also shows today's achievement vs. target. Members see their own targets and today's progress on **My Profile**.

**Charts & filters.** The Dashboard and each member's profile show a **30-day trend chart** (prayers, zikr, attendance, reading). **Reports** has a date-range filter (Today / 7 days / 30 days / This month / All time / Custom) plus CSV export. The **Bulk Attendance** screen marks the whole group present/absent for a chosen date in one save.

**Everything is editable.** Staff can add, edit and delete records in every section; members can log their own books, reading, prayers, zikr and mark duties done.

**Comprehension Tests (auto-graded).** Staff build tests in the **Comprehension Tests** section: add a title/book, optionally assign to a group, then add questions — Multiple choice (one correct option) or True/False — and mark the answer key. Members open **Take a Test**, answer, and submit; the system grades instantly, records the score, and writes it into the member's Comprehension metric so their comprehension **level** (Excellent / Good / Fair / Weak), ranking and reports update automatically — no manual grading. Staff see every member's result under each test's **Results**. Scores are computed only from the answer key, so members cannot self-grade. A sample test ("Riyad as-Salihin — Chapter 1") is included in demo mode.

**Daily Targets are now configurable.** Besides the built-in Zikr/day and Reading pages/day, staff can **Add Target Type** (e.g. Quran pages, Hifz lines, Sunnah prayers) with a name, unit and default value, then edit or delete those sub-parts. Each member gets an editable target value per type plus a "today" actual input that auto-computes achievement against the target.

---

## 3. Connect Firebase (go online) — ~10 minutes

### Step 1 — Create the project
1. Go to <https://console.firebase.google.com> → **Add project** → name it (e.g. *Tarbiya*) → create.

### Step 2 — Enable Authentication
1. Left menu → **Build → Authentication → Get started**.
2. **Sign-in method** tab → enable **Email/Password** → Save.

### Step 3 — Create the database
1. Left menu → **Build → Firestore Database → Create database**.
2. Choose **Production mode** → pick a location → Enable.

### Step 4 — Add the security rules
1. Firestore → **Rules** tab.
2. Delete the default content, paste everything from `firestore.rules`, click **Publish**.

### Step 5 — Register a Web app & copy the keys
1. Project **Settings** (gear icon) → **General** → scroll to **Your apps** → click the **Web** icon `</>`.
2. Register the app (any nickname) → Firebase shows a `firebaseConfig = { ... }` block.
3. Open `index.html` in a text editor, find the block near the top of the `<script>`:
   ```js
   const firebaseConfig = {
     apiKey:            "YOUR_API_KEY",
     ...
   };
   ```
4. Replace every placeholder with the values from your console. Save the file.
   *(As soon as the real `apiKey` is in place, DEMO MODE turns off automatically.)*

### Step 6 — Create the first Admin
1. Firebase Console → **Authentication → Users → Add user**. Enter an email + password — this is your admin login.
2. Open the app, sign in with those credentials. **The first-ever login automatically becomes Admin.**
3. From **Members → Add User**, create your Supervisors and Members. Each gets a login email + temporary password (default `Tarbiya123!` — change it). Assign each person a `groupId` (e.g. `g1`, `g2`) so supervisors and members line up to the same group.

---

## 4. Publish it online (so others can reach it)

The app is one static file — host it free on any of these:

- **Firebase Hosting** (recommended, same project):
  1. Install Node.js, then in a terminal: `npm install -g firebase-tools`
  2. `firebase login`
  3. In the folder with `index.html`: `firebase init hosting` (choose existing project, set public dir to `.`, single-page: No)
  4. `firebase deploy` → you get a public `https://YOUR-PROJECT.web.app` URL.
- **GitHub Pages / Netlify / Vercel** — drag-and-drop the folder; works the same.

Everyone then opens that URL and logs in with their own account.

---

## 5. Day-to-day use

| Task | Where |
|------|-------|
| Add a person & their login | **Members → Add User** (Admin) |
| Assign a book / set reading progress | **Books & Comprehension → Assign Book** |
| Record a comprehension test result | **Books & Comprehension → Record Test Score** |
| Log daily prayers | **Prayers → Log Prayers** |
| Set & log zikr/awrad | **Zikr → Add Zikr Target** |
| Assign duties / mark attendance | **Duties & Attendance** |
| See ranking & export | **Reports → Export CSV** |

---

## 6. Security notes

- Passwords are handled by Firebase Authentication (industry-standard, hashed) — never stored in the app or database.
- The `firestore.rules` file is the real enforcement layer: even if someone edits the front-end, the database rejects access outside a user's role and group.
- Members cannot modify their own comprehension scores (staff-only by rule).
- To reset the demo data while testing, clear the site's browser storage (DevTools → Application → Local Storage → delete `demoData`).

---

## 7. Suggested next enhancements

1. **Charts** — add 30-day trend lines (Chart.js) per member on the profile page.
2. **Date-range filters** on Reports (today / week / month / all-time).
3. **Bulk attendance** — mark a whole gathering present in one screen.
4. **Parent/observer role** — read-only access to a single member.
5. **Automated weekly digest** emailed to supervisors.

Tell me which of these to build next and I'll extend the same file.
