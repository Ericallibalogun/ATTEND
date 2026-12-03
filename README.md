# Attend

**Live site: [experienceattend.com](https://experienceattend.com)**

Marketing and events platform for **Attend**, operated by Meristem Securities Limited. It showcases the events Attend runs (Annual General Meetings, innovation challenges and hackathons, and product launches) with a blog and a photo gallery, all managed by the content team through a headless CMS.

Built from the [Figma design](https://www.figma.com/design/K8A6g0h4I96aytJxqUp1AX/ATTEND) as a responsive, pixel-faithful Next.js site.

## Features

- **Headless CMS (Sanity):** blog posts, events and gallery content come from Sanity, with the Studio embedded in the app. A secured revalidation endpoint refreshes pages on demand when content is published, so editors never need a redeploy.
- **Smart contact routing:** the contact form is handled server-side and emailed through Postmark. Each enquiry goes to the right team inbox (AGM or events) based on its category and keywords.
- **Newsletter pipeline:** sign-ups are sent from the server to a Google Sheets webhook.
- **Responsive, animated UI:** Tailwind CSS v4 and Framer Motion, optimised images (WebP via Sharp), built mobile-first from the Figma frames.

## Tech stack

| Layer | Tools |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS v4, Framer Motion |
| Content | Sanity CMS (`next-sanity`, Portable Text) |
| Email | Postmark |
| Hosting | Netlify |

## Getting started

```bash
npm install
cp .env.example .env.local   # then fill in the values below
npm run dev                  # http://localhost:3000
```

### Environment variables

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SITE_URL` | Public site URL |
| `NEXT_PUBLIC_SANITY_PROJECT_ID`, `NEXT_PUBLIC_SANITY_DATASET`, `NEXT_PUBLIC_SANITY_API_VERSION` | Sanity project settings |
| `SANITY_REVALIDATE_SECRET` | Shared secret for the on-demand revalidation webhook |
| `POSTMARK_SERVER_TOKEN` | Sends contact form emails |
| `CONTACT_FORM_FROM_EMAIL` | Verified sender address |
| `CONTACT_FORM_AGM_EMAIL`, `CONTACT_FORM_EVENTS_EMAIL` | Inboxes that receive routed enquiries |
| `NEWSLETTER_SHEET_WEBHOOK_URL` | Google Sheets webhook for newsletter sign-ups |

### Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Production build |
| `npm run start` | Run the production server |
| `npm run lint` | Run ESLint |

## Project structure

```
src/
├── app/                # Routes: home, agms, hackathons, product-launch, blog, gallery, api
├── components/
│   └── layout/         # Header, footer, page shell
└── lib/
    └── site.ts         # Site config, navigation, contact info
sanity.config.ts        # Sanity Studio configuration
```

## Author

Built by **Eric Alli-Balogun**, full-stack engineer at Edgeverve Business Solutions Ltd. [ericalli.online](https://ericalli.online) · [GitHub](https://github.com/Ericallibalogun)
