# Mozilla Splash Page

A responsive, Mozilla-inspired promotional splash page built with **pure HTML5 and CSS3**, showcasing semantic markup, responsive layout techniques, and accessible multimedia elements from the [MDN Multimedia and Embedding](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding) module.

## Highlights

- **Pure HTML5 & CSS3**: Built without JavaScript or external CSS frameworks.
- **Mozilla-Inspired Visual Identity**: High-contrast black borders, offset shadows, vibrant Mozilla red, Firefox orange, cobalt blue, neon lime, and cyan accents paired with `Zilla Slab` and `Plus Jakarta Sans`.
- **Responsive Layout**: Built with CSS Grid, Flexbox, CSS custom properties (`:root`), and responsive breakpoints for desktop, tablet (`<= 960px`), and mobile (`<= 640px`).
- **Accessible Multimedia**:
  - Responsive `<img>` elements with explicit dimensions, `loading="lazy"` on gallery cards, descriptive `alt` text, and semantic `<figure>` / `<figcaption>` wrappers.
  - Embedded HTML5 `<video>` with `controls`, `poster`, `preload="metadata"`, multiple `<source>` formats (`.webm` and `.mp4`), English WebVTT `<track>` captions (`assets/captions.vtt`), download fallback content, and an expandable `<details>` transcript.
- **CSS-Only Motion & Decoration**: Floating geometric shapes in the hero section, hover transitions, subtle entrance animations, and `@media (prefers-reduced-motion: reduce)` support.

## Page Sections

1. **Navigation Bar** — `moz://a` wordmark, internal anchor links (`About`, `Innovation`, `Community`), and an `Explore Mozilla` button.
2. **Hero Section** — `"The Internet is for Everyone."` headline, mission intro, action buttons (`Discover Mozilla`, `Watch Our Story`), hero illustration, and floating CSS geometric shapes.
3. **Image Gallery (`#innovation`)** — Four-card asymmetric CSS Grid featuring Mozilla Firefox, Mozilla Community & Events, Open-Source Technology, and Internet & Digital Freedom.
4. **Video Section (`#community`)** — `"A Better Internet Starts With Us."` featuring the embedded HTML5 video player and transcript.
5. **About Mozilla (`#about`)** — Three-pillar overview covering Privacy By Default, Openness & Choice, and Open-Source Philosophy.
6. **Footer** — `moz://a` branding, social links, copyright notice, and `"Made for a better internet."`

## Project Structure

```text
splashpage/
├── index.html
├── style.css
├── README.md
└── assets/
    ├── captions.vtt
    ├── favicon.svg
    ├── gallery-community.jpg
    ├── gallery-firefox.jpg
    ├── gallery-freedom.jpg
    ├── gallery-opensource.jpg
    ├── hero-illustration.jpg
    ├── mozilla-open-web.mp4
    ├── mozilla-open-web.webm
    └── video-poster.png
```

## Running Locally

Serve the project over a local HTTP server so `<track>` WebVTT captions load properly without `file://` CORS restrictions:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.
