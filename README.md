# Travel Blog

A multi-page travel blog website built from a Figma design. It presents three destinations/articles (Top 5 Beaches, Rio de Janeiro, Pattaya) and includes an FAQ, a contact form and the legal pages (Imprint, Cookie Policy, Privacy Policy).

This is a **school project** (see the Imprint) and serves educational and informational purposes only. It was developed as a team using Git, GitHub and VS Code.

**Tech:** plain HTML and CSS, no JavaScript, no build step.

## Contents

- [Pages](#pages)
- [Features](#features)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Responsive design](#responsive-design)
- [Design](#design)
- [Notes](#notes)
- [Team](#team)

## Pages

| File | Content |
|---|---|
| `index1.html` | Homepage: "Asuncion" hero, Highlights slider, FAQ, contact form |
| `index2.html` | Article "The World's Most Breathtaking Beaches" with the "TOP 5 beach destinations for 2026" slider |
| `index3.html` | Article "Rio de Janeiro in 3 Days" with an embedded YouTube video |
| `index4.html` | Article "Pattaya Pulse" with graphs (rain periods, beach activities, accommodation expenses) |
| `Cookie.html` | Cookie Policy (linked in the footer as "Cookie Preferences") |
| `imprint.html` | Imprint |
| `privacy-policy.html` | Privacy Policy (linked in the contact form) |

All pages share the same frame: `header` (navigation) → content → `footer`. The article pages (`index2` to `index4`) start with the `.begining-site` section (title, intro, info row with date/reading time, author card) and end with "Share with friends".

## Features

- **Navigation:** header with logo, Highlights, FAQ and Contact (anchor links to `index1.html`)
- **Highlights slider (homepage):** 3 slides, controlled by radio buttons and `:has()`, no JavaScript
- **Beach slider (`index2.html`):** 5 overlapping cards with a 3D tilt and hover zoom; on mobile it turns into a slider with dots
- **FAQ:** accordion built with checkboxes, no JavaScript
- **Contact form:** required fields, privacy checkbox, thank-you overlay via `:target`. The form does not send any data.
- **Video section (`.video-location`):** YouTube iframe with a 16:9 aspect ratio
- **Mobile navigation:** fixed icon bar at the bottom (Home, Highlights, FAQ, Contact) up to 767px width
- **Local fonts:** Arima, Palanquin and Palanquin Dark as `woff2` (no Google Fonts request)
- **Favicon:** the logo (`Logo-site.png`) is also used as the favicon

## Project structure

```
travel-blog/
├── index1.html
├── index2.html
├── index3.html
├── index4.html
├── Cookie.html
├── imprint.html
├── privacy-policy.html
├── css/
│   ├── Fonts.css                  Fonts (@font-face)
│   ├── style.css                  Base styles, thank-you overlay
│   ├── Style-footer-header.css    Header and footer
│   ├── nav-bar-responsive.css     Mobile navigation bar
│   ├── hero-animation-homepage.css  Homepage hero
│   ├── slider-homepage.css        Highlights slider
│   ├── FAQ.css                    FAQ accordion
│   ├── Conact.css                 Contact form
│   ├── starter-page-card.css      Article start section and author card
│   ├── page-beaches.css           Texts and lists (index2)
│   ├── slider-beaches.css         Beach slider (index2)
│   ├── rio-text.css               Texts (index3)
│   ├── video.css                  YouTube video (index3)
│   ├── graph.css                  Graphs and texts (index4)
│   ├── protips.css                Pro tips box
│   ├── share-bottom.css           "Share with friends"
│   ├── cookie.css                 Cookie Policy
│   ├── imprint.css                Imprint
│   └── Privacy Policy.css         Privacy Policy
├── assets/
│   ├── img/                       Photos, graphs, logo
│   ├── icons/                     Icons (navigation, social, info row)
│   └── fonts/                     woff2 font files
└── README.md
```

## Getting started

1. Clone the repository:
   ```bash
   git clone [REPOSITORY-URL]
   ```
2. Open the folder in VS Code.
3. Open `index1.html` in your browser (or start it with the VS Code extension "Live Server").

No installation is required.

## Responsive design

Each CSS file contains its own media queries at the end, using two breakpoints:

```css
/* Tablet / smaller desktops */
@media screen and (min-width: 768px) and (max-width: 1440px) { }

/* Mobile */
@media screen and (max-width: 767px) { }
```

For very narrow devices there are a few additional adjustments at max. 374px and 375px (Highlights slider and FAQ). The mobile Figma design is made for a minimum width of 320px. Content is limited to a maximum width of 1440px, while the green bars (header and footer) span the full width.

## Design

- **Colors:** green `#4EA487`, yellow `#F1C953`, brown `#54370D`
- **Fonts:** Arima (headings), Palanquin (body text)
- **Design file:** Figma

## Notes

- **Video:** The Rio video is embedded via a YouTube iframe instead of a local file so that the page loads faster. It comes from a third-party channel. The Privacy Policy mentions embedded content such as YouTube.
- **Imprint:** Name, address, email and phone number are placeholders (Musterstraße, kontakt@beispiel.de). Replace them before a real publication.
- **Contact form:** It is for display only. Submitting it shows the thank-you image, no data is sent.
- **Article details:** The author ("Tamara Wallker"), date, reading time and the "Read" and "Shared" counters are fixed sample texts.
- **Image credits:** [Add sources and licenses for the images and the video]

## Team

- Justin Nichau
- Kai Schirrmacher