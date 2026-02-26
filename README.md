# The Life Ministries — Official Website

**"Jesus is our Life" — Colossians 3:4 | John 14:6**

A Word and Spirit-based Catholic lay ministry with a global mandate to proclaim Jesus Christ as The Life.

---

## 🚀 How to Deploy on GitHub Pages (FREE) — Step by Step

### What You Need
- A **GitHub account** (free at https://github.com/signup)
- That's it! No coding knowledge required.

---

### Step 1: Create a GitHub Account (if you don't have one)
1. Go to **https://github.com/signup**
2. Enter your email, create a password, and choose a username
3. Verify your email address

### Step 2: Create a New Repository
1. Click the **+** button (top-right) → **New repository**
2. Name it: `thelifeministries` (or any name you prefer)
3. Make sure **Public** is selected
4. Check ✅ **"Add a README file"**
5. Click **Create repository**

### Step 3: Upload Your Website Files
1. In your new repository, click **"Add file"** → **"Upload files"**
2. Drag and drop BOTH of these:
   - The `index.html` file
   - The `assets` folder (which contains `logo.png`)
3. Scroll down and click **"Commit changes"**

### Step 4: Enable GitHub Pages
1. Go to your repository's **Settings** (tab at the top)
2. In the left sidebar, click **Pages**
3. Under "Source", select **"Deploy from a branch"**
4. Under "Branch", select **main** and **/ (root)**
5. Click **Save**

### Step 5: Your Website is Live! 🎉
After 1-2 minutes, your website will be live at:

```
https://YOUR-USERNAME.github.io/thelifeministries/
```

For example, if your GitHub username is `tlm-ministry`, your site will be at:
`https://tlm-ministry.github.io/thelifeministries/`

---

## ✏️ How to Update Content Later

### Update Text (like contact details, testimonials, etc.)
1. Go to your repository on GitHub
2. Click on `index.html`
3. Click the **pencil icon** (✏️) to edit
4. Find the text you want to change and update it
5. Click **"Commit changes"**
6. Your site updates automatically in 1-2 minutes!

### Add Photos to the Gallery
1. Click **"Add file"** → **"Upload files"**
2. Upload your images to the `assets` folder
3. Edit `index.html` to replace the "Photos coming soon" placeholders with:
   ```html
   <img src="assets/your-photo-name.jpg" alt="Description" style="width:100%;border-radius:4px;">
   ```

### Add Your Social Media Links
Find these placeholder links in the code and replace `#` with your actual URLs:
- `href="#"` next to Facebook → `href="https://facebook.com/yourpage"`
- `href="#"` next to YouTube → `href="https://youtube.com/yourchannel"`

---

## 📁 File Structure

```
thelifeministries-website/
├── index.html          ← Your entire website (single file)
├── assets/
│   └── logo.png        ← Your official TLM logo
└── README.md           ← This file (instructions)
```

---

## 🌐 Custom Domain (Optional)
If you want a custom domain like `www.thelifeministries.org`:
1. Buy a domain from **Namecheap**, **GoDaddy**, or **Google Domains** (~$10-12/year)
2. In your GitHub repository Settings → Pages → Custom domain
3. Enter your domain name
4. Configure your domain's DNS to point to GitHub Pages
   - Add a CNAME record: `YOUR-USERNAME.github.io`

---

## 💡 Need Help?
- GitHub Pages guide: https://pages.github.com/
- GitHub Docs: https://docs.github.com/en/pages

---

**Jesus is our Life. Life to you!**

*The Life Ministries (TLM) — A Catholic Lay Ministry*
