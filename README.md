# Shri Bansal Jewellers - Jewelry Shop Website

An elegant, modern website for a gold and silver jewelry shop with beautiful design and smooth animations.

## Features

- ✨ Modern and elegant design
- 📱 Fully responsive (mobile, tablet, desktop)
- 🎨 Smooth animations and transitions
- 📧 Contact form
- 🖼️ Gallery section for jewelry photos
- 🎯 Easy to customize

## Customization Guide

### 1. Update Shop Information

Edit `index.html` and replace:
- **Shop Name**: Currently set to "Shri Bansal Jewellers"
- **Contact Info**: Update phone, email, and address in the Contact section
- **Business Hours**: Modify the hours in the Contact section
- **About Section**: Personalize the story and description

### 2. Add Real Jewelry Photos

The website is already set up to use images! Just add your photos:
1. Go to the `images` folder (already created)
2. Add your jewelry photos with these exact names:
   - `shop-photo.jpg` - Your shop photo
   - `gold-necklaces.jpg`, `silver-rings.jpg`, etc. (6 collection images)
   - `gallery-1.jpg` through `gallery-6.jpg` (6 gallery images)
3. See `images/README.md` for complete list and photo tips

**That's it!** The images will automatically appear on your website.

### 3. Update Colors (Optional)

Edit `styles.css` at the top to change the color scheme:
```css
:root {
    --gold: #D4AF37;
    --silver: #C0C0C0;
    /* Change these to match your brand */
}
```

## Hosting Options

### Option 1: Netlify (Easiest - Recommended)

1. Create account at https://netlify.com
2. Drag and drop your project folder
3. Your site is live instantly!
4. Free custom domain option

### Option 2: Vercel

1. Visit https://vercel.com
2. Sign up with GitHub/Email
3. Import your project
4. Deploy with one click

### Option 3: GitHub Pages (Free)

1. Create a GitHub account at https://github.com
2. Create a new repository named: `username.github.io`
3. Upload all files (index.html, styles.css, script.js)
4. Go to Settings → Pages → Enable
5. Your site will be at: https://username.github.io

### Option 4: Traditional Web Hosting

1. Get hosting from providers like:
   - Bluehost
   - HostGator
   - GoDaddy
   - SiteGround

2. Upload files via FTP:
   - Use FileZilla or similar FTP client
   - Upload all files to public_html folder
   - Your site is live!

## Quick Start

1. **Customize the content**
   - Update shop name and contact info
   - Add your jewelry photos
   - Modify the about section

2. **Test locally**
   - Open `index.html` in your browser
   - Check all sections work properly

3. **Deploy**
   - Choose a hosting option above
   - Upload your files
   - Share your website!

## File Structure

```
jewelry-shop-website/
├── index.html      # Main HTML file
├── styles.css      # All styling
├── script.js       # Interactive features
├── README.md       # This file
├── DEPLOYMENT.md   # Hosting instructions
└── images/         # Add your jewelry photos here
    └── README.md   # Image guide with photo tips
```

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## Need Help?

Common tasks:

**Change shop name:**
- Find "Elite Jewellers" in index.html
- Replace all instances with your shop name

**Add more collections:**
- Copy a `.collection-card` div
- Modify the text and icon

**Contact form:**
- Currently shows a success message
- To send real emails, integrate with:
  - FormSpree (https://formspree.io)
  - EmailJS (https://www.emailjs.com)
  - Web3Forms (https://web3forms.com)

## License

Free to use for your father's jewelry shop. Customize as needed!

---

Built with ❤️ for Shri Bansal Jewellers

