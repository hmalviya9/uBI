# UBI Reality Check

Static deployment package for the UBI Reality Check dashboard.

## Files

- `index.html` - the full self-contained app.
- `vercel.json` - Vercel static deployment config.
- `netlify.toml` - Netlify static deployment config.
- `_headers` - static security/cache headers for Netlify/Cloudflare Pages.
- `_redirects` - SPA-style fallback for Netlify.
- `package.json` - optional local preview script.
- `robots.txt` - basic crawler policy.

## Deploy

### Vercel

Deploy this folder as a static project. No build command is required.

### Netlify

Deploy this folder directly. Build command is empty and publish directory is `.`.

### Cloudflare Pages

Use this folder as the project root. No build command is required.

## Local Preview

```bash
npm run preview
```

Then open `http://127.0.0.1:4173`.
