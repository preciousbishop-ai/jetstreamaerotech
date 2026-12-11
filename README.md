# Jetstream Aerotech website

Static website for [jetstreamaerotech.ng](https://jetstreamaerotech.ng/). The deployable home page is `index.html`; `about.html`, `contact.html`, `styles.css`, and `assets/` live beside it. No build step or package installation is needed.

## Hostinger deployment

The Hostinger Git deployment for this domain should use this repository's `main` branch and deploy the repository root into the domain's `public_html` directory. Hostinger must place `index.html` directly at `public_html/index.html`, with `about.html`, `contact.html`, `styles.css`, and `assets/` at the same level. If the site displays a directory listing, a default Hostinger page, or a 404, check the deployment destination and confirm that `index.html` is at that exact path.

After a push to `main`, check these URLs:

- `https://jetstreamaerotech.ng/`
- `https://jetstreamaerotech.ng/about.html`
- `https://jetstreamaerotech.ng/contact.html`

The earlier `jetstream-aerotech.html` file is a local source mockup and is not part of the deployed site.

## Content to confirm

The Contact page intentionally displays `[ADD APPROVED EMAIL ADDRESS]`. Replace that text with the approved public address and make it a `mailto:` link when the address is provided. Confirm the company description, actual services, regulatory approvals, logo and any published contact details before adding specific claims.
