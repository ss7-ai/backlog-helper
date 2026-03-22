# ⚡ ScrumFlow PM Workspace

AI-powered Scrum backlog management system with Google Sheets integration, built for Product Managers.

---

## ✨ Features

| Tab | What it does |
|---|---|
| **⬛ Board** | Drag-and-drop Kanban board for the active sprint |
| **📋 Backlog** | Full backlog table with epic/priority filters |
| **📈 Charts** | Velocity, burndown, cumulative flow & roadmap projection |
| **✨ AI Assist** | Generate stories, refine items, and groom epics with Claude |
| **📊 Sheets** | CSV export + Google Apps Script for live 2-way sync |

---

## 🚀 Quick Start (Local)

```bash
# 1. Clone / unzip this project
# 2. Install dependencies
npm install

# 3. Start dev server (opens at http://localhost:3000)
npm run dev

# 4. Build for production
npm run build
```

---

## 🌐 Deploy to Vercel (Recommended — Free)

### Option A: CLI (fastest)
```bash
npm install -g vercel
vercel login
vercel --prod
```
Your app will be live at `https://scrumflow-xxx.vercel.app` in ~60 seconds.

### Option B: GitHub + Vercel dashboard
1. Push this folder to a GitHub repo
2. Go to [vercel.com](https://vercel.com) → **New Project**
3. Import your repo → Vercel auto-detects Vite
4. Click **Deploy** — done!

---

## 🌐 Deploy to Netlify (Alternative — Free)

### Option A: Drag & Drop
```bash
npm run build
```
Then drag the `/dist` folder to [app.netlify.com/drop](https://app.netlify.com/drop).

### Option B: CLI
```bash
npm install -g netlify-cli
netlify login
netlify deploy --prod --dir=dist
```

### Option C: GitHub integration
1. Push to GitHub
2. [app.netlify.com](https://app.netlify.com) → **Add new site** → **Import from Git**
3. Build command: `npm run build` | Publish dir: `dist`

---

## 🌐 Deploy to GitHub Pages

```bash
npm install --save-dev gh-pages
```

Add to `package.json` scripts:
```json
"deploy": "npm run build && gh-pages -d dist"
```

Then:
```bash
npm run deploy
```

---

## 📊 Google Sheets Live Sync

### Step 1 — Export & Import
- Go to **📊 Sheets → Export** tab → Download CSV
- In Google Sheets: **File → Import → Upload** → select the CSV

### Step 2 — Add Apps Script
- In your Sheet: **Extensions → Apps Script**
- Copy the full script from the **📜 Apps Script** tab in the app
- Paste it in, **Save** (Ctrl+S)

### Step 3 — Deploy as Web App
- **Deploy → New deployment → Web App**
- Execute as: **Me**
- Who has access: **Anyone**
- Click **Deploy** → copy the Web App URL

### Step 4 — Link in ScrumFlow
- Go to **📊 Sheets → Link Sheet**
- Paste your Google Sheet URL

Every time a story status changes in ScrumFlow, it will POST to your Apps Script endpoint and update the sheet row in real time.

---

## 🔧 Environment Variables

The app uses the Anthropic API via the claude.ai built-in proxy (no key needed when running inside claude.ai artifacts). For standalone deployment, you need to proxy API calls server-side.

### Standalone API Setup (Vercel Edge Function)

Create `/api/claude.js`:
```js
export default async function handler(req, res) {
  const response = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': process.env.ANTHROPIC_API_KEY,
      'anthropic-version': '2023-06-01',
    },
    body: JSON.stringify(req.body),
  });
  const data = await response.json();
  res.json(data);
}
```

Update the fetch URL in `src/App.jsx`:
```js
// Change this line:
const res = await fetch("https://api.anthropic.com/v1/messages", { ... })
// To:
const res = await fetch("/api/claude", { ... })
```

Add your key to Vercel:
```bash
vercel env add ANTHROPIC_API_KEY
```

---

## 🏗️ Tech Stack

- **React 18** — UI framework
- **Vite 5** — Build tool & dev server
- **Recharts** — Charts (velocity, burndown, cumulative flow)
- **Claude API** — AI story generation & grooming
- **Google Apps Script** — Sheets sync backend
- **Vanilla CSS-in-JS** — Zero stylesheet dependencies

---

## 📁 Project Structure

```
scrumflow/
├── index.html          # Entry HTML
├── vite.config.js      # Vite configuration
├── vercel.json         # Vercel deployment config
├── netlify.toml        # Netlify deployment config
├── package.json
└── src/
    ├── main.jsx        # React root mount
    └── App.jsx         # Full application (single-file)
```

---

## 📝 License

MIT — free to use, modify, and deploy.
