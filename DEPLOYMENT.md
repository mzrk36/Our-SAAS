# BazaarAssist - Deployment Guide

This guide will help you deploy your BazaarAssist application to GitHub and Vercel.

## Prerequisites

Before deploying, make sure you have:

1. **GitHub Account** - Create one at [github.com](https://github.com)
2. **Vercel Account** - Sign up at [vercel.com](https://vercel.com) (can use GitHub login)
3. **Supabase Database** - Your DATABASE_URL ready
4. **Clerk Authentication** - Your VITE_CLERK_PUBLISHABLE_KEY ready
5. **Google Gemini API** - Your GEMINI_API_KEY ready

## Step 1: Upload to GitHub

### 1.1 Create a New Repository on GitHub
1. Go to [github.com/new](https://github.com/new)
2. Choose a repository name (e.g., `bazaarassist-chatbot`)
3. Make it **Public** or **Private** (your choice)
4. **DO NOT** initialize with README, .gitignore, or license (we already have these)
5. Click "Create repository"

### 1.2 Connect Your Local Project to GitHub
Open your terminal in the project directory and run:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: BazaarAssist AI Chatbot"

# Add your GitHub repository as origin
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to GitHub
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPO_NAME` with your actual GitHub username and repository name.

## Step 2: Deploy to Vercel

### 2.1 Connect GitHub to Vercel
1. Go to [vercel.com](https://vercel.com)
2. Click "New Project"
3. Import your GitHub repository
4. Select your `bazaarassist-chatbot` repository

### 2.2 Configure Vercel Settings
1. **Framework Preset**: Vite
2. **Root Directory**: . (keep as root)
3. **Build Command**: `npm run build`
4. **Output Directory**: `dist/public`
5. **Install Command**: `npm install`

### 2.3 Add Environment Variables
In the Vercel dashboard, add these environment variables:

```
DATABASE_URL=your_supabase_database_url
VITE_API_KEY=your_api_key
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
GEMINI_API_KEY=your_gemini_api_key
```

### 2.4 Deploy
1. Click "Deploy"
2. Wait for the build to complete
3. Your app will be live at `https://your-project-name.vercel.app`

## Step 3: Configure Clerk for Production

1. Go to your Clerk dashboard
2. Add your Vercel domain to allowed origins:
   - `https://your-project-name.vercel.app`
3. Update your production publishable key if needed

## Step 4: Configure Supabase for Production

1. Go to your Supabase project settings
2. Add your Vercel domain to allowed origins
3. Ensure your database connection string is correct

## Step 5: Test Your Deployment

1. Visit your Vercel URL
2. Test user authentication
3. Try uploading FAQs
4. Test the chat functionality
5. Check the analytics dashboard

## Troubleshooting

### Common Issues:

1. **Build Fails**
   - Check environment variables are set correctly
   - Ensure all dependencies are listed in package.json

2. **Authentication Issues**
   - Verify Clerk domain settings
   - Check VITE_CLERK_PUBLISHABLE_KEY

3. **Database Connection Issues**
   - Verify DATABASE_URL format
   - Check Supabase connection limits

4. **AI Chat Not Working**
   - Verify GEMINI_API_KEY is correct
   - Check API quota limits

### Environment Variables Format:

```bash
# Database URL format for Supabase
DATABASE_URL=postgresql://[user]:[password]@[host]:[port]/[database]?sslmode=require

# API Key (General purpose)
VITE_API_KEY=your_api_key_here

# Clerk Publishable Key format
VITE_CLERK_PUBLISHABLE_KEY=pk_test_...

# Gemini API Key format
GEMINI_API_KEY=AIza...
```

## Automatic Deployments

Once connected to GitHub, Vercel will automatically deploy:
- Every push to the main branch
- Every pull request (as preview deployments)

## Custom Domain (Optional)

To use your own domain:
1. Go to Vercel project settings
2. Add your custom domain
3. Update your DNS records as instructed
4. Update Clerk allowed origins

## Production Checklist

- [ ] GitHub repository created and code pushed
- [ ] Vercel project created and deployed
- [ ] All environment variables configured
- [ ] Clerk production domain configured
- [ ] Supabase production settings updated
- [ ] Application tested on production URL
- [ ] Custom domain configured (if applicable)

## Support

If you encounter issues:
1. Check Vercel deployment logs
2. Review browser console for errors
3. Verify all environment variables are set
4. Contact support if needed

Your BazaarAssist application is now live and ready to serve customers! 🚀