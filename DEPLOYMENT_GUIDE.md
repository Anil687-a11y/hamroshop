# 🚀 Deploy Your Daraz Clone Online - FREE!

## ✅ Your Project is Ready to Deploy!

I've built your project and it's ready to go live. Here are 3 easy ways:

---

## 🎯 Option 1: Vercel (EASIEST - Recommended)

### Method A: Using Vercel CLI (5 minutes)

1. **Install Vercel CLI:**
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel:**
   ```bash
   vercel login
   ```
   - Choose your login method (GitHub, GitLab, Email)

3. **Deploy:**
   ```bash
   vercel
   ```
   - Press Enter for all questions (accept defaults)
   - Your site will be live in seconds!

4. **Set Environment Variables:**
   ```bash
   vercel env add VITE_GOOGLE_APPS_SCRIPT_URL
   vercel env add VITE_ADMIN_USERNAME
   vercel env add VITE_ADMIN_PASSWORD
   ```
   - Paste your values when prompted
   - Choose "Production" for all

5. **Redeploy with env variables:**
   ```bash
   vercel --prod
   ```

### Method B: Using Vercel Website (No CLI needed)

1. Go to https://vercel.com
2. Sign up (free) with GitHub, GitLab, or Email
3. Click "Add New" → "Project"
4. Click "Import Git Repository" or drag your `dist` folder
5. Add environment variables:
   - `VITE_GOOGLE_APPS_SCRIPT_URL` = your Google Apps Script URL
   - `VITE_ADMIN_USERNAME` = admin
   - `VITE_ADMIN_PASSWORD` = admin123
6. Click "Deploy"
7. Done! You'll get a URL like: `your-project.vercel.app`

---

## 🎯 Option 2: Netlify (Also Easy)

### Method A: Drag & Drop

1. Go to https://app.netlify.com/drop
2. Drag your `dist` folder onto the page
3. Done! Instant deployment
4. To add environment variables:
   - Go to Site settings → Environment variables
   - Add your variables
   - Redeploy

### Method B: Netlify CLI

1. **Install Netlify CLI:**
   ```bash
   npm install -g netlify-cli
   ```

2. **Login:**
   ```bash
   netlify login
   ```

3. **Deploy:**
   ```bash
   netlify deploy --prod --dir=dist
   ```

4. **Set environment variables:**
   - Go to your site dashboard
   - Site settings → Environment variables
   - Add your variables

---

## 🎯 Option 3: GitHub Pages (Free with GitHub)

1. **Create a GitHub account** (if you don't have one)

2. **Install GitHub CLI or use Git:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/your-repo.git
   git push -u origin main
   ```

3. **Enable GitHub Pages:**
   - Go to your repo → Settings → Pages
   - Source: Deploy from a branch
   - Branch: main, folder: /dist
   - Save

4. **Your site will be live at:**
   `https://yourusername.github.io/your-repo/`

---

## 🔑 Important: Environment Variables

After deploying, you MUST add these environment variables:

```
VITE_GOOGLE_APPS_SCRIPT_URL=https://script.google.com/macros/s/AKfycbwbuwqC7u-9k4cZsuAz8TZOLNUa3czT7bHBD93doFPTDJ3Tig0NVFJxg2-rVl6s8ZHLeA/exec
VITE_ADMIN_USERNAME=admin
VITE_ADMIN_PASSWORD=admin123
```

---

## 📱 After Deployment:

Your site will be accessible from:
- ✅ Any computer
- ✅ Any mobile phone
- ✅ Anywhere in the world
- ✅ With HTTPS (secure)

---

## 🎨 Custom Domain (Optional)

All platforms support custom domains:
- Buy a domain from Namecheap, GoDaddy, etc.
- Add it in your hosting platform settings
- Update DNS records
- Done!

---

## 💡 My Recommendation:

**Use Vercel** - It's the easiest and fastest:
1. Install: `npm install -g vercel`
2. Run: `vercel`
3. Add environment variables
4. Done!

Your site will be live at: `your-project-name.vercel.app`

---

## 🆘 Need Help?

If you get stuck:
1. Check the platform's documentation
2. Make sure environment variables are set
3. Rebuild if needed: `npm run build`
4. Redeploy

---

## ✅ What's Already Done:

- ✅ Project built (`dist` folder created)
- ✅ Vercel config created (`vercel.json`)
- ✅ Ready to deploy!

Just choose a platform and follow the steps above! 🚀
