# Installation

---

## Option 1 — Quick Setup (Windows)

The easiest way to get started. No terminal needed.

### Before you begin, make sure you have installed:
- [Node.js](https://nodejs.org/) v18 or higher
- [Git](https://git-scm.com/downloads)

### Steps

1. Visit the [Prepify home page](https://prepify-rho.vercel.app/)
2. Click **"Download for Windows"** — this downloads `setup.bat`
3. Double-click `setup.bat` to run it
4. The script automatically clones the repo, installs all dependencies, and sets everything up
5. A **Prepify** shortcut is created on your Desktop
6. Double-click the **Prepify** desktop icon anytime to launch the app

The app will open in your browser at `http://localhost:3000`.

> If Windows shows a security warning, click **"More info" → "Run anyway"**. The script only clones the Prepify repo and installs Node.js dependencies.

---

## Option 2 — Manual Setup (All platforms)

For developers or non-Windows users.

### Prerequisites
- [Node.js](https://nodejs.org/) v18 or higher
- npm v9 or higher
- [Git](https://git-scm.com/downloads)

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/igagandeep/Prepify.git
cd Prepify
```

**2. Install dependencies**
```bash
npm install
```

**3. Set up the database**
```bash
cd backend
npm run db:push
cd ..
```

**4. Start the app**
```bash
npm run dev
```

**5. Open your browser at `http://localhost:3000`**

---

## Chrome Extension Setup

The Prepify Chrome extension lets you scrape job listings from LinkedIn and Indeed directly into your tracker. It is not yet published to the Chrome Web Store, but you can load it manually in Developer Mode.

### Steps

1. Download or clone the repository (if you haven't already)
2. Open Google Chrome and go to `chrome://extensions`
3. Enable **Developer mode** using the toggle in the top-right corner
4. Click **"Load unpacked"**
5. Navigate to the `chrome-extension/` folder inside the Prepify project and select it
6. The Prepify extension will now appear in your extensions list

### Using the extension

- Go to a job listing on **LinkedIn** or **Indeed**
- Click the Prepify extension icon in your Chrome toolbar
- Click **"Add to Tracker"** — the job details are sent to your local Prepify instance

> Make sure Prepify is running locally before using the extension — either via the Desktop shortcut or by running `npm run dev`.
