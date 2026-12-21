# JHGS Clubs 🏫

A web app for John Hampden Grammar School (JHGS) students and staff to browse the weekly extracurricular timetable, see what's on today, and keep track of clubs without digging through PDF booklets or corridor noticeboards. This site is not affiliated with JHGS in any way.

---

## Features ✨

### Timetable & Discovery
* **Weekly Timetable:** Full Monday–Friday schedule showing club names, rooms, and times.
* **Today View:** Quick filter for everything running on the current day.
* **Trending:** Highlights popular clubs across the school.
* **Category Filters:** Filter clubs by *STEM & Computing*, *Societies & Debate*, *Arts & Music*, *Sports & Squads*, and *Wellbeing & Games* (plus an *All categories* view).
* **Year-Group Filtering:** Toggle between **Show all years** and **Hide other years** so you only see clubs open to your year group.
* **Free Slots:** Helps you spot gaps in your week where you aren't currently signed up for anything.

### Personal Tracking, Exports & Customisation
* **My Clubs:** Register for the clubs you attend and keep a live count of your weekly schedule.
* **Calendar Export (`.ics`):** Download any club session as an `.ics` file to import straight into Google Calendar, Apple Calendar, or Outlook.
* **PNG Timetable Export:** Export your schedule as a clean PNG image so you can save it to your camera roll or set it as your lockscreen/wallpaper.
* **Themes:** Customise the look of the app with selectable UI themes in **Settings** that you can share with friends.

### Social & Profiles
* **People Going:** Live headcount showing how many students are attending each club.
* **Starred Friends (`★`) & Friends Going:** Star your mates in **Profiles** and see at a glance which starred friends are going to a club before you turn up.

### Community Updates & Moderation
* **Crowdsourced Suggestions:** Signed-in users can submit updates straight from the app under four categories:
  1. *Suggest a Google Classroom code*
  2. *Suggest a new club*
  3. *Report a room or time change*
  4. *Report a cancellation*
* **Staff Badge & Admin Panel:** Dedicated **Staff** indicator and an **Admin** queue (with a live pending counter) to review incoming club suggestions, room changes, and cancellation reports before they go live.

---
## There are a *bunch* of more features that haven't been covered; check out the app!

## Tech Stack 🛠️

* **Frontend:** Static HTML/CSS/JavaScript hosted on GitHub Pages
* **Backend, Auth & Database:** Supabase (PostgreSQL + Supabase Auth)

---

## Authentication & Data Security (Supabase) 🔒

Because this is built for a school community, accounts and data are locked down through Supabase:

* **JHGS Google Sign-In Only:** Authentication runs through Supabase Auth with Google OAuth restricted to school accounts (`@jhgs.bucks.sch.uk`), keeping external accounts out.
* **No Passwords Stored:** Login is handled entirely by Google OAuth—the app never sees, handles, or stores student or staff passwords.
* **Row-Level Security (RLS):** Database tables in Supabase are protected with PostgreSQL Row-Level Security policies so users can only read allowed timetable/profile data and modify their own club memberships, starred friends, or submissions.
* **Moderated Changes:** User-submitted room changes, Classroom codes, new clubs, and cancellations go into a review queue for the **Admin** panel rather than overwriting the live timetable immediately.
* **Encrypted Transport:** All traffic between GitHub Pages, the domain and Supabase runs over HTTPS/TLS.

---

## Privacy

A **Privacy Policy** is linked directly from both the login screen and app footer, covering what basic profile data from Google sign-in is stored and how attendance/friend visibility works.
