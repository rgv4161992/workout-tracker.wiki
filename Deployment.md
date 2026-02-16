# Deployment Guide

## Current Deployment

**Live URL:** https://workout-tracker-two-nu.vercel.app  
**GitHub Repo:** https://github.com/yourusername/workout-tracker  
**Hosting:** Vercel (Free tier)  
**Database:** Supabase (Free tier)

## How Deployment Works

1. Code is stored in GitHub repository
2. Vercel watches the repository for changes
3. When you push to GitHub, Vercel automatically:
   - Detects the change
   - Builds the project (instant for static sites)
   - Deploys to CDN
   - Updates live site (~30 seconds total)

## Updating the App

### Method 1: GitHub Web Interface
1. Go to your repo
2. Click `index.html`
3. Click pencil icon (Edit)
4. Make changes
5. Scroll down, add commit message
6. Click "Commit changes"
7. Vercel auto-deploys in ~30 seconds

### Method 2: Git Command Line
```bash
git add index.html
git commit -m "Description of changes"
git push origin main
```

## Vercel Dashboard

Access at: https://vercel.com/dashboard

**What you can see:**
- Deployment history
- Build logs
- Analytics (page views, bandwidth)
- Custom domain settings
- Environment variables

## Supabase Dashboard

Access at: https://supabase.com/dashboard

**What you can see:**
- Database tables
- User accounts
- API logs
- Storage usage
- SQL editor

## Custom Domain (Optional)

To use your own domain (e.g., `workouts.yourname.com`):

1. Buy a domain (Namecheap, Google Domains, etc.)
2. In Vercel dashboard → Project → Settings → Domains
3. Add your domain
4. Update DNS records as instructed
5. Vercel handles SSL automatically

## Monitoring

**Things to check periodically:**
- Supabase free tier limits: 500MB database, 2GB bandwidth/month
- Vercel free tier limits: 100GB bandwidth/month
- Database backups (Supabase handles automatically)

## Rollback

If you deploy a broken version:
1. Go to Vercel dashboard
2. Click on "Deployments"
3. Find a previous working deployment
4. Click "..." → "Promote to Production"

## Security Notes

- Supabase anon key is public (safe to expose)
- Row Level Security protects user data
- HTTPS enforced by Vercel
- No secrets in frontend code
```

---

## **How to Create These Pages:**

1. Click **"Wiki"** tab in your GitHub repo
2. Click **"Create the first page"**
3. Title it **"Home"**
4. Paste the Home page content I gave you
5. Click **"Save Page"**
6. Click **"New Page"** and repeat for each section

---

## **Wiki Structure:**
```
Home
├── Getting Started
├── Daily Check-In
├── Analytics Dashboard
├── Tech Stack
├── Database Schema
└── Deployment