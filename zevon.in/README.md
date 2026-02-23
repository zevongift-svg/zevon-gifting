# 🎁 Zevon - Luxury Gifting Store Website

## Overview
A modern, professional website for **Zevon**, an exclusive online gifting store specializing in car frames and elegant jewelry.

### Store Details
- **Store Name:** Zevon
- **Email:** zevon.gift@gmail.com
- **Instagram:** @_zevon._8
- **Location:** Mukkam, Calicut, Kerala, India
- **Products:** Premium Car Frames & Elegant Jewelry

---

## Features ✨

### Modern Design
- Clean, luxury aesthetic with gold accent colors
- Fully responsive design (mobile, tablet, desktop)
- Smooth animations and transitions
- Professional gradient backgrounds

### Pages & Sections
1. **Navigation Bar** - Sticky navigation with smooth scrolling
2. **Hero Section** - Eye-catching banner with call-to-action
3. **Products Section** - Showcase of main product categories
4. **About Section** - Store information with statistics
5. **Contact Section** - Contact form and business details
6. **Footer** - Quick links and social media

### Functionality
- ✅ Responsive hamburger menu for mobile devices
- ✅ Smooth scroll navigation
- ✅ Interactive product cards with hover effects
- ✅ Contact form integrated with email
- ✅ Social media links (Instagram, Email)
- ✅ Scroll animations and counter animations
- ✅ SEO-friendly structure

---

## File Structure

```
zevon.in/
├── index.html       # Main HTML file
├── styles.css       # Complete styling
├── script.js        # JavaScript functionality
└── README.md        # This file
```

---

## Installation & Usage

### Option 1: Direct Open
1. Open `index.html` in your web browser
2. The website will load and be fully functional

### Option 2: Local Server (Recommended)
For testing email functionality and optimal performance:

**Python 3:**
```bash
cd c:\Users\muhammed nihal\Desktop\zevon.in
python -m http.server 8000
```
Then visit: `http://localhost:8000`

**Python 2:**
```bash
python -m SimpleHTTPServer 8000
```

**Node.js (using http-server):**
```bash
npm install -g http-server
http-server
```

---

## Customization Guide

### Update Store Information
Edit the following in `index.html`:
- Email: Search for `zevon.gift@gmail.com`
- Instagram: Search for `_zevon._8`
- Location: Search for `Mukkam, Calicut`

### Change Colors
Edit `:root` variables in `styles.css`:
```css
:root {
    --primary-color: #d4af37;        /* Gold - Main accent */
    --dark-color: #1a1a1a;           /* Dark background */
    --light-color: #f5f5f5;          /* Light background */
    --text-color: #333;              /* Text color */
}
```

### Add Products
In the Products Section (index.html), duplicate a product card:
```html
<div class="product-card">
    <div class="product-image car-frame">
        <i class="fas fa-car"></i>
    </div>
    <h3>Product Name</h3>
    <p>Product description here</p>
    <div class="price-tag">Starting from ₹999</div>
</div>
```

### Modify Fonts
The website uses 'Segoe UI' as the primary font. To change:
1. Edit `body { font-family: ... }` in `styles.css`
2. Add Google Fonts link in `index.html` <head>

---

## Contact Form

The contact form is set up to work with the default email client:
- When submitted, it opens the user's email client
- Recipient: zevon.gift@gmail.com
- Subject and message are pre-filled
- Users still need to confirm and send from their email client

### To Enable Direct Email Submission:
You'll need a backend service (Node.js, PHP, etc.) to handle form submissions. This is optional for a simple portfolio site.

---

## Browser Compatibility
- ✅ Chrome, Firefox, Safari, Edge (Latest versions)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)
- ✅ Responsive down to 320px screens

---

## Performance Tips
1. Images load via FontAwesome (CDN)
2. Minimal external dependencies
3. Optimized CSS and JavaScript
4. Mobile-first responsive design

---

## Deployment Options

### Option 1: Netlify (Free)
1. Push files to GitHub
2. Connect GitHub to Netlify
3. Deploy automatically

### Option 2: Vercel (Free)
1. Upload files to Vercel
2. Auto-deployed instantly

### Option 3: AWS S3 + CloudFront
1. Upload files to S3 bucket
2. Configure CloudFront for CDN
3. Custom domain setup

### Option 4: Traditional Hosting
1. Upload files via FTP to your hosting provider
2. Configure domain pointing

---

## SEO Optimization
The website includes:
- Meta tags for description
- Proper heading hierarchy (H1, H2, H3)
- Semantic HTML structure
- Mobile viewport configuration
- Fast loading times

To improve further:
- Add `robots.txt`
- Create `sitemap.xml`
- Submit to Google Search Console

---

## Technologies Used
- **HTML5** - Semantic markup
- **CSS3** - Modern styling with Grid & Flexbox
- **JavaScript (ES6)** - Vanilla JS (no frameworks)
- **FontAwesome** - Icon library (CDN)
- **Responsive Design** - Mobile-first approach

---

## Support & Maintenance

### Common Issues:
1. **Menu not responsive?** - Check browser zoom and viewport settings
2. **Contact form not working?** - Ensure default email client is configured
3. **Icons not showing?** - Check internet connection for CDN loading

### Regular Maintenance:
- Update products seasonally
- Monitor contact form submissions
- Keep social media links updated
- Review analytics if deployed

---

## Future Enhancements
- [ ] Add shopping cart functionality
- [ ] Product catalog with filters
- [ ] Customer reviews section
- [ ] Blog/News section
- [ ] Newsletter signup
- [ ] Payment gateway integration
- [ ] Order tracking system
- [ ] Customer testimonials carousel

---

## License
This website is created for **Zevon Gifting Store**. All rights reserved.

---

## Created By
Professional Website Design for Zevon

**Last Updated:** February 23, 2026

---

For questions or customizations, contact: **zevon.gift@gmail.com**
