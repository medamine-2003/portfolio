# IT Portfolio Website Template

A stunning, modern portfolio website template designed for IT professionals and developers. Built with HTML, CSS, and vanilla JavaScript — no build step required.

## Features

- Dark theme with vibrant accent colors
- Fully responsive design
- Smooth scroll navigation
- Animated typewriter effect
- Project filtering system
- Animated skill progress bars
- Contact form with validation
- Glass-morphism effects
- Intersection Observer animations

## Quick Start

1. Open `index.html` in your browser
2. Customize the content (see below)
3. Deploy to your hosting provider

## Customization Guide

### Personal Information

**1. Update the title and meta (index.html)**
```html
<title>Your Name — Your Title</title>
<meta name="description" content="Your description">
```

**2. Hero Section**
```html
<p class="hero-greeting">Hello, I'm</p>
<h1 class="hero-name">Your Name</h1>
```
Edit the typewriter phrases in `script.js`:
```javascript
const phrases = [
    'Full Stack Developer',  // Change these
    'UI/UX Enthusiast',
    'Problem Solver'
];
```

**3. Code Window (Hero)**
Update the code snippet in the hero with your real info:
```html
<span class="code-property">name</span><span class="code-operator">:</span> <span class="code-string">"Your Name"</span>
```

### About Section

Edit the content in the About section and update the highlight numbers:
```html
<div class="highlight-item">
    <span class="highlight-number" data-count="50">0</span>
    <span class="highlight-label">Projects Completed</span>
</div>
```

### Experience Timeline

Update each timeline item:
```html
<span class="timeline-date">2022 — Present</span>
<h3 class="timeline-title">Your Title</h3>
<span class="timeline-company">Company Name</span>
<p class="timeline-description">Description...</p>
```

### Projects

Update project cards with your work:
```html
<article class="project-card" data-category="fullstack">
    <!-- Update: image, title, description, tags, links -->
</article>
```

Categories: `frontend`, `fullstack`, `backend`

### Skills

Update skill percentages in the HTML:
```html
<div class="skill-fill" data-progress="95"></div>
```

### Contact Information

Update contact links:
```html
<a href="mailto:your.email@example.com" class="contact-link">
    <i data-lucide="mail"></i>
    <span>your.email@example.com</span>
</a>
<a href="#" class="contact-link">
    <i data-lucide="map-pin"></i>
    <span>Your City, Country</span>
</a>
```

Update social links:
```html
<a href="#" class="social-link" title="GitHub">
    <i data-lucide="github"></i>
</a>
```

### Adding Your Photo

Replace the placeholder in the About section:
```html
<div class="image-placeholder">
    <img src="your-photo.jpg" alt="Your Name">
</div>
```

### Styling Customization

Edit `styles.css` to customize:

**Colors (CSS Variables)**
```css
:root {
    --accent-primary: #6366f1;  /* Main accent color */
    --accent-secondary: #22d3ee;  /* Secondary accent */
    --bg-primary: #0a0a0f;  /* Background color */
}
```

**Fonts**
Import from Google Fonts and update:
```css
--font-heading: 'Space Grotesk', sans-serif;
--font-body: 'Inter', sans-serif;
--font-mono: 'JetBrains Mono', monospace;
```

## Deployment

### Static Hosting
This template works on any static hosting:
- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages

### GitHub Pages
1. Push to a GitHub repository
2. Go to Settings > Pages
3. Select your branch
4. Your site will be live at `username.github.io/repo-name`

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

Free to use for personal and commercial projects.

---

Built with ❤️ for developers, by developers.
