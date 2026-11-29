# Checklist

What every page and the site as a whole should have. letkite.com passes all of it on every build.

## Every page

| Item | Rule |
|---|---|
| HTML | Full text in the HTML response; no content that needs JavaScript to appear |
| `<html lang>` | The page's language (`en`, `zh-CN`, `fr`, `de`, `ja`, `ko` ...) |
| `<title>` | Written per page and language; unique across the site |
| `<meta name="description">` | Written per page and language; unique; in English 120-160 characters |
| `<h1>` | Exactly one |
| `<link rel="canonical">` | The page's own clean URL, absolute |
| `<link rel="alternate" hreflang>` | One per language the page exists in, plus `x-default`; every target links back |
| JSON-LD | One shared `Organization` (name, url, logo, sameAs); `WebSite` on the home pages only; `BreadcrumbList` on inner pages, never leaving the language; `FAQPage` where the page shows questions and answers; a `SoftwareApplication` or `Product` where it fits |
| Open Graph | `og:title`, `og:description`, `og:url`, `og:image` with width, height and alt, `og:locale` and `og:locale:alternate`; `twitter:card` = `summary_large_image` |
| Links | Plain `<a href>` to the main pages from the home page of each language (this is what search engines use for sitelinks); no broken links or anchors; no links to staging or dev hosts |
| Private pages | `noindex` on thank-you, form-result and error pages, and keep them out of the sitemap |

## Site files

- **`sitemap.xml`**: every indexable page once, `lastmod` from the last real change (for example the git commit date of its source), and `xhtml:link rel="alternate" hreflang` for every language.
- **`robots.txt`**: allow everything except form or API endpoints, and name the crawlers you want explicitly so a stricter rule elsewhere cannot shut them out: Googlebot, Google-Extended, Bingbot, Applebot, Applebot-Extended, GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User, DuckAssistBot, Amazonbot, meta-externalagent, CCBot. End with the `Sitemap:` line.
- **`llms.txt`**: a short Markdown summary for AI assistants: one paragraph on what the product is, a list of pages with one line each, editions and prices, notes. Generate it from the same page registry so it never drifts from the site, and update the summary when the positioning changes.
- **A site index page** listing every public page, linked from the footer.

## Server

- 301 to one host and HTTPS; 301 `.html` and trailing-slash spellings to the clean path.
- Correct `Content-Type` and long cache lifetimes for versioned assets (`style.css?v=<hash>`), short ones for HTML.
- Real 404 status for missing pages.

## Privacy and speed

- Load analytics only after consent, and give a way to change the choice later (a footer link).
- Self-host fonts; preload the one or two that render the first screen; size images with `width` and `height` and serve `srcset` variants.
