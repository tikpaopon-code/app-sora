# 🚀 Vercel Deployment Guide for SoraGenius

## Prerequisites
- GitHub account (recommended) or Vercel account
- Your code ready to deploy

## Option 1: Deploy with Git (Recommended)

### Step 1: Push to GitHub

If you haven't already, initialize a Git repository and push to GitHub:

```bash
cd "c:/Users/PAO PON/Videos/Google/Prompt AI/sora-genius"
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin YOUR_GITHUB_REPO_URL
git push -u origin main
```

### Step 2: Import to Vercel

1. Go to [vercel.com](https://vercel.com) and sign in
2. Click **"Add New..."** → **"Project"**
3. Import your GitHub repository
4. Vercel will auto-detect Next.js settings:
   - **Framework Preset**: Next.js
   - **Build Command**: `next build`
   - **Output Directory**: `.next`
5. Click **"Deploy"**

That's it! Your app will be live in ~1 minute at `https://your-project.vercel.app`

---

## Option 2: Deploy without Git (Quick Deploy)

### Step 1: Install Vercel CLI

```bash
npm install -g vercel
```

### Step 2: Login to Vercel

```bash
vercel login
```

### Step 3: Deploy

```bash
cd "c:/Users/PAO PON/Videos/Google/Prompt AI/sora-genius"
vercel
```

Follow the prompts:
- **Set up and deploy**: Yes
- **Which scope**: Select your account
- **Link to existing project**: No
- **Project name**: sora-genius (or your preferred name)
- **Directory**: `./`

Your app will be deployed! 🎉

---

## Continuous Deployment

### With GitHub (Automatic)
Once connected to GitHub, every push to your main branch will automatically deploy to production!

### With Vercel CLI (Manual)
Use this command for production deployments:
```bash
vercel --prod
```

---

## Custom Domain (Optional)

1. Go to your project on Vercel dashboard
2. Click **"Settings"** → **"Domains"**
3. Add your custom domain
4. Update your DNS settings as instructed

---

## Environment Variables

If you need environment variables:

1. Go to your project on Vercel dashboard
2. Click **"Settings"** → **"Environment Variables"**
3. Add your variables
4. Redeploy for changes to take effect

---

## Quick Commands Reference

```bash
# Deploy to preview (development)
vercel

# Deploy to production
vercel --prod

# View deployment logs
vercel logs

# List deployments
vercel list
```

---

## 🎯 Benefits of Vercel

✅ **Automatic deployments** from Git  
✅ **Edge network** for blazing fast performance  
✅ **Preview deployments** for every branch  
✅ **Built-in analytics** and monitoring  
✅ **Zero configuration** for Next.js  
✅ **Serverless functions** support  
✅ **Free SSL** certificates  
✅ **No cold starts** for Next.js apps  

---

**Your app is now ready to deploy to Vercel! 🚀**
