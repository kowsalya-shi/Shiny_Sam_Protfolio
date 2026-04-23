# Certificates Folder

## How to Add Your Certificates

1. **Save your certificate images** in this folder
2. **Name them** as: `cert1.jpg`, `cert2.jpg`, `cert3.jpg`, etc.
3. **Recommended format**: JPG or PNG
4. **Recommended size**: 1200x900 pixels or similar aspect ratio

## Current Certificates Setup

The portfolio is configured to display 6 certificates by default:

- `cert1.jpg` - Full Stack Development
- `cert2.jpg` - Cyber Defense
- `cert3.jpg` - DevOps Training
- `cert4.jpg` - Project Management
- `cert5.jpg` - AWS Certification
- `cert6.jpg` - Hadoop Training

## To Add More Certificates

1. Add more certificate images to this folder (cert7.jpg, cert8.jpg, etc.)
2. Open `index.html`
3. Find the "Certificate Gallery" section
4. Copy and paste this code block for each additional certificate:

```html
<div class="certificate-item">
    <img src="certificates/cert7.jpg" alt="Certificate 7" onclick="openModal(this)">
    <p>Certificate Name Here</p>
</div>
```

## Features

- **Click to Enlarge**: Click any certificate to view it in full size
- **Responsive**: Certificates display beautifully on all devices
- **Modal View**: Full-screen modal with close button and ESC key support
- **Hover Effects**: Smooth animations on hover

## Tips

- Use high-quality scans or photos of your certificates
- Ensure text is readable in the thumbnail view
- Keep file sizes reasonable (under 500KB per image) for faster loading
- Use consistent naming for easy management
