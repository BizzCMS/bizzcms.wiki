# SEO

BizzCMS has search engine optimisation built in, in the style of Yoast SEO.

## The SEO card in the editor

Every page, post and category has an **SEO** card with three tabs:

- **SEO**: focus keyphrase, related keyphrases, SEO title, meta description, a live **Google preview**, and the checks.
- **Social**: the title, description and image used when the page is shared on Facebook, LinkedIn or X, with a preview.
- **Advanced**: hide from search engines (noindex), do not follow links (nofollow), canonical address, breadcrumb title, **Key content**.

## Auto-fill SEO

Press **✦ Auto-fill SEO** and BizzCMS fills every empty field from your content:

- the **focus keyphrase** and **related keyphrases**,
- the **meta description** (from the summary or the first sentences),
- a shorter **SEO title** if the title is too long,
- the **featured image description**.

It never overwrites what you typed. Read the suggestions, adjust, then save.

## The checks

Green is good, orange can be better, red needs work.

- **SEO analysis**: keyphrase in the SEO title, description, URL, first paragraph, a subheading and an image description; how often it is used; whether another page already uses it; title and description length; text length; links to your own and other sites; images and their descriptions; headings.
- **Readability**: long sentences, long paragraphs, missing subheadings, sentences that start the same way, and (for English texts) passive voice and transition words.

The two scores appear as dots next to each title in the Content list.

## Admin › SEO

| Tab | |
|---|---|
| **General** | Site name (added as "Title \| Site name"), home page tagline ("Site name - tagline"), default description and share image, the company or person behind the site, social profiles. |
| **Indexing** | Hide the whole site from search engines (for a test site), extra robots.txt rules, the text of llms.txt (instructions for AI assistants). |
| **Redirects** | Send old addresses to new ones (301 permanent or 302 temporary). Search, delete, import a list (CSV), and see how often each is used. An old address ending in `*` covers everything that starts with it. |
| **Check** | Every page, post and category that needs attention, your Key content first. |

## What your website gets automatically

- The page title, description, canonical address and social sharing tags.
- **Sitemaps** for Google (one per content type) at `/sitemap.xml`, and **robots.txt**.
- **Structured data** for Google: your company, the website, each page, articles with author and dates, and breadcrumbs.
