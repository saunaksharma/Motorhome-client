# Motorhome Adventures

The website and content admin for **Motorhome Adventures**, an Indian motorhome and caravan maker that also runs motorhome tours. Built for a client through my agency, from the client's Canva design.

**Live:** https://motorhome.co.in

The main goal was that the client can change everything on the site without a developer. Payload CMS runs inside the Next.js app, so the public site and the admin panel (`/admin`) are one project.

## What's in it

**Public site** (`src/app/(frontend)`)
- Home: hero carousel, featured caravans and tours, innovations, reviews, a tips accordion and a "dream big" call to action
- Caravans, tours and innovations (custom vehicles), each with a filterable list page and a detail page
- Gallery, blog with categories, about, contact, and a "build your own" page that shows past custom builds and leads to the enquiry form
- Pages the client creates in the admin are served at `/[slug]`
- Enquiry, review and newsletter forms
- SEO: page titles and descriptions from the CMS, a sitemap with real last-edited dates, and permanent redirects from the old site's addresses (PHP, WordPress, .html, .asp) so Google results keep working (`oldSiteRedirects.ts`)

**Admin** (`src/collections`, `src/globals`)
- 18 collections: caravans, tours, innovations, features, filter options, hero slides, galleries, blog articles and categories, tips, reviews, review submissions, enquiries, subscribers, pages, media and users
- Site-wide settings: header, footer, homepage, about page, business details, video showcase
- An SEO tab on every page type, with buttons that fill in the Google title, description and image from the page's own content
- CSV export of enquiries and subscribers (for the client's email tool)
- Custom admin pieces: a welcome screen, logo and a feature tick-list field

**Forms and email** (`src/hooks/formProtection.ts`)
- A hidden honeypot field rejects bot submissions
- Every new enquiry is emailed to the address set in Business Details, through SMTP (nodemailer). If email fails, the enquiry is still saved

**Media:** uploads go to Cloudflare R2 (S3-compatible) when a bucket is configured, otherwise to a local folder. Large photos upload straight from the browser to storage.

## Tech stack

Next.js 16 (App Router), React 19, TypeScript, Payload CMS 3, PostgreSQL, Tailwind CSS 4, Cloudflare R2, nodemailer.

## Hosting

Runs on an Ubuntu VPS. Config files are in `deploy/`:
- `motorhome.service`: systemd service for `next start`
- `Caddyfile`: Caddy reverse proxy with automatic HTTPS
- `deploy.sh`: uploads the current commit as a new release and switches to it
- `motorhome-db-backup` + timer: daily `pg_dump`, keeps 14 days
- `motorhome-watchdog` + timer: checks the site every 2 minutes and restarts it if it stops answering

## Run it locally

Node 20.9+ and a PostgreSQL database.

```bash
npm install
cp .env.example .env     # set DATABASE_URI and PAYLOAD_SECRET; email and R2 are optional
npm run dev              # site: http://localhost:3000, admin: http://localhost:3000/admin
```

Other scripts:

```bash
npm run build && npm start   # production build
npm run generate:types       # regenerate payload-types.ts after changing a collection
npm run lint
```
