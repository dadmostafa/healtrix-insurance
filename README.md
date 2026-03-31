# Healtrix Insurance Hub

A clean, static HTML/CSS/JS website for Healtrix Insurance — built from scratch and ready to deploy to Firebase Hosting or any static host.

## Project Structure

```
healtrix/
├── index.html       # Main page
├── css/
│   └── style.css    # All styles
├── js/
│   └── main.js      # Navbar, FAQ accordion, form, animations
└── images/          # Place any local images here
```

## Features

- Responsive navbar with mobile hamburger menu
- Hero section with CTA buttons
- Insurance plan cards (ACA, Vision, Dental)
- Partner logo marquee (auto-scrolling)
- FAQ accordion
- Contact form with validation
- Scroll reveal animations
- Fully responsive (mobile, tablet, desktop)

## Getting Started

1. Clone the repo
2. Open `index.html` in your browser — no build step needed
3. Edit content in `index.html`, styles in `css/style.css`, and logic in `js/main.js`

## Deploying to Firebase Hosting

```bash
npm install -g firebase-tools
firebase login
firebase init hosting   # set public directory to "." or your folder
firebase deploy
```

## Contact Form

The form currently shows a success message on submit. To actually send emails, integrate one of:
- [Formspree](https://formspree.io) — just change the form `action`
- [EmailJS](https://emailjs.com) — add their SDK and a few lines in `main.js`
- Firebase Functions — for a fully custom backend

## Tech Stack

- HTML5, CSS3 (custom properties, grid, flexbox)
- Vanilla JavaScript (no frameworks)
- Google Fonts: Fraunces + DM Sans
