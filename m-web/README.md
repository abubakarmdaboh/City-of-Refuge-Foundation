# Hope & Light Foundation - Professional Charity Website

A modern, professional website for a Christian charity organization built with HTML5, CSS3, and JavaScript. This website features responsive design, interactive elements, and best practices inspired by top charity organization websites.

## 🌟 Features

- **Modern Design**: Clean, professional design with trust-building colors and typography
- **Fully Responsive**: Works seamlessly on desktop, tablet, and mobile devices
- **Interactive Elements**: 
  - Animated statistics counters
  - Testimonial slider with auto-advance
  - Smooth scrolling and animations
  - Interactive donation form
  - Story filtering system
  - Mobile-friendly hamburger menu
- **Professional Typography**: Uses Google Fonts (Inter & Playfair Display)
- **Accessibility**: Semantic HTML5 and ARIA labels for better accessibility
- **Optimized Performance**: Efficient CSS and JavaScript for fast loading

## 📁 Project Structure

```
m-web/
├── index.html          # Homepage
├── about.html          # About Us page
├── programs.html       # Programs overview
├── donate.html         # Donation page
├── contact.html        # Contact & Volunteer page
├── stories.html        # Success stories/blog page
├── css/
│   └── style.css       # Main stylesheet
├── js/
│   └── script.js       # Interactive functionality
└── images/             # Image assets (see below)

```

## 🖼️ Images Required

The website references the following images (place them in the `images/` folder):

### Required Images:
- `hero-bg.jpg` - Hero section background (1920x1080 recommended)
- `mission.jpg` - Mission section image (800x600 recommended)
- `about-story.jpg` - About page story section (800x600 recommended)
- `program-food.jpg` - Food Security program (800x600 recommended)
- `program-education.jpg` - Education program (800x600 recommended)
- `program-healthcare.jpg` - Healthcare program (800x600 recommended)
- `program-housing.jpg` - Housing program (800x600 recommended)
- `program-spiritual.jpg` - Spiritual Guidance program (800x600 recommended)
- `program-family.jpg` - Family Support program (800x600 recommended)
- `team-1.jpg` through `team-4.jpg` - Team member photos (400x400 recommended)
- `story-1.jpg` through `story-8.jpg` - Story images (600x400 recommended)

### Image Recommendations:
- Use high-quality, authentic photos
- Ensure images are optimized for web (use tools like TinyPNG)
- Maintain consistent aspect ratios where possible
- Consider using images that represent diverse communities
- All images should be relevant to charity/community work

You can use placeholder services like:
- Unsplash (https://unsplash.com) - Search for "charity", "community", "helping others"
- Pexels (https://pexels.com) - Free stock photos
- Pixabay (https://pixabay.com) - Free images

## 🚀 Getting Started

1. **Clone or download** this repository
2. **Add images** to the `images/` folder (see list above)
3. **Customize content** in HTML files:
   - Update organization name if needed
   - Modify contact information
   - Update statistics and impact numbers
   - Personalize stories and testimonials
4. **Open** `index.html` in a web browser to view the website
5. **Deploy** to your web server when ready

## 🎨 Customization

### Colors
Colors can be customized in `css/style.css` by modifying the CSS variables in `:root`:
```css
:root {
    --primary-color: #2563eb;      /* Main brand color */
    --secondary-color: #10b981;    /* Accent color */
    --accent-color: #f59e0b;       /* Highlight color */
}
```

### Content
- Update all contact information in HTML files
- Modify program descriptions to match your actual programs
- Replace placeholder statistics with real data
- Update team member information and photos

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🔧 Technical Details

- **HTML5**: Semantic markup
- **CSS3**: Modern features including Flexbox, Grid, and CSS Variables
- **JavaScript**: Vanilla JS (no dependencies required)
- **Fonts**: Google Fonts (Inter & Playfair Display)
- **Icons**: Emoji icons (can be replaced with icon fonts if preferred)

## 📝 Notes

- The donation form is a frontend template. You'll need to integrate it with a payment processor (Stripe, PayPal, etc.) for actual donations.
- The contact form is a frontend template. You'll need backend integration to actually send emails.
- All statistics and numbers should be updated with real data from your organization.
- Consider adding Google Analytics or similar tracking for visitor analytics.
- SSL certificate is recommended for security, especially on the donation page.

## 🤝 Support

For questions or customization help, please refer to the code comments or contact your web developer.

## 📄 License

This website template is provided for use by the Hope & Light Foundation. Customize as needed for your organization.

---

**Built with ❤️ for Hope & Light Foundation**

