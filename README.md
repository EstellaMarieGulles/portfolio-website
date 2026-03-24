# Estella Marie Gulles — Portfolio

Personal portfolio website for Estella Marie Gulles, Indie Dev & Creative Editor.

## 🚀 Deploying to GitHub Pages

### Step 1 — Create a GitHub Repo
1. Go to [github.com](https://github.com) and sign in
2. Click **New repository**
3. Name it exactly: `yourusername.github.io` (replace `yourusername` with your actual GitHub username)
4. Set it to **Public**
5. Click **Create repository**

### Step 2 — Upload Files
**Option A — GitHub web interface (easiest):**
1. Open your new repo
2. Click **Add file → Upload files**
3. Drag in the entire `portfolio/` folder contents (index.html, css/, js/ folders)
4. Click **Commit changes**

**Option B — Git CLI:**
```bash
cd portfolio
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/yourusername/yourusername.github.io.git
git push -u origin main
```

### Step 3 — Enable GitHub Pages
1. Go to your repo → **Settings → Pages**
2. Under **Source**, select **Deploy from a branch**
3. Choose **main** branch, **/ (root)** folder
4. Click **Save**

### Step 4 — Your site is live! 🎉
Visit: `https://yourusername.github.io`

(May take 1–2 minutes to go live after first deploy)

---

## ✏️ Customizing

### Update your email
In `index.html`, search for `your.email@example.com` and replace with your actual email (×2 — one in the link, one in the mailto).

### Add your software/tools for video editing
In the Skills section of `index.html`, add your specific tools (Premiere Pro, DaVinci Resolve, Photoshop, etc.) to the skill tags.

### Add real project screenshots
Replace the `.project-thumb` divs with actual `<img>` tags once you have screenshots ready.

### Update the tagline / bio
All your personal copy is in `index.html` — search for the sections marked with comments.

---

## 📁 File Structure
```
portfolio/
├── index.html       ← Main page (all sections)
├── css/
│   └── style.css    ← All styles + light/dark theme
├── js/
│   └── main.js      ← Theme toggle, nav, animations
└── README.md
```

---

Built with plain HTML, CSS, and vanilla JS — no frameworks, no build tools, no dependencies.
Fonts loaded from Google Fonts (Cormorant Garamond + DM Sans).
