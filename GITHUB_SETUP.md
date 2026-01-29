# 🚀 GitHub Setup Guide

Follow these steps to put your Tour Pricing Calculator on GitHub:

## Method 1: Using GitHub Web Interface (Easiest)

### Step 1: Create a GitHub Account
1. Go to [github.com](https://github.com)
2. Click "Sign up" if you don't have an account
3. Choose a username (this will be part of your app's URL)

### Step 2: Create a New Repository
1. Click the "+" icon in the top right → "New repository"
2. Repository name: `tour-pricing-calculator`
3. Description: `Professional web app for tour operators to calculate costs and pricing strategies`
4. Make it **Public** (so GitHub Pages works for free)
5. Check "Add a README file"
6. Click "Create repository"

### Step 3: Upload Your Files
1. Click "uploading an existing file" link
2. Drag and drop these files from your computer:
   - `tour-pricing-app.html`
   - `README.md`
   - `LICENSE`
   - `.gitignore`
   - `examples/mont-blanc-example.json`
3. Scroll down and click "Commit changes"

### Step 4: Enable GitHub Pages
1. Go to your repository Settings tab
2. Scroll down to "Pages" in the left sidebar
3. Under "Source", select "Deploy from a branch"
4. Choose "main" branch
5. Click "Save"
6. Wait 2-3 minutes, then visit: `https://yourusername.github.io/tour-pricing-calculator`

## Method 2: Using Git Command Line (Advanced)

### Prerequisites
- Install Git on your computer
- Create GitHub account

### Steps
```bash
# 1. Clone the repository you created on GitHub
git clone https://github.com/yourusername/tour-pricing-calculator.git
cd tour-pricing-calculator

# 2. Copy your files into this directory
# (Copy all the files we created)

# 3. Add and commit files
git add .
git commit -m "Initial commit: Add Tour Pricing Calculator app"

# 4. Push to GitHub
git push origin main
```

### Enable GitHub Pages
Follow Step 4 from Method 1 above.

## 📝 Customizing Your Repository

### Update the README
1. Open `README.md` in your repository
2. Click the pencil icon to edit
3. Replace `yourusername` with your actual GitHub username
4. Update any other details specific to your business
5. Commit the changes

### Add Screenshots (Optional)
1. Take screenshots of your app
2. Create a `screenshots` folder in your repository
3. Upload images like:
   - `dashboard.png`
   - `pricing-analysis.png`
   - `mobile-view.png`

## 🌐 Sharing Your App

Once set up, you can share your app using:

### Direct App Link
`https://yourusername.github.io/tour-pricing-calculator`

### Repository Link
`https://github.com/yourusername/tour-pricing-calculator`

## 🔧 Making Updates

### Through GitHub Website
1. Navigate to the file you want to edit
2. Click the pencil icon
3. Make your changes
4. Click "Commit changes"
5. Changes will appear on your live site within minutes

### Through Git (if using command line)
```bash
# Make your changes to files
git add .
git commit -m "Description of your changes"
git push origin main
```

## 🆘 Troubleshooting

### App not loading?
- Check that GitHub Pages is enabled
- Ensure `tour-pricing-app.html` is in the root directory
- Wait a few minutes after making changes

### 404 Error?
- Verify the repository is public
- Check the GitHub Pages URL is correct
- Make sure the main file is named `tour-pricing-app.html`

### Need to change the main file?
- You can rename `tour-pricing-app.html` to `index.html` for a cleaner URL

## 🎯 Pro Tips

1. **Custom Domain**: You can use a custom domain for your app
2. **Star the Repo**: Ask users to star your repository to help others find it
3. **Issues Tracking**: Use GitHub Issues to track feature requests and bugs
4. **Releases**: Create releases to mark major versions of your app
5. **Fork Protection**: Consider making the repository private if it contains sensitive business information

## 📊 Next Steps

After setting up GitHub:

1. **Test your live app** at the GitHub Pages URL
2. **Share with colleagues** for feedback
3. **Create bookmarks** for easy access
4. **Consider adding more features** based on user feedback
5. **Document any customizations** in the README

Your Tour Pricing Calculator will now be accessible worldwide and automatically backed up on GitHub!
