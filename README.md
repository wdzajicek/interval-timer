# Interval Timer & Stopwatch

A minimal, zero-dependency, mobile-first **Interval Timer & Stopwatch** Progressive Web App (PWA) built with semantic HTML5, modern CSS (`clamp()`, `light-dark()`, variable fonts), and vanilla JavaScript ES Modules.

## Features

- **Dual Tool Modes:** Switch seamlessly between **Interval Timer** (default) and **Stopwatch** from the menu drawer.
- **Interval Timer Mode:**
  - Configurable **Pre-Timer Countdown** with a smooth red-to-yellow-to-green color gradient and per-second swell animation (respects `prefers-reduced-motion`).
  - Configurable **Main Timer Duration** (hours, minutes, and seconds) with dynamic fluid font scaling (`clamp()`) tailored to active time units.
  - **Single Run** or **Continuous Loop** playback modes with clean, zero-flash phase transitions.
- **Stopwatch Mode:**
  - High-precision elapsed time tracking with **Start / Stop / Resume** and **Lap / Reset** controls.
  - Live active lap counter displayed beneath the overall elapsed timer.
  - Vertically scrolling 3-column lap history table (**Lap**, **Lap Time**, **Overall Time**) that stays contained within a fixed viewport without page scrolling.
- **Installable Offline PWA:**
  - Includes a Web App Manifest (`manifest.webmanifest`) and Cache Storage Service Worker (`sw.js`) for full offline use and standalone home-screen installation.
  - Uses the **Screen Wake Lock API** to keep the screen awake while a timer or stopwatch is actively running.
  - Persists user settings locally via `localStorage`.
- **Accessibility & Theming:**
  - Built to meet **WCAG 2.1 Level AA** standards with semantic landmarks, native `<dialog>` focus management, high-contrast colors, keyboard-accessible scroll regions, and screen-reader status announcements.
  - Supports **System Default**, **Light**, and **Dark** themes via CSS `light-dark()`.

## Project Structure

```text
├── .github/
│   └── workflows/
│       └── deploy.yml        # GitHub Actions workflow for GitHub Pages
├── assets/
│   └── fonts/
│       └── Roboto-subset.ttf # Subsetted variable font for fast loading & tabular numerals
├── .nvmrc                    # Pinned Node.js version
├── index.html                # App markup, PWA links, and settings dialog
├── style.css                 # Responsive fluid typography, themes, and standalone layout
├── app.js                    # Interval timer, stopwatch, wake lock, and state logic
├── manifest.webmanifest      # PWA install metadata and icons
├── sw.js                     # Offline service worker cache
├── favicon.svg               # Hourglass vector icon
└── README.md
```

## Local Development

Because the app uses ES Modules (`type="module"`) and a Service Worker (`sw.js`), serve the root directory over HTTP on `localhost` rather than opening `index.html` directly via `file://`:

Run `npm install` to install the only devDependency (`serve`) for quick and easy local previews with the `start` script:

```bash
npm i
npm start
```

Or skip the install and run `serve` via npx:

```bash
npx serve -l 3000 .

```

Or with Python:

```bash
python3 -m http.server 3000

```

Then open `http://localhost:3000` in your browser.

## Deployment

Pushes to the `master` branch automatically deploy the static site to **GitHub Pages** via `.github/workflows/deploy.yml`.

## License

MIT
