# Deploy & Preview Without Local Installation

Since you can't install software on your company laptop, here are options to preview the website:

## Option 1: Deploy to Vercel (Recommended - Easiest)

Vercel is free and perfect for Next.js apps. No installation needed!

### Steps:

1. **Push code to GitHub:**
   - Create a GitHub account if you don't have one
   - Create a new repository
   - Upload all files to GitHub

2. **Set up MongoDB Atlas (Free Cloud Database):**
   - Go to https://www.mongodb.com/cloud/atlas
   - Sign up for free account
   - Create a free cluster (M0 - Free tier)
   - Get your connection string (looks like: `mongodb+srv://username:password@cluster.mongodb.net/`)
   - Add your IP address to whitelist (or use 0.0.0.0/0 for all IPs in development)

3. **Deploy to Vercel:**
   - Go to https://vercel.com
   - Sign up with GitHub
   - Click "New Project"
   - Import your GitHub repository
   - Add Environment Variables:
     ```
     MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/upsilon-security
     NEXTAUTH_URL=https://your-app-name.vercel.app
     NEXTAUTH_SECRET=generate-random-string-here
     JWT_SECRET=generate-random-string-here
     ```
   - Click "Deploy"
   - Wait 2-3 minutes
   - Your site will be live at `https://your-app-name.vercel.app`

4. **Seed the database:**
   - Visit: `https://your-app-name.vercel.app/api/seed`
   - Or use the admin dashboard after creating an admin account manually

## Option 2: Use StackBlitz (Online IDE - Instant Preview)

StackBlitz runs Next.js in your browser - no installation needed!

### Steps:

1. **Go to StackBlitz:**
   - Visit https://stackblitz.com
   - Click "Create Next.js"

2. **Upload your code:**
   - Copy all files from your project
   - Paste into StackBlitz file explorer
   - Or use GitHub import

3. **Set up MongoDB Atlas:**
   - Same as Option 1 - get free MongoDB Atlas connection string

4. **Add environment variables:**
   - In StackBlitz, go to Settings → Environment Variables
   - Add all required variables

5. **Run:**
   - StackBlitz will automatically start the dev server
   - Preview appears in the browser panel

**Note:** StackBlitz has some limitations with MongoDB connections, so Vercel is more reliable.

## Option 3: Use CodeSandbox (Alternative Online IDE)

Similar to StackBlitz:

1. Go to https://codesandbox.io
2. Create new → Next.js template
3. Upload your files
4. Add environment variables
5. Connect to MongoDB Atlas

## Option 4: Use Replit (Another Online Option)

1. Go to https://replit.com
2. Create new Repl → Node.js
3. Upload your project files
4. Run `npm install` in the shell
5. Set environment variables
6. Run `npm run dev`

## Quick MongoDB Atlas Setup Guide

1. **Sign up:** https://www.mongodb.com/cloud/atlas/register
2. **Create Cluster:**
   - Choose FREE tier (M0)
   - Select a cloud provider and region
   - Click "Create Cluster"

3. **Get Connection String:**
   - Click "Connect" on your cluster
   - Choose "Connect your application"
   - Copy the connection string
   - Replace `<password>` with your database password
   - Replace `<dbname>` with `upsilon-security`

4. **Set Network Access:**
   - Go to Network Access
   - Click "Add IP Address"
   - Click "Allow Access from Anywhere" (0.0.0.0/0) for development
   - Or add your specific IP

5. **Create Database User:**
   - Go to Database Access
   - Click "Add New Database User"
   - Choose Password authentication
   - Create username and password
   - Save credentials securely

## Generate Secure Secrets

Use this online tool or any random string generator:
- https://randomkeygen.com/
- Or use: `openssl rand -hex 32` (if you have access to terminal)

## After Deployment

1. **Visit your deployed site**
2. **Create admin account:**
   - Sign up with email: `admin@upsilon.com`
   - Then manually update role in MongoDB Atlas:
     - Go to Collections → users
     - Find your user document
     - Edit and change `role` from `"user"` to `"admin"`

3. **Or use the seed endpoint:**
   - Visit: `https://your-app.vercel.app/api/seed`
   - This creates sample data including admin account

## Recommended: Vercel + MongoDB Atlas

This is the best combination:
- ✅ Free hosting
- ✅ No installation needed
- ✅ Automatic deployments from GitHub
- ✅ HTTPS included
- ✅ Fast global CDN
- ✅ Free MongoDB Atlas database
- ✅ Works on any device with a browser

## Troubleshooting

**If MongoDB connection fails:**
- Check your connection string format
- Verify IP whitelist includes 0.0.0.0/0
- Check database user credentials
- Ensure cluster is running (not paused)

**If Vercel build fails:**
- Check build logs in Vercel dashboard
- Ensure all environment variables are set
- Verify package.json has correct scripts

**If seed endpoint doesn't work:**
- Check MongoDB connection
- Verify environment variables
- Check Vercel function logs
