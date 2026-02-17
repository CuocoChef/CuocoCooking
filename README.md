# Cuoco Landing Page

A modern, responsive landing page for Cuoco - your cooking companion app. Includes main landing page and premium pricing page.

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

#### Option A: Using GitHub Web Interface (Easiest)
1. Download all files from the outputs folder:
   - `index.html` (main landing page)
   - `premium.html` (pricing page)
   - `README.md` (this file)
2. In your new GitHub repository, click "uploading an existing file"
3. Drag and drop all three files
4. Click "Commit changes"

#### Option B: Using Command Line
```bash
# Navigate to a folder where you want to store the project
cd ~/Desktop

# Create a new folder for your project
mkdir cuoco-landing-page
cd cuoco-landing-page

# Place your index.html, premium.html, and README.md files in this folder

# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Cuoco landing pages"

# Add your GitHub repository as remote (replace with your username and repo name)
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

The premium page will be accessible at:
```
https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/premium.html
```

GitHub will show you the URL in the Pages settings once deployment is complete.

## 📁 Files Included

- `index.html` - Main landing page with hero, features, nutrition info, and waitlist
- `premium.html` - Pricing page showing Basic (free) and Premium ($19.99) plans
- `README.md` - This file with deployment instructions

## 🎨 Features

**Main Landing Page:**
- Responsive design that works on all devices
- Modern iPhone mockups showcasing the app
- Color-coded sections (Orange, Green, Blue, Purple)
- Smooth animations and transitions
- Conversion-optimized copy
- Real statistics about home cooking benefits
- Nutrition facts section
- Email waitlist signup

**Premium Page:**
- Clean pricing comparison
- One-time purchase model ($19.99)
- Feature comparison table
- Clear value proposition

## 🛠️ Customization

All styling is contained within the HTML files using inline CSS. To customize:

1. **Colors**: Update the inline style color values
2. **Copy**: Edit the text content directly in the HTML
3. **Images**: The mockups are SVG-based and embedded in the HTML
4. **Pricing**: Update the price in premium.html (currently $19.99)

## 📱 Brand Colors

- Main Orange: `#e24013`
- Background: `#f0f3ff`
- Cookbook Green: `#3a8232`
- Grocery List Blue: `#00a5cf`
- Achievement Purple: `#9917a7`

## 🔗 Navigation

The site has a fixed header navigation with:
- **Cuoco logo** (links to home)
- **Features** (scrolls to features section)
- **Premium** (navigates to pricing page)
- **Join Waitlist** (scrolls to waitlist form)

## 📧 Contact

For questions or updates, reach out to your development team.

---

Built with ❤️ for Cuoco
