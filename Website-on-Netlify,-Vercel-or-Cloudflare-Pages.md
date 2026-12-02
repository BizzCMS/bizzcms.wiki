# Website on Netlify, Vercel or Cloudflare Pages

Editors write in BizzCMS; the public website is built from that content and served by Netlify, Vercel, Cloudflare Pages or any static host. When an editor publishes, BizzCMS tells the host to build the site again.

You need a BizzCMS on the internet ([[Deploying to Cloudflare]]) and an account on the host (free plans are enough).

## 1. Create an API key

The API is closed by default, so the website build reads it with a key.

1. **Admin › Plugins › API Keys › Create API key**. Name it after the website, for example "Website build".
2. Copy the key (it starts with `sk_`). It is shown only once.

Keep it on the host only, as an environment variable.

## 2. Create the website

Start from the **[BizzCMS Astro starter](https://github.com/BizzCMS/bizzcms-astro-starter)**: blog, posts, pages, images, SEO tags, light and dark mode.

- **Netlify**: the **Deploy to Netlify** button in the starter's README. It asks for your BizzCMS address, the API key and the site name, and creates a build hook named BizzCMS.
- **Vercel**: the **Deploy with Vercel** button. It asks for your BizzCMS address and the API key.
- **Cloudflare Pages**: copy the starter on GitHub, then Workers & Pages › Create › Pages › Connect to Git, preset **Astro**, and add `BIZZCMS_URL` and `BIZZCMS_API_KEY` as variables.

## 3. Rebuild on every publish

1. On the host, create a build hook (Netlify: Build hooks; Vercel: Deploy Hooks; Cloudflare Pages: Deploy hooks).
2. In BizzCMS: **Admin › Plugins › Webhooks**, install it, paste the build hook URL, **Save settings**, then **Send a test call**.

From then on saving, publishing or deleting rebuilds the site, usually within a minute. See [[Plugins]] for the Webhooks plugin.

## Your own code

Any framework that fetches JSON at build time or on a server works. Read published posts with:

```bash
curl -H "x-api-key: sk_…" \
  "https://cms.example.com/api/collections/posts/content?status=published&limit=100"
```

Always send `status=published`. Images are `/files/…` paths: put your BizzCMS address in front. Full reference: [docs/frontends.md](https://github.com/BizzCMS/bizzcms/blob/main/docs/frontends.md).
