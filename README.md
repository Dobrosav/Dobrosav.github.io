# Dobrosav.github.io

**Personal portfolio website** hosted on **GitHub Pages** at [dobrosav.github.io](https://dobrosav.github.io).

Showcases projects, technical skills, and experience as a **Backend & Full-Stack Engineer** with focus on Java, C#, TypeScript, distributed systems, and developer tooling.

## Features

- **Responsive Design**: Works on all device sizes
- **Project Showcase**: Featured repositories with tech stack badges
- **Skills Matrix**: Visual tech stack (Java, Spring, C#, .NET, TypeScript, React, Electron, Python, SQL, Kafka, Docker, etc.)
- **Contact Links**: LinkedIn, GitHub, Email
- **Dark Theme**: Modern dark UI with accent colors
- **Single File**: Pure HTML/CSS/JS — no build step required

## Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Custom properties, Flexbox/Grid, animations
- **Vanilla JavaScript** — Typing animation, smooth scroll
- **GitHub Pages** — Free static hosting
- **Google Fonts** — Inter, JetBrains Mono, etc.
- **Shields.io** — Dynamic badges for tech stack

## Project Structure

```
Dobrosav.github.io/
├── index.html                    # Main portfolio page
├── profile.jpg                   # Profile photo
├── Dobrosav_Vlašković_Resume.pdf # Downloadable CV
├── google0612d33c71a0b2e4.html   # Google Search Console verification
└── README.md
```

## Deployment

Automatically deployed via **GitHub Pages**:

1. Push to `main` branch
2. GitHub Pages serves `index.html` from root
3. Available at `https://dobrosav.github.io`

### Custom Domain (Optional)

To use a custom domain:
1. Add `CNAME` file with domain name
2. Configure DNS (A records to GitHub Pages IPs)
3. Enable "Enforce HTTPS" in repo settings

## Local Development

Simply open `index.html` in a browser, or serve locally:

```bash
# Python 3
python -m http.server 8000

# Node.js (if available)
npx serve .

# PHP
php -S localhost:8000
```

Then visit `http://localhost:8000`.

## Customization

### Update Content

Edit `index.html` directly:
- **Hero section**: Name, title, tagline
- **Skills table**: Add/remove technologies
- **Featured projects**: Update links, descriptions, badges
- **Contact links**: Update URLs

### Styling

CSS variables in `<style>` section:
```css
:root {
  --primary: #58a6ff;      /* Blue accent */
  --bg: #0d1117;           /* GitHub dark background */
  --fg: #e6edf3;           /* Primary text */
  --muted: #8b949e;        /* Secondary text */
  --border: #30363d;       /* Borders */
  --card: #161b22;         /* Card background */
}
```

### Fonts

Google Fonts imports in `<head>`:
- **Inter** — UI text
- **JetBrains Mono** — Code snippets
- **Fira Code** — Typing animation

## Performance

- **No JavaScript frameworks** — minimal JS (~2 KB)
- **Inline CSS** — no render-blocking requests
- **Optimized images** — WebP recommended for profile photo
- **GitHub Pages CDN** — global edge caching

## SEO

- Semantic HTML5 (`<header>`, `<main>`, `<section>`, `<footer>`)
- Meta tags: description, viewport, theme-color
- Open Graph tags for social sharing
- Structured data (JSON-LD) for Person schema
- `google-site-verification` for Search Console

## License

MIT — Feel free to fork and adapt for your own portfolio.

---

*Backend Engineer portfolio — clean, fast, dependency-free.*