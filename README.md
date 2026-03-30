# 🍔 SMASH'D — Burger Shop Website

A fully responsive burger shop website built with pure HTML, CSS & JavaScript. No frameworks, no dependencies — ready to deploy on GitHub Pages in minutes.

## 📁 File Structure

```
smashd-burgers/
├── index.html   ← Main page
├── style.css    ← All styles
├── script.js    ← Interactivity
└── README.md    ← This file
```

## ✨ Features

- Fully responsive (mobile, tablet, desktop)
- Sticky navbar with scroll effect
- Animated hero section
- Live menu filter (All / Burgers / Sides / Drinks)
- Specials & deals section
- Customer reviews section
- Contact form with success message
- Scroll reveal animations
- Back-to-top button
- Mobile hamburger menu

## 🚀 Deploy on GitHub Pages

### Step 1 — Create a GitHub account
Go to [github.com](https://github.com) and sign up if you haven't already.

### Step 2 — Create a new repository
1. Click the **+** icon → **New repository**
2. Name it: `smashd-burgers` (or any name you like)
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload your files
1. On the repository page, click **Add file → Upload files**
2. Drag and drop these 3 files:
   - `index.html`
   - `style.css`
   - `script.js`
3. Click **Commit changes**

### Step 4 — Enable GitHub Pages
1. Go to your repository **Settings**
2. Scroll down to **Pages** in the left sidebar
3. Under **Source**, select **Deploy from a branch**
4. Set branch to **main** and folder to **/ (root)**
5. Click **Save**

### Step 5 — Your site is live!
After 1–2 minutes, your site will be live at:
```
https://YOUR-USERNAME.github.io/smashd-burgers/
```

## 🛠 Customisation

| What to change | Where |
|---|---|
| Shop name | `index.html` — search "SMASH'D" |
| Address / phone | `index.html` — contact section |
| Menu items & prices | `index.html` — menu section |
| Colors | `style.css` — `:root` variables at top |
| Hero background image | `style.css` — `.hero` background-image URL |

## 🎨 Color Variables (style.css)

```css
:root {
  --red:    #e63000;   /* Primary accent */
  --yellow: #ffc107;   /* Highlight */
  --ink:    #111111;   /* Dark background */
  --off-wh: #faf8f4;   /* Page background */
}
```

## 📱 Responsive Breakpoints

| Breakpoint | Layout |
|---|---|
| > 900px | Full desktop layout |
| 680–900px | Two-column → single column |
| < 680px | Mobile menu, stacked layout |

---

Built with ❤️ and 🍔
