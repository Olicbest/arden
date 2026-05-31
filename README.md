# Arden Supply Commerce

Arden Supply Commerce is a static one-page marketing site for a fictional commerce operating platform. The page presents the product, platform capabilities, workflow story, performance metrics, and a private demo request form in a polished responsive layout.

## Features

- Responsive single-page landing experience
- Fixed glass-style navigation with anchor links
- Animated product dashboard mockup in the hero section
- Marquee capability band and scroll reveal effects
- Custom pointer glow with magnetic button interactions
- Demo request form with front-end success feedback
- Lightweight Node.js static preview server

## Tech Stack

- HTML
- CSS
- Vanilla JavaScript
- Node.js, only for local preview

There are no package dependencies and no build step.

## Project Structure

```text
.
|-- index.html    # Markup and page content
|-- styles.css    # Visual design, layout, responsive rules, and animations
|-- script.js     # Cursor effects, reveal animations, scroll state, and form feedback
|-- server.mjs    # Minimal local static file server
`-- README.md     # Project documentation
```

## Getting Started

You can run the site with the included Node.js preview server:

```bash
node server.mjs
```

Then open:

```text
http://127.0.0.1:4177
```

You can also open `index.html` directly in a browser because the project is fully static. The page loads the Inter font from Google Fonts, so an internet connection is needed for the intended typography.

## Editing

- Update copy, links, sections, metrics, and form fields in `index.html`.
- Adjust the color system, spacing, layout, animations, and responsive behavior in `styles.css`.
- Change interaction behavior in `script.js`.
- Change the local preview port in `server.mjs` by editing the `port` constant.

## Form Behavior

The demo form does not submit to a backend service. On submit, `script.js` prevents the default browser action, shows temporary success text on the button, then resets the form. To collect real submissions, connect the form to a backend endpoint, serverless function, or third-party form service.

## Deployment

Deploy the static files to any static hosting provider, such as Netlify, Vercel, GitHub Pages, Cloudflare Pages, or an object storage bucket configured for static websites.

For production hosting, `index.html` is the entry file. The Node.js server is only a local preview helper and is not required in production.
