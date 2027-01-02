# JHGS Clubs 🏫

A web app for John Hampden Grammar School (JHGS) students and staff to browse the weekly extracurricular timetable, see what's on today, and keep track of clubs without digging through PDF booklets or corridor noticeboards. This site is not affiliated with JHGS in any way.

**[Open the app](https://dacoolkid325.cloud-ip.cc/)** &bull; [Privacy Policy](https://dacoolkid325.cloud-ip.cc/privacy.html)

![The weekly timetable](docs/timetable.png)

*All screenshots use made-up people and clubs.*

---

## Features ✨

### Timetable & Discovery
* **Weekly Timetable:** Full Monday to Friday schedule showing club names, rooms and times.
* **Today View:** Everything running on the current day.
* **Trending and Suggested:** See popular clubs, and suggest or vote on new ones.
* **Search and Category Filters:** Search by club, room or code, or filter by category.
* **Year-Group Filtering:** Only see clubs open to your year, or show them all.
* **Free Slots:** Spot the gaps in your week.
* **Choose Your Home Page:** Pick which page opens first.
* **School Holidays:** A banner shows the break and when clubs are back.

### Your Clubs
* **My Clubs:** Join the clubs you go to and keep track of your week.
* **Google Calendar and `.ics`:** Add your clubs to your calendar, or download them for another calendar app.
* **Changes and Clashes:** If a club moves you stay signed up, your calendar can be updated, and you are told about overlaps next time you open the app.
* **Reminders:** A notification 10 minutes before a club, while the app is open.
* **PNG Export:** Save the full timetable or your own as a picture.
* **Offline:** Your saved clubs still show without a connection.
* **Install It:** Add it to your home screen like an app.

### Make It Yours 🎨

![Theme settings](docs/settings.png)

* **Themes:** Light, dark, space black or your own colours, with an accent colour.
* **Backgrounds:** Plain, gradient or a picture (upload one or paste a link).
* **Fonts:** Search Google Fonts, import your own font file, or use one installed on your device.
* **Save and Share:** Name your themes and setting presets, send them to someone in the app, or share a code. Changes save as you go, with undo.

![Choosing a font](docs/fonts.png)

### Theme Helper ✨

Describe a look, such as "dark ocean with a gold accent", then try it, save it or send it.

![The theme helper](docs/theme-helper.png)

The built-in helper runs on your device and sends nothing anywhere. An optional ChatGPT mode is switched on person by person, for Year 9 and above and staff, with a parent or carer's permission for under 18s.

### Guest View 👀

Parents and visitors can see when and where clubs run without signing in. Guests cannot see who is going or any join codes.

![The guest view](docs/guest.png)

### Social & Profiles
* **People Going:** See how many people are going to each club.
* **Starred Friends (`★`) and Friends Going:** Star friends in **Profiles** and see who is going before you turn up.

### Community Updates & Moderation
* **Suggestions:** Signed-in users can send in:
  1. A Google Classroom code
  2. A new club
  3. A room or time change
  4. A cancellation
* **Staff Badge and Admin Panel:** Staff are marked, and admins review submissions before they go live.

---

## Tech Stack

* **Frontend:** Static HTML, CSS and JavaScript hosted on GitHub Pages
* **Backend:** Supabase (PostgreSQL, Auth, Storage and Edge Functions)
* **Services:** Google sign-in, Google Calendar and Google Fonts, plus OpenAI for the optional ChatGPT mode

---

## Sign-In & Data Security 🔒

![The sign-in screen](docs/sign-in.png)

* **School Google Sign-In:** Accounts are limited to `@jhgs.bucks.sch.uk`.
* **No Passwords Stored:** Google handles sign-in, so the app never sees your password.
* **Row-Level Security:** Database rules limit what each person can read and change.
* **Moderated Changes:** Submissions go to a review queue instead of changing the timetable straight away.
* **Server-Side Keys:** API keys for ChatGPT and font search stay on the server.
* **Encrypted Connections:** Traffic uses HTTPS.

---

## Privacy

The [Privacy Policy](https://dacoolkid325.cloud-ip.cc/privacy.html) is linked from the sign-in screen and the app. It explains what is stored, who can see it and which services are used.
