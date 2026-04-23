# 🚀 Quick Setup Guide

## ✅ What's Already Done

- ✅ Profile photo added (`profile.jpg`)
- ✅ All your personal information filled in
- ✅ Projects, education, and experience sections completed
- ✅ Current position at Arraafi Info Tech Pvt Ltd included
- ✅ Responsive design ready
- ✅ Certificate gallery section created

## 📋 What You Need to Do

### 1. Add Your Certificates (5 minutes)

1. Go to the `certificates/` folder
2. Add your certificate images with these names:
   - `cert1.jpg` - Full Stack Development (NxtWave CCBP 4.0)
   - `cert2.jpg` - Cyber Defense using Python
   - `cert3.jpg` - DevOps Training
   - `cert4.jpg` - Project Management
   - `cert5.jpg` - AWS Certification
   - `cert6.jpg` - Hadoop Training

**Tips:**
- Use JPG or PNG format
- Recommended size: 1200x900 pixels
- Keep file size under 500KB for faster loading

### 2. Update Social Media Links (2 minutes)

Open `index.html` and find these lines (use Ctrl+F to search):

**Search for:** `https://www.linkedin.com/in/kowsalya-athiyan`
**Replace with:** Your actual LinkedIn profile URL

**Search for:** `https://github.com/kowsalya-athiyan`
**Replace with:** Your actual GitHub profile URL

There are 2 places for each link (hero section and contact section).

### 3. Test Your Website (1 minute)

1. Double-click `index.html` to open it in your browser
2. Check all sections are displaying correctly
3. Click on certificates to test the modal view
4. Test on mobile by resizing your browser window

## 🎨 Optional Customizations

### Change Colors

Edit `styles.css` and modify these values:

```css
:root {
    --primary-color: #6366f1;      /* Change to your preferred color */
    --secondary-color: #8b5cf6;    
    --accent-color: #ec4899;       
}
```

### Add More Certificates

1. Add more images to `certificates/` folder (cert7.jpg, cert8.jpg, etc.)
2. Open `index.html`
3. Find the "Certificate Gallery" section
4. Copy this code and paste it for each new certificate:

```html
<div class="certificate-item">
    <img src="certificates/cert7.jpg" alt="Certificate Name" onclick="openModal(this)">
    <p>Certificate Name</p>
</div>
```

## 🌐 Deploy Your Website

### Option 1: GitHub Pages (Recommended - Free)

1. Create a GitHub account if you don't have one
2. Create a new repository named `portfolio`
3. Upload all files to the repository
4. Go to Settings → Pages
5. Select `main` branch as source
6. Your site will be live at: `https://yourusername.github.io/portfolio`

### Option 2: Netlify (Easy Drag & Drop)

1. Go to [netlify.com](https://netlify.com)
2. Sign up for free
3. Drag and drop your entire folder
4. Get instant live URL

### Option 3: Vercel

1. Go to [vercel.com](https://vercel.com)
2. Sign up with GitHub
3. Import your repository
4. Deploy with one click

## 📱 Test on Different Devices

- Desktop browser (Chrome, Firefox, Edge)
- Mobile phone browser
- Tablet browser
- Different screen sizes

## 🆘 Need Help?

### Certificate Images Not Showing?

- Check that images are in the `certificates/` folder
- Check that file names match exactly (cert1.jpg, cert2.jpg, etc.)
- Check file extensions (.jpg not .jpeg)

### Social Links Not Working?

- Make sure URLs start with `https://`
- Remove any extra spaces
- Test the links in a new browser tab first

### Website Looks Different on Mobile?

- This is normal! The design is responsive
- Test by resizing your browser window
- The layout adapts to different screen sizes

## ✨ You're All Set!

Once you've completed steps 1-3, your portfolio is ready to share with:
- Potential employers
- Clients
- Professional network
- On your resume

Good luck with your job search! 🎉
