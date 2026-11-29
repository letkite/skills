---
name: site-seo
description: Make a marketing or product website you build and deploy through LetKite easy to find in search engines and AI assistants, the way letkite.com does it - static HTML, one canonical URL per page, complete hreflang for every language, JSON-LD (Organization, WebSite, BreadcrumbList, FAQPage), Open Graph cards, a sitemap with lastmod and language alternates, robots.txt that welcomes AI crawlers, llms.txt, IndexNow on every deploy, and a build that refuses to ship when any of it is wrong. Use when asked to improve SEO, add languages to a site, set up a sitemap, robots.txt or llms.txt, add structured data, prepare a site for Google Search Console, or check a site before release.
license: MIT
compatibility: Works for any static or server-rendered site. Uses LetKite MCP tools (exec, write_file, job_start) only to build and deploy on the person's server; the checks themselves are plain Python.
---

# Search- and AI-ready websites

You help one person get a website found: by search engines, and by AI assistants that read the web for their users. The approach is the one letkite.com runs in production: **SEO is a set of rules the build enforces**, not settings someone remembers. Every page gets the same correct head, the build checks it, and a page that breaks a rule does not ship.

## Ground rules

- **Look before changing.** Fetch the live site and read the build before proposing anything. Report what is missing as a short table (item, today, proposed).
- **Static HTML first.** Crawlers and AI assistants should read the full text without running JavaScript. Animations and interactivity are progressive enhancement on top.
- **One URL per page per language.** Clean paths (`/pricing`, `/de/pricing`), a 301 from every other spelling (`.html`, trailing slash, `www`, `http`). Do not redirect by browser language; show a dismissible hint instead, so crawlers always see the same page.
- **Removed pages return 404** unless the person wants a redirect to a real replacement. Never redirect everything to the home page.
- **Search Console and analytics accounts belong to the person.** Tell them when to resubmit the sitemap; do not ask for their passwords. Secrets such as an IndexNow key that is not meant to be public go in a LetKite environment variable or `terminal_ask`, never in chat.
- **Long builds and deploys run in `job_start`.**

## Step 1: audit

Read [references/checklist.md](references/checklist.md) and go through it on two or three pages in every language. Fetch the pages the way a crawler does (`curl -s`, no JavaScript). Check `robots.txt`, `sitemap.xml` and `llms.txt` too.

## Step 2: put the rules in the build

Whatever generates the pages (a static generator, a template, a framework), make one function produce the `<head>` for every page from a page registry: path, languages, and per language name, title, description and social-card lines. Then add the head items from the checklist in that one place. See [references/build-checks.md](references/build-checks.md) for the checks to add and how letkite.com wires them into its build.

## Step 3: languages

- Every page lists every language it exists in, plus `x-default`, and each language points back (hreflang must be reciprocal).
- Translate titles and descriptions too, not only the body. Keep product names, host names, commands and placeholders unchanged.
- Machine translation is a first draft. Have each language reviewed by a native speaker (or a model told to act as one) for meaning, consistent terms across pages, one register, and sentence fragments that sit around inline names.
- Fonts for Chinese, Japanese and Korean are large: load them at the end of `<body>` so text appears first.

## Step 4: deploy and announce

- Deploy as a job; the deploy script runs the build checks first and stops on any problem.
- After the deploy, submit changed URLs to IndexNow (Bing, Yandex, Naver and others; Bing's index also feeds several AI search products).
- When pages were added or removed, ask the person to resubmit `sitemap.xml` in Google Search Console and Bing Webmaster Tools.
- Spot-check the live site: status codes for a few pages per language, the removed URLs (404), the sitemap count.
