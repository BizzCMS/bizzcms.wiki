# Plugins

**Plugins** in the sidebar lists the features you can switch on and off.

![Plugins](https://raw.githubusercontent.com/BizzCMS/bizzcms/main/docs/images/admin-plugins.png)

## SEO

Search engine optimisation like Yoast: an SEO card in the editor, Auto-fill, checks, redirects, sitemaps and structured data. Settings under **SEO** in the sidebar. See **[[SEO]]**.

## Google Analytics

See how your website is used, with a cookie banner for your visitors.

1. Install **Google Analytics** under Plugins and switch it on.
2. Open it (sidebar › Google Analytics) and enter your **Measurement ID** (`G-…`, from Google Analytics › Admin › Data streams).
3. Keep **Ask for consent first** on (needed in the EU and the UK). Adjust the banner text and the link to your cookie policy if you like.

Analytics then loads only after a visitor clicks **Accept**; nothing is sent before. Any link with `data-cookie-settings` (for example "Cookie settings" in your footer) reopens the banner. The admin and sign-in pages never load Analytics, and neither does a site running on your own computer.

## Webhooks

Tell another website or service when content changes. Typical use: a website on Netlify, Vercel or Cloudflare Pages that rebuilds after every publish ([[Website on Netlify, Vercel or Cloudflare Pages]]).

1. Install **Webhooks** under Plugins and open it (sidebar › Webhooks).
2. Paste up to three URLs, for example a build hook from your host.
3. Choose the events: on save, on publish and unpublish, on delete (all on by default).
4. Optional: a secret, so your own server can check that a call comes from your BizzCMS.
5. **Save settings**, then **Send a test call**. **Last calls** shows what was sent and the answer.

Saves in the editor, bulk actions, the API and AI assistants (MCP) all count. Details: [docs/webhooks.md](https://github.com/BizzCMS/bizzcms/blob/main/docs/webhooks.md).

## Others

- **Media**: the media library ([[Media and Images]]).
- **Lexical Editor**: the visual text editor ([[Writing and Editing]]).
- **Two-Factor Auth**: two-step login ([[Users and Security]]).
- **API Keys**, **MCP**: [[API and AI Assistants]].
