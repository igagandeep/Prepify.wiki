# Privacy & Data

## The short version

**Your data never leaves your machine.**

Prepify stores everything in a local SQLite database on your computer. There are no servers receiving your job applications, no analytics tracking your usage, and no third-party services involved when running locally.

---

## What Prepify stores

When running locally, Prepify stores:

- Your name (entered at first launch)
- Job applications you add (company, role, status, notes, date)

This data is stored in `backend/prepify.db` on your local machine.

---

## What Prepify does NOT do

- No user accounts or cloud sync
- No analytics or usage tracking
- No ads
- No data sold or shared with third parties
- No cookies (when running locally)

---

## Demo mode (hosted version)

The hosted demo at [prepify.vercel.app](https://prepify.vercel.app) runs on shared infrastructure (Vercel + Render). Applications added in demo mode are stored temporarily and reset daily. Do not enter sensitive personal information in the demo.

---

## Chrome Extension

The Chrome extension communicates only with your **local** Prepify backend (`http://localhost:5000`). It does not send data to any external server. It reads job listing details from the current page and forwards them to your local instance only.

---

## Open source guarantee

Because Prepify is fully open source, you can inspect every line of code that handles your data:
[github.com/igagandeep/Prepify](https://github.com/igagandeep/Prepify)
