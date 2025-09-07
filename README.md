
# Walk Wichita — Static Site

This is a ready-to-deploy static site (no build step) using Tailwind via CDN.

## Deploy on Vercel (fastest)
1. Create a new GitHub repo (e.g., `walk-wichita`).
2. Upload the contents of this folder to the repo (drag-and-drop).
3. In Vercel: Add New → Project → Import the GitHub repo → Deploy.

## Use your domain (walkwichita.com)
In Vercel project → Settings → Domains: add `walkwichita.com`.
Set DNS at your registrar:
- A `@` → `76.76.21.21`
- CNAME `www` → `cname.vercel-dns.com`

## Customize
- Replace `images/two-people-walking.jpg` and `images/keeper-of-the-plains.jpg` with your own photos.
- Update the Calendly link in `#calendlyLink` anchor in `index.html`.
- Update Stripe payment links in the Pricing section anchor tags.
- Update contact phone/email in the footer.

Enjoy! 🚶‍♀️🌾
