# 📋 Prepify Wiki

> **Your free, open-source career tracking platform — runs entirely on your machine.**

---

## Table of Contents

- [What is Prepify?](#what-is-prepify)
- [Why We Built This](#why-we-built-this)
- [Features](#features)
- [Running Prepify Locally](#running-prepify-locally)
  - [Option 1 — Easy Way (setup.bat)](#option-1--easy-way-non-technical-users)
  - [Option 2 — Developer Setup (Clone & Run)](#option-2--developer-setup)
- [Try the Demo](#try-the-demo)
- [Using the App](#using-the-app)
- [Privacy & Data Security](#privacy--data-security)
- [Open Source & Contributing](#open-source--contributing)
- [Roadmap](#roadmap)

---

## What is Prepify?

Prepify is a **free, open-source career platform** built to make job searching less stressful and more organized. It runs entirely on your local machine — meaning your data never leaves your computer, there are no subscriptions, and there are zero hidden costs.

Built for job seekers who are tired of paying for tools that should be free, Prepify puts you in full control of your job hunt.

> 💡 **Everything runs on your machine.** Your data is yours — we don't collect it, we don't sell it, and we don't even see it.

---

## Why We Built This

Job seekers already face enough pressure — interviews, rejections, follow-ups, resume tweaking. They shouldn't have to pay just to stay organized.

Prepify follows a **free-by-default model**:

- ✅ Job tracking is completely **free** — no limits, no paywalls
- ✅ AI features (mock interviews, resume analysis) work at **zero to minimal cost** depending on usage
- ✅ **No ads**, no analytics, no data collection
- ✅ **Open source** — anyone can contribute, improve, or customize it

> 🤝 This is a community-first project. If you find it useful, contribute back — code, ideas, bug reports, or docs are all welcome.

---

## Features

| Feature | Status | Cost | Notes |
|---|---|---|---|
| Job Application Tracker | ✅ Available | Free | Unlimited tracking |
| Resume Analyzer | 🔧 In Development | Free / Minimal | AI-powered |
| Chrome Extension | 🔧 In Development | Free | Auto job scraping |
| Mock Interview with AI | 🔧 In Development | 0 – minimal | AI-powered |
| Native Desktop App | 🗓 Future Scope | Free | Planned |

---

## Running Prepify Locally

There are two ways to get Prepify running. Choose the one that fits your comfort level.

---

### Option 1 — Easy Way (Non-Technical Users)

You don't need to know anything about coding. All you need to do is **download and double-click a single file**.

#### What is `setup.bat`?

A `.bat` file (short for "batch file") is a simple Windows script that runs a series of commands automatically — just like a traditional installer. When you double-click it, it sets everything up for you in the background.

> Think of it like an installation wizard — except it's a single file and there's no lengthy process to sit through.

#### Steps

1. Download the `setup.bat` file from the [Releases page](#)
2. Double-click `setup.bat` to run it
3. Wait for setup to complete — it installs everything the app needs automatically
4. A **Prepify shortcut** will appear on your Desktop
5. Double-click the Desktop icon anytime to launch the app

> ✅ **That's it!** No terminal, no coding, no configuration. Just click and go.

---

### Option 2 — Developer Setup

If you're a developer or comfortable in a terminal, you can clone the project and run it from source.

#### Requirements

- [Node.js](https://nodejs.org) installed
- [Git](https://git-scm.com) installed

#### Steps

**1. Clone the repository**
```bash
git clone https://github.com/your-org/prepify.git
cd prepify
```

**2. Install frontend dependencies**
```bash
cd frontend
npm install
```

**3. Install backend dependencies**
```bash
cd ../backend
npm install
```

**4. Start the application**
```bash
npm run dev
```

**5. Open your browser**
```
http://localhost:3000
```

> 🔧 For environment variables and advanced configuration, see the [README](../README.md).

---

## Try the Demo

Not ready to install yet? No problem. Prepify has a **built-in demo mode** so you can see it in action before committing to a full setup.

### How to Access

1. Visit the [Prepify project page](#)
2. Click the **"Try Demo"** button
3. Explore the app with pre-loaded sample data

> ⚠️ The demo shows a **limited set of features**. It's a great way to get a feel for the interface and job tracking workflow — but for the full experience, run it locally.

---

## Using the App

### Tracking a Job Application

The core of Prepify is the job tracker. Manually add any job you've applied to — or are planning to apply to — and keep all details in one place.

**To add a job application:**

1. Click **"Add Application"** from the dashboard
2. Enter the job title, company name, and any relevant details
3. Set the current status (e.g. Applied, Interview Scheduled, Offer Received, Rejected)
4. Save — it's now tracked in your local database

**Managing your applications:**

- Update the status as things progress
- Add notes, interview dates, and contact info
- Filter and search by status or company name

> 🗄 All data is stored in a **SQLite database on your own machine**. Nothing is sent to any server.

---

### Upcoming Features

#### 🔌 Chrome Extension — Auto Job Scraping

Instead of manually entering job details, the Chrome Extension will let you **scrape job descriptions directly from job boards** with a single click. It automatically pulls the job title, company, description, and requirements into Prepify.

#### 📄 Resume Analyzer

Upload your resume and a job description, and Prepify's AI will **analyze how well they match**. It highlights gaps, suggests improvements, and helps you tailor your resume for each application — at zero to minimal cost.

#### 🎤 Mock Interview with AI

Practice for interviews using **AI-powered mock sessions**. The feature will ask you role-relevant questions, evaluate your answers, and give feedback — helping you walk into interviews more prepared and confident.

---

## Privacy & Data Security

One of Prepify's core principles is that **your data belongs to you — period**.

- 🔒 All data is stored locally in a **SQLite database** on your machine
- 🔒 No internet connection required for core job tracking features
- 🔒 We do **not** collect analytics, usage data, or any personal information
- 🔒 We have **no servers** that receive your data
- 🔒 No account creation required

> **Prepify has no backend servers collecting your information.** It's as private as a spreadsheet on your desktop — but much more powerful.

---

## Open Source & Contributing

Prepify is fully open source. The code is available for anyone to inspect, use, fork, or improve.

### How to Contribute

- 🐛 **Report bugs** via [GitHub Issues](../../issues)
- 💡 **Suggest features** or improvements
- 🔀 **Submit a Pull Request** with code changes
- 📝 **Improve documentation** or this wiki
- 📣 **Share Prepify** with job seekers who could benefit

> 🌍 You don't need to be a developer to contribute. Sharing feedback, reporting a bug, or spreading the word all help the project grow.

---

## Roadmap

### ✅ Currently Available
- Manual job application tracking
- Local SQLite storage
- Status management and notes

### 🔧 In Development
- Resume analyzer with AI
- Chrome extension for job scraping
- Mock interview with AI

### 🗓 Future Scope
- Native desktop application (packaged installer)
- Export to CSV / PDF
- Interview scheduling and calendar integration

---

<div align="center">

Made with ❤️ for job seekers everywhere &nbsp;|&nbsp; Free forever &nbsp;|&nbsp; Open Source

</div>