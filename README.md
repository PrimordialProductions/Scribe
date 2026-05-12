# 🪶 Scribe — Your Personal Story Thinking Partner

A literary AI companion that discusses, debates, and remembers your story universe. Powered by Claude.

---

## 🚀 DEPLOY TO VERCEL (5 minutes, free forever)

### Step 1: Get an Anthropic API key
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign up / log in
3. Settings → API Keys → **Create Key**
4. Copy the key (starts with `sk-ant-...`)
5. Add **$5 credit** under Billing (lasts months for personal use)

### Step 2: Push this folder to GitHub
**Easiest way on phone:**
1. Go to [github.com/new](https://github.com/new)
2. Create a new **public** repo called `scribe`
3. Tap **"uploading an existing file"** at the bottom
4. Upload every file from this folder (just drag the unzipped folder in)
5. Commit

**OR using terminal:**
```bash
cd scribe-deploy
git init
git add .
git commit -m "Initial Scribe app"
git remote add origin https://github.com/YOUR_USERNAME/scribe.git
git push -u origin main
```

### Step 3: Deploy on Vercel
1. Go to [vercel.com/new](https://vercel.com/new)
2. Sign in with GitHub
3. **Import** your `scribe` repo
4. Before deploying, expand **"Environment Variables"** and add:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** your `sk-ant-...` key
5. Click **Deploy** (takes ~30 seconds)

### Step 4: Add to your phone's home screen
1. Open your Vercel URL on your phone (e.g. `scribe-xyz.vercel.app`)
2. **iPhone (Safari):** Share button → "Add to Home Screen"
3. **Android (Chrome):** Three dots menu → "Add to Home screen"
4. Done — Scribe lives on your home screen like a real app 🎯

---

## 🛠 Local development (optional)

```bash
npm install
cp .env.example .env       # add your key
npm run dev
```

Open `http://localhost:5173`. The `/api/claude` proxy won't work in plain Vite — use `vercel dev` if you want full local testing:

```bash
npm i -g vercel
vercel dev
```

---

## 📦 What's inside

| File | Purpose |
|---|---|
| `src/App.jsx` | The full app (4 screens + camera + voice) |
| `api/claude.js` | Vercel serverless function — Claude API proxy |
| `public/manifest.json` | PWA install config |
| `public/icon-*.png` | Home-screen icons |

---

## ✨ Features

- 🧠 Claude Sonnet 4 brain that pushes back, never just agrees
- 💾 Persistent memory in your browser's localStorage
- 📸 Camera vision (native camera on mobile, gallery picker, live preview)
- 🎙️ Voice input via Web Speech API
- 📖 Auto-built story bible (characters, places, plot threads)
- 🎨 Literary noir aesthetic — Cormorant Garamond, ink + amber

---

## 🔒 Privacy

- Your API key lives on Vercel's server, never sent to your browser
- All your stories stay in your browser's localStorage — never leave your device
- Clear data anytime in Profile → "Erase everything"

---

## 🐛 Troubleshooting

**"API error" in chat:**
- Check `ANTHROPIC_API_KEY` is set in Vercel → Project → Settings → Environment Variables
- After adding the key, redeploy: Deployments → latest → ⋯ → Redeploy

**Camera doesn't open:**
- Make sure you're on **HTTPS** (Vercel does this automatically)
- Use the "Open Camera" button (it triggers native camera reliably)

**App feels slow:**
- First request after deploy can be slow (cold start). Subsequent ones are fast.

---

## 🪶 Built with care

Made for storytellers who want a thinking partner, not a generator.
