# Quick Preview Guide (No Installation Required)

## Fastest Way: Deploy to Vercel (5 minutes)

### Step 1: Upload to GitHub (2 minutes)
1. Go to https://github.com and sign up/login
2. Click "New repository"
3. Name it: `upsilon-security`
4. Don't initialize with README
5. Copy the repository URL

### Step 2: Upload Your Code
**Option A: Using GitHub Desktop (if available)**
- Download GitHub Desktop
- Clone the repository
- Copy all files from `c:\Users\nnama\upsilon-security` to the cloned folder
- Commit and push

**Option B: Using GitHub Web Interface**
- Click "uploading an existing file"
- Drag and drop all files from your project folder
- Commit changes

**Option C: Using Git Command Line (if git is available)**
```bash
cd c:\Users\nnama\upsilon-security
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/upsilon-security.git
git push -u origin main
```

### Step 3: Set Up MongoDB Atlas (2 minutes)
1. Go to https://www.mongodb.com/cloud/atlas/register
2. Sign up (free)
3. Create a FREE cluster:
   - Click "Build a Database"
   - Choose FREE (M0) tier
   - Select any region
   - Click "Create"
4. Create Database User:
   - Username: `upsilon-admin`
   - Password: Generate secure password (save it!)
   - Click "Create User"
5. Network Access:
   - Click "Add IP Address"
   - Click "Allow Access from Anywhere" (0.0.0.0/0)
   - Click "Confirm"
6. Get Connection String:
   - Click "Connect" on your cluster
   - Choose "Connect your application"
   - Copy the connection string
   - Replace `<password>` with your password
   - Replace `<dbname>` with `upsilon-security`
   - Example: `mongodb+srv://upsilon-admin:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/upsilon-security`

### Step 4: Deploy to Vercel (1 minute)
1. Go to https://vercel.com
2. Sign up with GitHub
3. Click "Add New Project"
4. Import your `upsilon-security` repository
5. Add Environment Variables (click "Environment Variables"):
   ```
   MONGODB_URI = mongodb+srv://upsilon-admin:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/upsilon-security
   NEXTAUTH_URL = https://upsilon-security.vercel.app
   NEXTAUTH_SECRET = [generate random string - use https://randomkeygen.com/]
   JWT_SECRET = [generate another random string]
   ```
6. Click "Deploy"
7. Wait 2-3 minutes
8. Your site is live! Visit the URL shown

### Step 5: Seed Database
1. Visit: `https://your-app.vercel.app/api/seed`
2. This creates sample data including:
   - Admin: `admin@upsilon.com` / `admin123`
   - User: `user@example.com` / `user123`
   - 5 sample courses

## Alternative: Use StackBlitz (Browser-Based)

1. Go to https://stackblitz.com
2. Click "Create" → "Next.js"
3. Wait for it to load
4. Delete default files
5. Upload your project files:
   - Drag and drop files from `c:\Users\nnama\upsilon-security`
   - Or use the file explorer to create files
6. Set up MongoDB Atlas (same as above)
7. Add environment variables in StackBlitz settings
8. The preview will appear automatically

**Note:** StackBlitz may have limitations with MongoDB connections. Vercel is more reliable.

## Generate Secrets Online

For `NEXTAUTH_SECRET` and `JWT_SECRET`, use:
- https://randomkeygen.com/ (use "CodeIgniter Encryption Keys")
- Or https://www.random.org/strings/ (64 characters)

## What You'll Get

After deployment, you'll have:
- ✅ Live website URL (e.g., `https://upsilon-security.vercel.app`)
- ✅ Free hosting (Vercel free tier)
- ✅ Free database (MongoDB Atlas free tier)
- ✅ HTTPS included
- ✅ No installation needed
- ✅ Accessible from any device

## Troubleshooting

**Can't push to GitHub?**
- Use GitHub web interface to upload files manually
- Or use GitHub Desktop app

**MongoDB connection fails?**
- Double-check connection string format
- Verify password doesn't have special characters (URL encode if needed)
- Check IP whitelist includes 0.0.0.0/0

**Vercel build fails?**
- Check build logs in Vercel dashboard
- Ensure all environment variables are set correctly
- Verify MongoDB URI is correct

## Need Help?

If you get stuck:
1. Check Vercel deployment logs
2. Verify MongoDB Atlas cluster is running (not paused)
3. Test MongoDB connection string separately
4. Check environment variables are set correctly
