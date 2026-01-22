# CWatson Creative - Professional Portfolio Website

A stunning, modern portfolio website for CWatson Creative showcasing photography and videography work in Adelaide.

## Features

- **Dark Sophisticated Theme**: Black background with elegant gold accents
- **Masonry Portfolio Gallery**: Pinterest-style grid layout for photos
- **Smooth Animations**: Professional scroll effects and transitions
- **Responsive Design**: Perfect on all devices
- **Contact Form**: Easy inquiry system
- **Social Media Integration**: Instagram and Facebook links

## Design Elements

### Color Scheme
- Primary: Black (#0A0A0A)
- Accent: Gold (#D4AF37)
- Text: White/Gray
- Sophisticated, high-end aesthetic

### Typography
- Headings: Cormorant Garamond (elegant serif)
- Body: Montserrat (modern sans-serif)

## Sections

1. **Hero** - Full-screen landing with call-to-action
2. **Portfolio** - Masonry grid gallery (12 placeholder spots)
3. **About** - Bio and stats
4. **Services** - 6 service offerings
5. **Contact** - Form and contact methods
6. **Footer** - Social links and info

## Adding Portfolio Photos

The gallery has 12 placeholder spots ready for real photos from Instagram.

### To Add Photos:

1. **Save photos** in the `cwatson-creative` folder
2. **Replace placeholders** in `index.html`:

```html
<!-- Replace this: -->
<div class="masonry-item placeholder">
    <div class="placeholder-content">
        <span class="placeholder-icon">📷</span>
        <p>Photo 1</p>
    </div>
</div>

<!-- With this: -->
<div class="masonry-item">
    <img src="photo1.jpg" alt="Description">
</div>
```

3. **Remove the yellow note** banner once photos are added

### Photo Recommendations:
- Size: 1200px on longest side
- Format: JPG or PNG
- Aspect ratios: Mix of portrait, landscape, and square
- Optimized for web (compress to 200-500KB)

## Customization

### Update Contact Information
- Email: `hello@cwatsoncreative.com`
- Phone: `0400 000 000`
- Instagram: `@cwatson.creative`

### Modify Services
Edit the services section in `index.html` to match actual offerings.

### Change Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --gold: #D4AF37;
    --bg-dark: #0A0A0A;
}
```

## Local Development

Simply open `index.html` in a modern web browser.

For a local server:
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server
```

## Deployment Options

### Vercel (Recommended)
1. Push to GitHub
2. Import repository in Vercel
3. Deploy automatically

### Netlify
1. Drag and drop folder
2. Or connect GitHub repository

### GitHub Pages
1. Enable in repository settings
2. Deploy from main branch

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Technology Stack

- HTML5
- CSS3 (Grid, Flexbox, Animations)
- Vanilla JavaScript
- Google Fonts (Cormorant Garamond, Montserrat)

## License

© 2026 CWatson Creative. All rights reserved.

---

## Next Steps

1. Add real portfolio photos from Instagram
2. Update contact information
3. Customize services and about section
4. Deploy to hosting platform
5. Share with clients!

**Portfolio URL**: Coming soon after deployment
