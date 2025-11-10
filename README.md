# Cliplyst Agency Website Clone

A modern, responsive agency website inspired by Cliplyst.agency, featuring professional video editing and digital services.

## Features

✨ **Modern Design**
- Clean and professional UI/UX
- Gradient accents and smooth animations
- Fully responsive for all devices

🎨 **Sections Included**
- Hero section with call-to-action
- Services showcase (6 services)
- Process workflow (4 steps)
- Portfolio gallery
- Statistics counter
- About section
- Contact form
- Professional footer

⚡ **Interactive Elements**
- Smooth scrolling navigation
- Animated counters for statistics
- Hover effects on cards and buttons
- Mobile-friendly hamburger menu
- Intersection Observer animations
- Parallax effects

## Quick Start

1. Open the project folder:
   ```
   cd cliplyst-clone
   ```

2. Open `index.html` in your browser:
   - Double-click the file, or
   - Right-click and choose "Open with" your preferred browser, or
   - Use a local server (recommended):
     ```
     python -m http.server 8000
     ```
     Then visit `http://localhost:8000`

## File Structure

```
cliplyst-clone/
├── index.html      # Main HTML structure
├── styles.css      # All styling and responsive design
├── script.js       # Interactive functionality
└── README.md       # This file
```

## Customization

### Change Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --primary-color: #6366f1;      /* Main brand color */
    --secondary-color: #8b5cf6;    /* Accent color */
    --text-dark: #1f2937;          /* Dark text */
    --text-light: #6b7280;         /* Light text */
}
```

### Update Content
- **Company Name**: Search for "Mediomate" in `index.html` and replace
- **Services**: Edit the service cards in the services section
- **Contact Info**: Update email, phone, and address in the contact section
- **Social Links**: Add your social media URLs in the footer

### Add Images/Videos
Replace placeholder elements with real content:
- Hero video: Replace `.video-placeholder` with an embedded video
- Portfolio items: Add images to `.portfolio-image` divs
- About image: Replace `.about-placeholder` with a real image

## Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

## Technologies Used

- HTML5
- CSS3 (with CSS Grid & Flexbox)
- Vanilla JavaScript
- Google Fonts (Inter)
- SVG Icons

## Performance Features

- Optimized animations
- Lazy loading support
- Intersection Observer API
- Smooth scrolling
- Minimal dependencies

## Responsive Breakpoints

- Desktop: 1024px+
- Tablet: 768px - 1023px
- Mobile: < 768px

## Future Enhancements

Consider adding:
- Backend integration for contact form
- CMS for easy content management
- Blog section
- Client testimonials slider
- Video lightbox/modal
- Real images and videos
- Analytics integration
- SEO optimization

## License

Free to use for your company. Customize as needed.

## Support

For questions or issues, contact your development team.

---

**Built with ❤️ for your company**
