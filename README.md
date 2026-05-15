# Miles and Mornings

A travel blog prototype built with **React + Vite + Tailwind CSS v3**. Includes destination guides, travel tips, booking resources, and full AdSense-ready legal pages.

## Tech stack

- React 19
- Vite
- Tailwind CSS 3.4
- PostCSS + Autoprefixer

## Getting started

```bash
npm install
npm run dev
```

Open the local URL printed in the terminal (usually `http://localhost:5173`).

## Available scripts

```bash
npm run dev       # start the dev server with HMR
npm run build     # build for production into dist/
npm run preview   # preview the production build locally
```

## Project structure

```
.
├── index.html
├── src/
│   ├── main.jsx        # React entry point
│   ├── App.jsx         # All pages and components
│   └── styles.css      # Tailwind directives + base styles
├── tailwind.config.js
├── postcss.config.js
└── vite.config.js
```

## Pages

- **Home** — hero, popular destinations, sustainable travel, featured posts
- **Destinations** — searchable country grid grouped by region (with flag emojis)
- **All Travel Blogs** — filterable post grid by region
- **Destination page** — country landing page with related posts
- **Travel Tips** — trip planning + sustainable travel sections
- **Where to Stay** — booking-focused mega menu
- **Where we book** — affiliate booking resources
- **Post detail** — long-form article layout with sidebar checklist
- **About** — brand intro and AdSense readiness note
- **Monetization** — business model overview

## AdSense-ready legal pages

- **Privacy Policy** — GDPR + CCPA, Google AdSense, Google Analytics, cookies
- **Terms of Use** — usage rights, intellectual property, liability
- **Disclaimer** — accuracy, affiliate, advertising, sponsored content
- **Cookie Policy** — types of cookies, third-party cookies, opt-out links
- **Editorial Policy** — content standards, fact-checking, corrections
- **Contact** — multiple emails, FAQs, and a contact form

## Customization checklist before going live

- Replace placeholder emails (`hello@milesandmornings.com`, etc.) with your real domain emails
- Replace example postal address note in the contact page
- Update brand name and tagline in `App.jsx` (`SITE` constant) if needed
- Replace stock images in `imagePool` with your own images
- Add real Google AdSense and analytics scripts in `index.html` after approval

## License

Private project — all rights reserved.
