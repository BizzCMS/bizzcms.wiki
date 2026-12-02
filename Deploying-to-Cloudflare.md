# Deploying to Cloudflare

BizzCMS runs on your own Cloudflare account: **Workers** for the site and admin, **D1** for the database, **R2** for media and **KV** for caching. Most small sites fit in Cloudflare's free tier; check Cloudflare's current pricing for your traffic.

## With the button

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/BizzCMS/bizzcms)

1. Click the button and sign in to Cloudflare. Connect GitHub (or GitLab): Cloudflare copies BizzCMS into a new repository in your account and deploys from it.
2. Cloudflare creates the D1 database, the R2 bucket and the KV namespace. Keep the suggested names or choose your own.
3. Fill in the three secrets:
   - `BETTER_AUTH_SECRET`: a long random text, for example the output of `openssl rand -hex 32`
   - `JWT_SECRET`: another long random text, different from the first
   - `SETUP_CODE`: a code you choose, at least 12 characters. You need it once, in the next step.
4. Deploy. When it finishes, open your new site (`https://bizzcms.<your-subdomain>.workers.dev`) and click **Open CMS**.
5. You land on **Create the administrator**: enter the setup code, your name, e-mail and a password. This page works only while the site has no users; after that it is gone.
6. Sign in at `/admin`.

If your Cloudflare account has never used R2, open **R2 Object Storage** in the dashboard and turn it on first (the free tier is enough).

With the button's repository, every push to its main branch deploys again.

## By hand

In a terminal:

```bash
git clone https://github.com/BizzCMS/bizzcms.git
cd bizzcms
npm ci
npx wrangler login
npx wrangler d1 create bizzcms
npx wrangler r2 bucket create bizzcms-media
npx wrangler kv namespace create CACHE_KV
```

Put the database ID and the KV namespace ID that these commands print into `wrangler.toml` (`database_id` and `id`). Then:

```bash
npx wrangler secret put BETTER_AUTH_SECRET
npx wrangler secret put JWT_SECRET
npx wrangler secret put SETUP_CODE
npm run deploy
```

`npm run deploy` creates or updates the database tables, then publishes the Worker. Continue with steps 4 to 6 above.

## After going live

- **Your own domain**: Workers & Pages › your Worker › Settings › Domains & Routes › Add › Custom domain.
- Set up **two-step login** for the administrator ([[Users and Security]]). Public sign-up stays closed: you invite your team.
- Fill in **Admin › SEO › General**: site name, tagline and the company behind the site ([[SEO]]).
- Check **Settings › API**: the API is closed by default, which is right for most sites ([[API and AI Assistants]]).
- Check **Settings › Cache**: public pages are cached for 5 minutes by default and refreshed on every save ([[Caching and Speed]]).
- Submit **/sitemap.xml** in Google Search Console.
- Back up: Cloudflare D1 keeps a point-in-time history (Time Travel) of your database; export it regularly if you want your own copy.
- Want the public website on Netlify, Vercel or Cloudflare Pages instead? See [[Website on Netlify, Vercel or Cloudflare Pages]].

To update later: pull the new BizzCMS version into your repository (the button's copy deploys by itself), or run `npm ci` and `npm run deploy` by hand.

More detail: [docs/deploy.md](https://github.com/BizzCMS/bizzcms/blob/main/docs/deploy.md).
