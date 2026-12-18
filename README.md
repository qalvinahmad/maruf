<div align="center">
  <img src="assets/icon.png" alt="Ma'ruf logo" width="200" />
  <h1>Ma'ruf (Al Makruf)</h1>
  <p><b>Learn the hijaiyah letters and their makhraj — with audio, practice, daily challenges and a leaderboard.</b></p>
  <p>
    <img src="https://img.shields.io/badge/Next.js-15-black?logo=next.js" alt="Next.js 15" />
    <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" alt="React 18" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/Supabase-Auth_%26_DB-3ECF8E?logo=supabase&logoColor=white" alt="Supabase" />
    <img src="https://img.shields.io/badge/Platform-Web-6E56CF" alt="Web" />
  </p>
  <p><a href="https://maruf-one.vercel.app"><b>Live demo</b></a> ·
     <a href="https://drive.google.com/file/d/1PkOKl6WC6StcWoDM3tEmyRKTHxErUV-P/view">Promo video</a> ·
     <a href="https://drive.google.com/drive/folders/1Eb_RoXw0-9Ctyyyv5e5QtVn1jCKIz5AC">Showcase folder</a></p>
</div>

> 🇮🇩 **Ringkasan:** Ma'ruf adalah platform web untuk belajar 28 huruf hijaiyah beserta makhrajnya. Setiap huruf punya rekaman pengucapan, penjelasan makhraj dan video latihan, ditambah kuis, perekam pengucapan, tantangan harian, poin & toko, papan peringkat, serta dasbor guru dan admin.

<p align="center"><img src="assets/promo.gif" alt="Ma'ruf promo" width="760" /></p>

## Preview

| | | |
|:-:|:-:|:-:|
| <img src="assets/preview-1.png" width="260" alt="Sign in" /><br>Sign in | <img src="assets/preview-2.png" width="260" alt="Learn hijaiyah" /><br>Learn hijaiyah | <img src="assets/preview-3.png" width="260" alt="Daily challenge" /><br>Daily challenge |
| <img src="assets/preview-4.png" width="260" alt="Comprehensive test" /><br>Comprehensive test | <img src="assets/preview-5.png" width="260" alt="Leaderboard" /><br>Leaderboard | <img src="assets/preview-6.png" width="260" alt="Shop & items" /><br>Shop & items |

## About

Ma'ruf helps beginners recognise and pronounce the 28 Arabic letters correctly. Instead of reading
a static chart, learners listen to each letter, study where it is articulated (makhraj), record
their own pronunciation and test themselves. Points, streaks, a shop and a leaderboard keep them
coming back, while teachers and admins follow progress from their own dashboards.

## Features

- **Hijaiyah letter library** — all 28 letters with pronunciation audio, makhraj notes, practice videos, favourites and progress.
- **Pronunciation practice** — record yourself with the microphone and compare with the reference.
- **Quizzes & comprehensive test** — multiple-choice questions on letter shapes and sounds.
- **Daily challenge** — a new task every day, with streaks and energy.
- **Gamification** — points, levels, a shop with avatars and borders, flash sales and an inventory.
- **Leaderboard** — rank by XP or streak.
- **Accounts** — email/password and Google sign-in, password reset by e-mail.
- **Teacher and admin dashboards** — manage content and follow learner progress.
- **Responsive** — works on phones and desktops.

## Tech stack

| Area | Technology |
|---|---|
| Framework | Next.js 15, React 18 |
| Styling & motion | Tailwind CSS, Framer Motion |
| Auth & database | Supabase (Auth, Postgres) |
| Audio | Web Audio API, MediaRecorder |
| Quality | ESLint 9, TypeScript type check, Node test runner, Lighthouse (Accessibility 100, SEO 100) |
| Hosting | Vercel |

## Architecture

- **Web app** — server-rendered pages for learning, practice, challenges, shop and dashboards.
- **API layer** — routes that change points, energy, inventory or streaks require a signed-in user; admin routes require an active admin.
- **Supabase** — authentication and all learner data (progress, points, inventory, leaderboard).
- **Security headers** — a strict Content-Security-Policy and standard hardening headers.

## Screenshots

| | | | |
|:-:|:-:|:-:|:-:|
| <img src="assets/screenshots/03-dashboard-mobile.png" width="190" alt="Dashboard (mobile)" /><br>Dashboard | <img src="assets/screenshots/06-pronunciation-practice-mobile.png" width="190" alt="Pronunciation practice (mobile)" /><br>Pronunciation practice | <img src="assets/screenshots/09-leaderboard-mobile.png" width="190" alt="Leaderboard (mobile)" /><br>Leaderboard | <img src="assets/screenshots/10-shop-mobile.png" width="190" alt="Shop (mobile)" /><br>Shop |

All screenshots use a demo account with fictional data.

More images and the promo video: [Google Drive showcase folder](https://drive.google.com/drive/folders/1Eb_RoXw0-9Ctyyyv5e5QtVn1jCKIz5AC).

## Demo

- Web: https://maruf-one.vercel.app
- Video: https://drive.google.com/file/d/1PkOKl6WC6StcWoDM3tEmyRKTHxErUV-P/view

## Source code

The source code lives in a private repository. This repository is a public showcase.
Access to the code can be given on request.

<p align="center"><img src="assets/source/private-repo.png" alt="Private repository on GitHub" width="760" /></p>

## Contact

Alvin Ahmad · GitHub [@qalvinahmad](https://github.com/qalvinahmad)

## License

© 2026 Alvin Ahmad. Shared for portfolio viewing only; no licence is granted to copy or reuse the app, its content or its assets.
