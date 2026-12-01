# 90 Days to Become an AI Engineer
Developed and updated by **Mahendra Singh** · Medium: https://medium.com/@mahendraa1188

A static site: no build step. Files:

| File | What it is |
|---|---|
| `index.html` | The whole app: login, batch calendar, 12-week plan, tracker, library, gallery, AI tutor, admin dashboard |
| `course-data.js` | Index of all 1,544 lessons of *AI from Zero to Hero* (for the Course library + search) |
| `images.js` + `imgpack/` | 398 diagrams and figures from the same course, packed into 9 files (`imgpack/pack-NN.json`), with the lesson each one belongs to. The old `images/` folder is no longer needed. |
| `course/part-01.json` … `part-40.json` + `course/map.json` | All 1,544 lessons, bundled into 40 files, that students read **on this site** |
| `course/figs.js` | The interactive figures used inside some lessons |
| `glossary.js` | The AI dictionary: 3,888 words with one-line meanings |
| `supabase-setup.sql` | One-time database setup for real student accounts |

## How the site is organised (v4)
Five pages, same on phone (bottom tab bar) and laptop (top menu):
- **Start here**: 4 steps for a new student: account → choose level → join batch → first lesson. Then a "Continue where you left off" card.
- **My plan**: Foundations (for complete beginners), Week 0 setup, and the 12 weeks. Each week reads 1 → 2 → 3: lessons, videos, project.
- **Lessons**: *My path* (only the lessons this student needs, in order), *All 1,544 lessons*, and the *AI dictionary*. Lessons open in a reader on this site with quizzes, diagrams, maths and code, "Mark as done and continue", and tooltips on difficult words.
- **Tracker**: the 92-day chain and moving progress to another device.
- **Videos & resources**: videos, CampusX, diagrams, roadmaps, what to learn/skip, free resources.

Student levels: **completely new** (gets ~2 weeks of Foundations: what AI is, computer setup, Python basics), **knows some coding** (starts at Week 0; Foundations optional), **experienced** (same 12 weeks plus "Go deeper" links to full course phases). The AI tutor also adapts its explanations to the level.

## What's new in this version
- **Login for every student**: full name, email, password, country, state, city. Where they are joining from is also detected from their internet connection (city / region / country + time zone) and saved separately, so you can compare it with what they typed.
- **Admin dashboard** (teacher only): every student with location, batch, progress, projects shipped, lessons read, join date, last seen. Search + **Download CSV**. Open it from your avatar menu or `yoursite/#admin`. Passwords are never visible to anyone.
- **Progress syncs to the account**, so a student can switch phone ↔ laptop and keep their ticks.
- **AI from Zero to Hero inside the plan**: each week has 4–6 matched lessons (with a one-line idea, minutes and a tick box), a hands-on lab, cheat sheets and diagrams. A new "Course lessons read" bar tracks them.
- **Course library**: all 32 phases, filter by part, search 1,544 lessons; lessons in your plan are marked W1–W12.
- **Visual library**: all 398 course pictures in a gallery with a lightbox that links to the lesson.
- **Unsloth** fine-tuning guide and free Colab notebooks added to Week 8 and Resources.
- Design: animated neural-network background, aurora glow, word-by-word headline, count-up stats, spotlight cards, tool marquee, a 3D drag-to-spin carousel of the 12 projects, confetti when a project is shipped, light/dark toggle. All respect "reduce motion".

## Switch on real accounts (about 10 minutes, free)
Without this step, accounts are saved only in each student's own browser (fine for testing, but you won't see students who sign up on other devices).

1. Create a free project at https://supabase.com.
2. **SQL Editor → New query** → paste all of `supabase-setup.sql` → change `your-email@example.com` at the bottom to your email → **Run**.
3. **Project Settings → API**: copy the **Project URL** and the **anon public** key.
4. Open `index.html`, search for `LOGIN SETTINGS` and fill in:
   ```js
   SUPABASE_URL:"https://xxxx.supabase.co",
   SUPABASE_ANON_KEY:"eyJ...",
   ADMIN_EMAILS:["your-email@example.com"]
   ```
   The anon key is meant to be public; the database rules in the SQL file keep each student's row private and only let emails in the `admins` table read everyone.
5. **Authentication → URL Configuration**: set **Site URL** to your live site (e.g. `https://your-site.vercel.app`) so confirmation and password-reset emails link back correctly.
6. Optional: **Authentication → Providers → Email → Confirm email**. On = students must click a link in their email before first sign-in (safer). Off = they get in straight away.
7. Sign up on the site with your admin email. "Admin dashboard" appears in your avatar menu.

## Set your batches (teacher)
Search `TEACHER SETTINGS` in `index.html`:
```js
const BATCHES=[
  {id:"oct-2026",name:"October 2026 batch",start:"2026-10-01"},
  {id:"nov-2026",name:"November 2026 batch",start:"2026-11-01"}
];
const JOIN_WINDOW_DAYS=14;
```
Students can join a batch until 14 days after its Day 1. Each batch also has its own link: `https://your-site.vercel.app/#nov-2026` (works even after the window).

## Deploy
Upload the whole folder (including `images/` and `course/`) to Vercel, Netlify or GitHub Pages. The `course` folder has only 42 files, so it fits in one GitHub website upload (limit: 100 files at a time). The `images` folder has about 400 files: upload it with Git, or in batches of under 100 through the website, keeping the folder structure.

## Credits
Lessons, summaries and images: **AI from Zero to Hero** (https://github.com/abhi4972/AI-From-Zero-to-Hero), CC BY 4.0; some figures are adapted there from MIT-licensed work, see `images/THIRD_PARTY_NOTICES.md`. Figures were converted to WebP and resized (max 1400 px). Fine-tuning resources: Unsloth (https://github.com/unslothai/unsloth).
