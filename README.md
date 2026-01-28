# The Through-Line Project Website

A professional website for The Through-Line Project - a media company exploring the connections between business, technology, and policy.

## Quick Start

1. Open `index.html` in a web browser to view the site
2. For development, use a local server (e.g., `python -m http.server 8000`)

## Structure

```
TheThroughLine/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styles
├── js/
│   └── main.js         # Interactivity
└── assets/
    ├── images/
    │   ├── team/       # Team member photos
    │   ├── content/    # Thumbnails for podcasts, articles, videos
    │   └── logos/      # Brand assets
    ├── videos/         # Video files
    └── podcasts/       # Audio files
```

## Customization Guide

### Adding Images

Replace the placeholder elements with actual images:

**Hero Background:**
```html
<!-- In index.html, find .hero-background and add: -->
<img src="assets/images/hero-bg.jpg" alt="Hero background">
```

**About Section Image:**
```html
<!-- Replace the .image-placeholder in about section with: -->
<img src="assets/images/about-image.jpg" alt="About The Through-Line Project">
```

**Team Photos:**
```html
<!-- Replace each team member's .image-placeholder with: -->
<img src="assets/images/team/member-1.jpg" alt="Team member name">
```

**Content Thumbnails:**
```html
<!-- Replace each content card's .image-placeholder with: -->
<img src="assets/images/content/podcast-1.jpg" alt="Episode title">
```

### Recommended Image Sizes

- Hero background: 1920x1080px
- About image: 800x600px
- Team photos: 400x400px (square)
- Content thumbnails: 640x400px (16:10 ratio)

### Adding Team Members

Copy this template and add it to the `.team-grid` section:

```html
<div class="team-card">
    <div class="team-image">
        <img src="assets/images/team/new-member.jpg" alt="Name">
    </div>
    <div class="team-info">
        <h3 class="team-name">Full Name</h3>
        <span class="team-role">Role / Title</span>
        <p class="team-bio">
            Brief bio about this team member.
        </p>
        <div class="team-social">
            <a href="https://linkedin.com/in/username" class="social-link" aria-label="LinkedIn">
                <!-- LinkedIn SVG icon -->
            </a>
        </div>
    </div>
</div>
```

### Adding Content Items

Copy this template for new content:

```html
<article class="content-card" data-category="podcast">
    <div class="card-media">
        <img src="assets/images/content/your-image.jpg" alt="Title">
        <span class="card-badge">Podcast</span>
        <div class="play-overlay">
            <svg viewBox="0 0 24 24" fill="currentColor">
                <polygon points="5 3 19 12 5 21 5 3"></polygon>
            </svg>
        </div>
    </div>
    <div class="card-content">
        <span class="card-date">Month Year</span>
        <h3 class="card-title">Your Episode Title</h3>
        <p class="card-excerpt">
            Description of the content...
        </p>
        <div class="card-meta">
            <span class="duration">45 min</span>
            <a href="your-link" class="card-link">Listen Now</a>
        </div>
    </div>
</article>
```

**Categories:** Use `data-category="podcast"`, `data-category="article"`, or `data-category="video"`

### Updating Social Links

Find the social links in the footer and team cards, then update the `href` attributes:

```html
<a href="https://twitter.com/yourhandle" class="social-link">
<a href="https://linkedin.com/company/yourcompany" class="social-link">
<a href="https://instagram.com/yourhandle" class="social-link">
<a href="https://youtube.com/@yourchannel" class="social-link">
```

### Updating Platform Links

In the footer, update links to your actual platforms:

```html
<li><a href="https://yoursubstack.substack.com" target="_blank">Substack</a></li>
<li><a href="https://open.spotify.com/show/yourshow" target="_blank">Spotify</a></li>
<li><a href="https://podcasts.apple.com/podcast/yourpodcast" target="_blank">Apple Podcasts</a></li>
<li><a href="https://youtube.com/@yourchannel" target="_blank">YouTube</a></li>
```

### Newsletter Integration

The newsletter form currently simulates submission. To connect to a real service:

1. **Substack:** Replace the form with Substack's embed code
2. **Mailchimp:** Update the form action URL and add required hidden fields
3. **Custom API:** Modify `initNewsletterForm()` in `js/main.js`

### Color Customization

Edit CSS variables in `css/styles.css`:

```css
:root {
    /* Background colors */
    --color-bg-primary: #FAF9F6;    /* Main background */
    --color-bg-secondary: #F5F4F0;  /* Section backgrounds */

    /* Accent colors */
    --color-accent-primary: #C4A77D;   /* Gold accent */
    --color-accent-secondary: #8B7355; /* Darker accent */
}
```

## Deployment

### GitHub Pages
1. Push to GitHub
2. Go to Settings > Pages
3. Select branch and save

### Netlify
1. Connect your repository
2. Deploy settings are automatic for static sites

### Vercel
1. Import your repository
2. Framework preset: Other
3. Deploy

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

All rights reserved - The Through-Line Project
