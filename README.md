# 🎓 ECE 28 — Student Command Center & Cohort Super Hub

A unified, zero-cost web portal built for the **Electronics & Communications Engineering (Class of 2028)** cohort at Alexandria University. It consolidates lecture & assignment tracking, automated grade analytics, bell-curve visualizations, and Notion study vaults into a single responsive interface.

🌐 **Live Portal:** [https://abdo-su-do.github.io/ECE28/](https://abdo-su-do.github.io/ECE28/)

---

## ✨ Key Features

### ⚡ 1. Study & Task Command Center
* **Subject & Exam Countdown Strip:** Live completion progress bars (`Done / Total • %`) paired with color-coded countdown badges to each final exam, horizontal scroll controls, and a **Hide Subject** toggle (synced across devices) for students not registered in every course.
* **Smart "What Should I Study Next?" Queue:** Dynamically expands to surface all uncompleted **High-Priority** items and deadlines due within **48 hours** (including overdue tasks), ranked by active `In Progress` status, urgency, and personal priority.
* **Interactive Lecture & Task Feed:** Filter by status (`All`, `In Progress`, `On Waiting`, `Completed`) or type (`Lectures`, `Tasks`), cycle personal priorities (`Low` / `Med` / `High`), open direct Google Drive slide folders, and celebrate completed items with confetti.
* **Anonymous Cohort Crowd-Stats:** Displays real-time completion percentages (`🔥 68% of EC28 done`) via a privacy-safe Postgres RPC function without exposing individual student activity.

### 📊 2. Automated Grade Analytics & Bell Curves
* **Linked Student ID Report Card:** Signing up once permanently binds a student's ID to their profile, automatically aggregating scores across all published `.xlsx` / `.csv` sheets in `/subjects/`.
* **Cohort Standing & Metrics:** Calculates cumulative percentage, subject-by-subject difference against the class mean, exact cohort rank, and percentile standing (`Top X%`).
* **Interactive Histograms & Final Planner:** Embeds the standalone analytics engine (`indexGradesOnly.html`) for bell-curve score distributions, target final exam grade calculations, and shareable flex cards.

### 📘 3. Notion Vault & Exam Capsules Bridge
* **Centralized Knowledge Hub:** Direct integration with the EC28 Notion workspace, per-subject Exam Capsules, lab manuals, and Google Drive resource folders.

### ⚙️ 4. Cohort Representative Admin Panel
* **Role-Based Access Control:** Unlocked automatically for accounts flagged with `is_admin = true` in Supabase.
* **Live Publishing & Bulk Tools:** Add subjects with exam dates and Notion/Drive URLs, publish individual assignments with deadlines, or bulk-publish entire 12-lecture syllabi in one click.

---

## 🛠️ Architecture & Tech Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Frontend & Hosting** | HTML5, Tailwind CSS, Vanilla JS (GitHub Pages) | Zero-build static deployment |
| **Backend & Auth** | Supabase (PostgreSQL + Auth + RLS) | Cross-device state sync, user profiles & row-level security |
| **Spreadsheet Parsing** | SheetJS (`xlsx`) | Client-side Excel/CSV grade extraction |
| **Visualizations & FX** | Chart.js, `canvas-confetti` | Cohort bell curves & completion feedback |

---

## 📂 Repository Structure

```text
ECE28/
├── index.html              # Unified Super Hub (Auth, Study Tracker, Grades, Notion & Admin)
├── indexGradesOnly.html    # Standalone cohort grade analytics & bell-curve visualizer
├── subjects/               # Published cohort grade spreadsheets (.xlsx)
└── README.md               # Project documentation


🚀 Self-Hosting / Setup Guide
Clone or Fork this repository and enable GitHub Pages on the main branch.

Create a Free Supabase Project:

Disable Confirm email under Authentication > Providers > Email so students can sign in immediately without hitting free-tier email rate limits.

Run the schema SQL in the SQL Editor to create profiles, subjects, items, and user_progress with Row-Level Security enabled, plus the get_crowd_stats() RPC function.

Configure Keys:

Paste your Supabase Project URL and anon public key into the CONFIG object inside index.html.

Grant Rep Admin Access:

Register your account on the live site, open Supabase > Table Editor > profiles, and set is_admin = true on your row.

🔒 Privacy & Security
Passwords are hashed and salted via Supabase Auth (bcrypt) over HTTPS; plaintext passwords are never stored or accessible.

Strict Row-Level Security (RLS) policies ensure students can only read and modify their own progress rows and hidden-subject preferences.

Crowd completion percentages are aggregated server-side (SECURITY DEFINER RPC) so individual completion states remain private.
