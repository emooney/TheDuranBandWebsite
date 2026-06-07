# The Duran Band Website

The official website for **The Duran Band** — Maryland's premiere Duran Duran tribute band.

**Live site:** [https://emooney.github.io/TheDuranBandWebsite](https://emooney.github.io/TheDuranBandWebsite)

---

## About the Band

The Duran Band captures the iconic sound and style of the quintessential mid-1980s new wave legends. From the synth-driven hooks to the fashion-forward stage presence, the band delivers high-energy, note-for-note renditions spanning Duran Duran's catalogue from *Planet Earth* to *(Reach Up For The) Sunrise*.

**Band members:**
- Eric Mooney — Lead Vocals
- Lisa Bivona — Lead Vocals
- Jeff Wolinsky — Bass
- Armando — Guitar
- Ron West — Keyboard
- George Mexis — Drums

**Booking:** [sy@gettingthegig.com](mailto:sy@gettingthegig.com)

Photos by Larry Wisherd.

---

## Tech Stack

| Layer       | Technology                                         |
|------------|-----------------------------------------------------|
| Structure  | Static HTML5                                        |
| Styling    | Vanilla CSS with CSS custom properties (variables)  |
| Scripts    | Vanilla JavaScript (ES5-compatible)                 |
| Fonts      | Google Fonts — Orbitron & Montserrat                |
| Images     | JPEG (live photos), lazy-loaded via IntersectionObserver |

---

## Project Structure

```
├── index.html          # Single-page site (all sections)
├── css/
│   └── styles.css      # Complete stylesheet — themes, layout, animations
├── js/
│   └── main.js         # Mobile menu, smooth scroll, reveal animations, lazy load
├── images/
│   ├── logo.jpg
│   ├── hero-bg.jpg
│   ├── shows-bg.jpg
│   ├── DuranBand0–65.jpeg   # Live performance gallery (65+ images)
│   ├── gallery-1–8.jpg      # Promo gallery images
│   ├── band-logo.jpg
│   ├── band-promo.jpg
│   └── video-thumb.jpg
├── hubcity/
│   └── *.jpeg          # Additional Hub City Vinyl live photos
└── README.md
```

---

## Features

- **Fully responsive** — mobile-first with hamburger navigation
- **Smooth scrolling** anchor links with header offset
- **Scroll-aware header** — solid on scroll, gradient on top
- **Reveal animations** — gallery items and show cards fade in via IntersectionObserver
- **Lazy loading** — below-the-fold gallery images load as they enter viewport
- **Scroll-to-top button** — appears after scrolling down 400px
- **Social links** — Facebook, YouTube, Instagram (SVG icons inline)
- **Show cards** — upcoming gig listings with date blocks
- **Video placeholder** — ready for future YouTube embed integration
- **Dark synthwave aesthetic** — magenta (`#6b1a4a`) and gold accents on dark backgrounds

---

## Color Palette

| Token                | Hex       | Usage                       |
|---------------------|-----------|-----------------------------|
| `--color-primary`   | `#6b1a4a` | Primary magenta accent      |
| `--color-primary-dark` | `#4a1033` | Header/nav gradient      |
| `--color-primary-light`| `#9c2d6e` | Hover states, gradients  |
| `--color-accent`    | `#c93b82` | Buttons, highlights         |
| `--color-gold`      | `#d4a843` | Subtle accents              |

---

## Local Development

No build step required. Just open `index.html` in a browser, or serve locally:

```bash
# Python 3
python -m http.server 8000

# Node.js (npx)
npx serve .

# PHP
php -S localhost:8000
```

Then open [http://localhost:8000](http://localhost:8000).

---

## Deployment

This is a static site. Deploy anywhere that hosts HTML/ CSS/ JS:

- **GitHub Pages** (current) — push to `main`, enable Pages in repo settings
- **Netlify** — drag-and-drop the folder, or connect Git
- **Vercel** — `vercel --prod`
- **Cloudflare Pages** — connect repo or upload
- **Traditional hosting** — FTP/SFTP the files to any web server

---

## Browser Support

- Chrome / Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile Safari (iOS)
- Chrome for Android

Requires IntersectionObserver support (all modern browsers; falls back gracefully).

---

## License

© 2026 The Duran Band. All rights reserved. For fans, by fans.

---

*"Would you like to book The Duran Band at your venue or next corporate, private, festival, or concert event? We'd love to bring the 80s to your stage!"*
