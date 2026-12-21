# littlebridgelabs.com

The Little Bridge Labs website: one page, "Nothing exists alone". Plain HTML with no build step, hosted on Cloudflare Pages.

- `index.html`: the page (its styles and script are inside it)
- `_headers`: security headers that Cloudflare Pages sends with every page
- `robots.txt`, `sitemap.xml`: for search engines

## Put it live on Cloudflare Pages

1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**, then pick this repository.
2. Build settings: framework preset **None**, build command **empty**, build output directory **`/`**. Save and deploy.
3. In the new project → **Custom domains** → **Set up a custom domain** → `littlebridgelabs.com` (and `www.littlebridgelabs.com` if you want it). Cloudflare adds the DNS records itself.

Every push to `main` then updates the live site within a minute.

Slotwise itself lives at `slotwise.littlebridgelabs.com` (on Railway), which is set up separately.
