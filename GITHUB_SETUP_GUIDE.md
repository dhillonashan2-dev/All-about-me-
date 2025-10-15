# 🚀 GitHub Pages Setup Guide

## Step-by-Step Instructions to Deploy Your Website

### 📋 Prerequisites
- A GitHub account (create one at [github.com](https://github.com) if you don't have one)
- Your website files ready in the "All About Me" folder

---

## 🗂️ Step 1: Create a New Repository

1. **Go to GitHub.com** and sign in to your account
2. **Click the "+" icon** in the top-right corner
3. **Select "New repository"**
4. **Repository Settings**:
   - **Repository name**: `All-About-Me` (or `dhillonashan2-dev.github.io` for a personal site)
   - **Description**: `My personal portfolio website - Computer Programming Student at Sault College Trios`
   - **Visibility**: Public ✅ (required for free GitHub Pages)
   - **Initialize**: ❌ Don't check "Add a README file" (we already have one)
5. **Click "Create repository"**

---

## 📁 Step 2: Upload Your Files

### Method A: Using GitHub Web Interface (Easier)
1. **In your new repository**, click "uploading an existing file"
2. **Drag and drop** all files from your "All About Me" folder
3. **Or click "choose your files"** and select all files:
   - `index.html`
   - `hobbies.html` 
   - `interests.html`
   - `projects.html` (if exists)
   - `contact.html` (if exists)
   - `css/style.css`
   - `assets/` folder (if exists)
   - `README.md`
   - `.github/workflows/deploy.yml`
4. **Commit message**: "Initial portfolio upload - All About Me website"
5. **Click "Commit changes"**

### Method B: Using Git Commands (Advanced)
```bash
# Navigate to your project folder
cd "C:\All About Me"

# Initialize Git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial portfolio upload - All About Me website"

# Add remote repository
git remote add origin https://github.com/dhillonashan2-dev/All-About-Me.git

# Push to GitHub
git branch -M main
git push -u origin main
```

---

## ⚙️ Step 3: Enable GitHub Pages

1. **Go to your repository** on GitHub
2. **Click "Settings"** (in the top repository menu)
3. **Scroll down to "Pages"** (in the left sidebar)
4. **Source Settings**:
   - **Source**: Deploy from a branch
   - **Branch**: main
   - **Folder**: / (root)
5. **Click "Save"**
6. **Wait 2-5 minutes** for deployment to complete

---

## 🌐 Step 4: Access Your Live Website

Your website will be available at:
- **Your Live URL**: `https://dhillonashan2-dev.github.io/All-About-Me/`

### 📋 Verification Checklist
- ✅ All pages load correctly (index.html, hobbies.html, interests.html)
- ✅ CSS styles are applied properly
- ✅ Interactive buttons work
- ✅ Background themes function correctly
- ✅ Modals open and close properly
- ✅ LinkedIn and GitHub links work
- ✅ Website is mobile-responsive

---

## 🔧 Step 5: Update LinkedIn Profile

### Add Your Website to LinkedIn
1. **Go to LinkedIn.com** and sign in
2. **Click "Me" → "View Profile"**
3. **Click the pencil icon** to edit your profile
4. **Add Website**:
   - **In the "Contact Info" section**, add your GitHub Pages URL
   - **Label**: "Personal Portfolio"
   - **URL**: `https://dhillonashan2-dev.github.io/All-About-Me/`

### Update Your LinkedIn About Section
Add something like:
```
🎓 Computer Programming Student at Sault College Trios
💻 Passionate about web development, programming, and technology
🌟 Check out my interactive portfolio: https://dhillonashan2-dev.github.io/All-About-Me/
📍 Based in Brampton, Ontario, Canada
```

---

## 🔄 Step 6: Making Updates

### To update your website:
1. **Make changes** to your local files
2. **Upload updated files** to GitHub (drag & drop or git push)
3. **GitHub Pages will automatically rebuild** (takes 2-5 minutes)
4. **Changes will appear** on your live website

### Quick Update Process:
```bash
# Make your changes to files
# Then commit and push
git add .
git commit -m "Update website content"
git push
```

---

## 🎯 Step 7: Share Your Website

### For Your Teacher:
- **Email**: "My portfolio is live at: https://dhillonashan2-dev.github.io/All-About-Me/"
- **Assignment Submission**: Include the GitHub Pages URL
- **LinkedIn**: Mention your portfolio is now linked to your LinkedIn profile

### For Networking:
- **Add to email signature**
- **Include in resume**
- **Share on social media**
- **Add to business cards**

---

## 🆘 Troubleshooting

### Common Issues & Solutions:

**🚨 "404 Page Not Found"**
- Check that `index.html` is in the root folder
- Verify GitHub Pages is enabled in repository settings
- Wait 5-10 minutes for propagation

**🚨 "CSS not loading"**
- Check that `css/style.css` path is correct
- Verify all files were uploaded properly
- Check browser console for errors

**🚨 "Images not showing"**
- Ensure image URLs are accessible
- Check that image paths are correct
- Verify images were uploaded to repository

**🚨 "JavaScript not working"**
- Check browser console for errors
- Verify all script tags are properly closed
- Ensure JavaScript files are uploaded

---

## ✅ Final Checklist

Before submitting to your teacher:

- [ ] Website is live on GitHub Pages
- [ ] All pages work correctly (Home, Hobbies, Interests)
- [ ] Interactive features function properly
- [ ] LinkedIn profile is updated with website link
- [ ] GitHub repository is public and accessible
- [ ] README.md file is complete and informative
- [ ] All images and assets load properly
- [ ] Website is mobile-responsive
- [ ] Contact information is accurate
- [ ] All links (LinkedIn, GitHub) work correctly

---

## 🎉 Congratulations!

Your portfolio is now live on GitHub Pages and linked to your LinkedIn profile! 

**Your live website**: `https://dhillonashan2-dev.github.io/All-About-Me/`

This professional portfolio will impress your teacher and can be used for:
- 📚 Course assignments
- 💼 Job applications  
- 🤝 Networking opportunities
- 🌟 Showcasing your skills to potential employers

---

**Need Help?** 
- Check [GitHub Pages Documentation](https://pages.github.com/)
- Ask your instructor or classmates
- Review GitHub's [troubleshooting guide](https://docs.github.com/en/pages/getting-started-with-github-pages/troubleshooting-404-errors-for-github-pages-sites)