# Push to GitHub - Quick Guide

## Step 1: Create Repository on GitHub
1. Go to https://github.com
2. Click **"New"** or **"+"** → **"New repository"**
3. Name it: `primetrade-assignment` (or any name)
4. **Don't** initialize with README
5. Click **"Create repository"**

## Step 2: Push Your Code

Run these commands in your project folder:

```bash
# Add all files
git add .

# Commit
git commit -m "Initial commit - Primetrade assignment"

# Add GitHub remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/primetrade-assignment.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## Done! ✅

Your code is now on GitHub!

---

**Note:** If you get authentication error, use GitHub CLI or Personal Access Token instead of password.

