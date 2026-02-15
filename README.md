# Cuoco Landing Page

A modern, responsive landing page for Cuoco - your cooking companion app.

## 🚀 Deploy to GitHub Pages

Follow these steps to host your landing page on GitHub Pages:

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and log in
2. Click the "+" icon in the top right and select "New repository"
3. Name your repository (e.g., `cuoco-landing-page`)
4. Choose "Public" 
5. Click "Create repository"

### Step 2: Push Your Code

You have two options:

#### Option A: Using GitHub Desktop (Easiest)
1. Download all files from this folder
2. Open GitHub Desktop
3. Click "File" → "Add Local Repository"
4. Create a new folder, add all these files to it
5. In GitHub Desktop, commit and push to your repository

#### Option B: Using Command Line
```bash
# Initialize git in your folder
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Cuoco landing page"

# Add your GitHub repository as remote
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on "Settings" (top menu)
3. Scroll down to "Pages" in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Under "Branch", select `main` and `/ (root)`
6. Click "Save"

### Step 4: Access Your Site

After a few minutes, your site will be live at:
```
https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/
```

GitHub will show you the URL in the Pages settings once deployment is complete.

## 📁 Files Included

- `index.html` - Main landing page (this is what GitHub Pages will serve)
- `landing-page.html` - Backup copy
- `home-screen.html` - Individual mockup screens
- `new-recipe-screen.html`
- `cookbook-screen.html`
- `grocery-list-screen.html`
- `achievements-screen.html`

## 🎨 Features

- Responsive design that works on all devices
- Modern iPhone mockups showcasing the app
- Color-coded sections (Orange, Green, Blue, Purple)
- Smooth animations and transitions
- Conversion-optimized copy
- Real statistics about home cooking benefits

## 🛠️ Customization

All styling is contained within the HTML file using inline CSS. To customize:

1. **Colors**: Update the CSS variables at the top of the file
2. **Copy**: Edit the text content directly in the HTML
3. **Images**: The mockups are SVG-based and embedded in the HTML

## 📱 Brand Colors

- Main Orange: `#e24013`
- Background: `#f0f3ff`
- Cookbook Green: `#3a8232`
- Grocery List Blue: `#00a5cf`
- Achievement Purple: `#9917a7`

## 📧 Contact

For questions or updates, reach out to your development team.

---

Built with ❤️ for Cuoco
