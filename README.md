# Quoto Website

Beautiful, responsive landing page for Quoto - the macOS menu bar app for monitoring z.ai API usage.

## 📂 Structure

```
quoto-site/
├── public/
│   ├── index.html          # Main landing page
│   ├── styles.css          # Global styles and animations
│   ├── app.js             # Interactive functionality (FAQ, scroll effects)
│   └── images/            # (Add your screenshots here later)
└── README.md
```

## 🎨 Features

- **Beautiful Dark Design** - Matches Quoto app aesthetic
- **Fully Responsive** - Works on desktop, tablet, and mobile
- **Smooth Animations** - Scroll reveals, hover effects, and transitions
- **Interactive FAQ** - Accordion-style expand/collapse
- **Hero Section** - App preview mockup with animated menu bar
- **Features Grid** - 6 feature cards with icons
- **Screenshots Section** - Grid layout for app screenshots
- **Download CTA** - Clear call-to-action buttons
- **Professional Footer** - Navigation links and copyright

## 🚀 Deployment

### Option 1: GitHub Pages (Free)

1. **Create GitHub Repository:**
   ```bash
   cd ~/Desktop
   mkdir quoto-site-repo
   cd quoto-site-repo
   cp -r ../quoto-site/* .
   git init
   git add .
   git commit -m "Initial commit: Quoto landing page"
   ```

2. **Push to GitHub:**
   ```bash
   # Create repository on GitHub.com first
   git remote add origin https://github.com/your-username/quoto-site.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages:**
   - Go to repo settings → Pages
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Click **Save**
   - Wait 1-2 minutes for deployment
   - Access at: `https://your-username.github.io/quoto-site/`

### Option 2: Vercel (Faster, Free)

1. **Push to GitHub** (same as above)

2. **Deploy to Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Click "Add New Project"
   - Import from GitHub: `quoto-site-repo`
   - Click **Deploy**
   - Access at: `https://quoto.vercel.app`

3. **Custom Domain** (Optional):
   - Add your custom domain in Vercel project settings
   - Update DNS at your domain registrar

## 📸 Adding Screenshots

Replace the placeholder screenshot sections with real screenshots:

1. Take screenshots of your app (Cmd+Shift+4)
2. Save to: `quoto-site/public/images/`
3. Update `index.html` lines 323-336:

Replace:
```html
<div class="screenshot-placeholder screenshot-hero"></div>
<p>Main View</p>
```

With:
```html
<div class="screenshot-image">
    <img src="images/screenshot-1.png" alt="Quoto main view">
</div>
<p>Main View</p>
```

## 🎯 Customization

### Update App Name
Replace all "Quoto" with your app name in:
- `index.html`
- `styles.css` (logo text)
- `README.md`

### Update Colors
Edit `styles.css` variables:
```css
:root {
    --primary: #007AFF;      /* Main blue */
    --bg-dark: #0D1117;    /* Background */
    --bg-card: #1A1F2E;    /* Card backgrounds */
    /* ... more colors ... */
}
```

### Update Features
Edit `index.html` features section (lines 178-241)

## 📱 Preview Locally

Using Python's built-in HTTP server:

```bash
cd /Users/olimebberson/Desktop/quoto-site/public
python3 -m http.server 8000
```

Then open: `http://localhost:8000`

Or use VS Code Live Server extension.

## ✅ Pre-Launch Checklist

- [ ] Updated app name throughout
- [ ] Added real screenshots
- [ ] Updated colors to match app
- [ ] Test on multiple devices (desktop, tablet, mobile)
- [ ] Test in Safari, Chrome, Firefox
- [ ] Verified all links work
- [ ] Checked SEO meta tags
- [ ] Added privacy policy link
- [ ] Added contact/support email

## 📊 Performance

- **HTML Size:** ~12KB (very small!)
- **CSS Size:** ~8KB
- **JS Size:** ~1KB
- **Total:** ~21KB (loads instantly)

## 🎓 License

Free to use for your Quoto app. Modify as needed.

---

**Built with ❤️ for Quoto**
