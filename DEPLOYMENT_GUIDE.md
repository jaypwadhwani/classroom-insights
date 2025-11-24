# 🚀 GitHub Pages Deployment Guide

## Step 1: Create GitHub Repository (2 minutes)

1. Go to https://github.com/new
2. Repository name: `classroom-insights`
3. Description: "AI-powered K-5 classroom analysis tool prototype"
4. Select: **Public**
5. ✅ Check "Add a README file"
6. Click **"Create repository"**

---

## Step 2: Download Your Files (1 minute)

You have 2 files to upload:
- `index.html` (your prototype)
- `README.md` (documentation)

Both are in `/mnt/user-data/outputs/classroom-insights-deploy/`

---

## Step 3: Upload Files to GitHub (2 minutes)

### Option A: Via GitHub Website (Easiest)

1. Go to your new repo: `https://github.com/YOUR-USERNAME/classroom-insights`
2. Click **"Add file"** → **"Upload files"**
3. Drag and drop:
   - `index.html`
   - `README.md` (replace the existing one)
4. Scroll down, add commit message: "Deploy Classroom Insights prototype"
5. Click **"Commit changes"**

### Option B: Via Terminal (If you prefer)

```bash
# Clone your repo
git clone https://github.com/YOUR-USERNAME/classroom-insights.git
cd classroom-insights

# Copy files into the repo folder
# (Move index.html and README.md here)

# Add, commit, push
git add .
git commit -m "Deploy Classroom Insights prototype"
git push origin main
```

---

## Step 4: Enable GitHub Pages (1 minute)

1. Go to your repo settings: `https://github.com/YOUR-USERNAME/classroom-insights/settings`
2. In the left sidebar, click **"Pages"**
3. Under "Source":
   - Select branch: **main**
   - Select folder: **/ (root)**
4. Click **"Save"**
5. Wait ~1 minute for deployment

---

## Step 5: Get Your Live URL! 🎉

Your site will be live at:
```
https://YOUR-USERNAME.github.io/classroom-insights/
```

GitHub will show you the exact URL at the top of the Pages settings.

---

## ✅ Verification Checklist

After deployment, test these:

- [ ] Landing page loads with sage green theme
- [ ] Click "Start Helping Your Students Now" → Analyzing animation → Dashboard
- [ ] Click "78%" → Trend modal opens
- [ ] Click metric cards → Mini-modals open
- [ ] Drag skills to reorder
- [ ] Click skill to expand student lists
- [ ] Search for student name
- [ ] Click student → Intervention plan modal
- [ ] Start a plan → Progress tracking works
- [ ] All buttons and interactions work

---

## 🎯 For Your Interview

Share this URL:
```
https://YOUR-USERNAME.github.io/classroom-insights/
```

**Pro tip:** Add this to:
- Your resume under "Projects"
- LinkedIn in "Featured" section
- Portfolio website
- Job application materials

---

## 🔧 To Update Later

If you need to make changes:

1. Edit your local files
2. Run:
```bash
git add .
git commit -m "Update: [what you changed]"
git push origin main
```
3. Changes go live in ~1 minute

---

## 🆘 Troubleshooting

**Site not loading?**
- Wait 2-3 minutes after enabling Pages
- Check Settings → Pages for green "Your site is live" message
- Make sure file is named `index.html` (not `classroom-insights-demo-fixed.html`)

**404 error?**
- Confirm branch is set to `main` (not `master`)
- Check folder is set to `/ (root)`
- Verify `index.html` is in the root directory

**Changes not showing?**
- GitHub Pages has ~1 minute cache
- Try hard refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
- Check GitHub Actions tab to see if deploy completed

---

## 🎉 You're Done!

Your portfolio-ready prototype is now live on the web.

Total time: ~5 minutes
Cost: $0 (completely free)
