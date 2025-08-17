# Deployment Guide for Anagram Generator

This is a static web application that can be deployed to any web hosting service. Here are the easiest options:

## Option 1: GitHub Pages (Free & Recommended)

1. Create a GitHub repository
2. Upload all files to the repository
3. Go to Settings > Pages
4. Select "Deploy from a branch" and choose "main"
5. Your app will be live at: `https://yourusername.github.io/repository-name`

## Option 2: Netlify (Free)

1. Go to [netlify.com](https://netlify.com)
2. Drag and drop your project folder onto the deploy area
3. Your app will be live instantly with a random URL
4. You can customize the URL in settings

## Option 3: Vercel (Free)

1. Go to [vercel.com](https://vercel.com)
2. Import your project from GitHub or upload directly
3. Deploy with one click
4. Get a live URL instantly

## Option 4: Surge.sh (Free)

1. Install surge: `npm install -g surge`
2. Run `surge` in your project directory
3. Follow the prompts to deploy

## Option 5: Firebase Hosting (Free)

1. Install Firebase CLI: `npm install -g firebase-tools`
2. Run `firebase init hosting`
3. Run `firebase deploy`

## Files to Deploy

Make sure to upload all these files:
- `index.html`
- `styles.css`
- `script.js`
- `words.js`
- `README.md` (optional)

## No Server Required

This app runs entirely in the browser - no backend server needed!

## Recommended: GitHub Pages

For the easiest deployment, I recommend GitHub Pages:
1. It's free
2. Automatic updates when you push changes
3. Custom domain support
4. Built-in SSL certificate