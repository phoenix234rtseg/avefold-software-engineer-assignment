# AveFold Software Engineer Assignment

A responsive developer portfolio for Sohail, built as a single-page website with HTML, CSS and vanilla JavaScript.

## Overview

The portfolio presents a professional profile, technical skills, hackathon experience, featured projects and achievements in a compact, accessible format.

## Problem statement

Recruiters and collaborators need a clear way to review a developer’s experience and projects across desktop and mobile devices. This portfolio brings that information together on one responsive page.

## Key features

- Responsive navigation and layouts for desktop, tablet and mobile
- Grouped technical skills, hackathon experience and achievements
- Featured projects for ClearBon, TripSync and RVM
- Light and dark themes with the preference saved in localStorage
- Contact links and a copy-email button with a status notification
- Keyboard-accessible controls and reduced-motion support

## Technology stack

- HTML5 for page structure
- CSS for styling, themes and responsive layouts
- Vanilla JavaScript for theme persistence and clipboard interaction

No external libraries or build tools are required.

## Project architecture

```text
.
├── index.html   # Page content, styles and scripts
├── README.md    # Project documentation
└── .gitignore   # Local and generated files excluded from Git
```

## Installation and running

Clone or download the repository, then open `index.html` in a browser. No installation is required.

For a local HTTP server, run the following command from the project directory if Python 3 is installed.

```sh
python -m http.server 8000
```

Open `http://localhost:8000` in your browser. Stop the server with Ctrl+C. Clipboard access is generally available on localhost, with a fallback for browsers that restrict it.

## Environment configuration

No environment variables or credentials are required.

## Screenshots

No screenshots are currently included.
