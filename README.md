# Social Commerce Marketing

The initial static-first foundation for [socialcommercemarketing.com](https://socialcommercemarketing.com/): a fast editorial hub for the platforms, people, and playbooks shaping social commerce.

## Architecture

- **Current:** semantic HTML, CSS, and progressive-enhancement JavaScript deployed as Cloudflare Pages static assets.
- **Next:** migrate article content into Astro content collections while preserving the current routes and design tokens.
- **Traffic:** domain DNS and proxy at Cloudflare; apex and `www` should canonicalize to `https://socialcommercemarketing.com`.
- **Content operations:** scheduled drafting/publishing can later write validated Markdown content into `src/content` and trigger a Pages Git deploy.
- **Search foundations:** canonical URL, title/description, Open Graph, WebSite JSON-LD, robots.txt, sitemap.xml, semantic headings, accessible navigation, and cache/security headers are included.

## Local preview

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173`.

## Cloudflare Pages

The site is ready for a Pages project connected to the future GitHub repository. The `wrangler.toml` is also compatible with a direct Pages deployment after `npx wrangler whoami` succeeds.

## Brand direction

The visual system uses an editorial “signal board” motif: warm paper, ink, lime signal, coral action, and cobalt platform accents. Typography pairs Playfair Display for high-signal editorial moments with DM Sans and DM Mono for operational clarity.
