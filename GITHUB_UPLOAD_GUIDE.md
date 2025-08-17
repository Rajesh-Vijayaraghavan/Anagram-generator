# How to Upload to GitHub and Deploy

## Method 1: Using GitHub Website (Easiest)

### Step 1: Create a GitHub Account
1. Go to [github.com](https://github.com)
2. Click "Sign up" if you don't have an account
3. Create your account

### Step 2: Create a New Repository
1. Click the "+" icon in the top right corner
2. Select "New repository"
3. Name it something like "anagram-generator"
4. Make sure it's set to "Public"
5. Check "Add a README file"
6. Click "Create repository"

### Step 3: Upload Your Files
1. In your new repository, click "uploading an existing file"
2. Drag and drop these files from your computer:
   - `index.html`
   - `styles.css`
   - `script.js`
   - `words.js`
   - `README.md`
   - `DEPLOYMENT.md`
3. Add a commit message like "Add anagram generator app"
4. Click "Commit changes"

### Step 4: Enable GitHub Pages
1. Go to your repository settings (Settings tab)
2. Scroll down to "Pages" in the left sidebar
3. Under "Source", select "Deploy from a branch"
4. Choose "main" branch and "/ (root)" folder
5. Click "Save"
6. Wait 2-3 minutes, then visit: `https://yourusername.github.io/anagram-generator`

## Method 2: Using Git Command Line

### If you have Git installed:

```bash
# Navigate to your project folder
cd path/to/your/anagram-generator

# Initialize git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit: Anagram Generator app"

# Add GitHub repository as remote (replace with your repo URL)
git remote add origin https://github.com/yourusername/anagram-generator.git

# Push to GitHub
git push -u origin main
```

### If you don't have Git:
Download Git from [git-scm.com](https://git-scm.com) first.

## Your Live App URL
After enabling GitHub Pages, your app will be available at:
`https://yourusername.github.io/anagram-generator`

## Tips
- It may take a few minutes for GitHub Pages to build and deploy
- Any changes you make and upload will automatically update the live site
- The app will work exactly the same as running it locally