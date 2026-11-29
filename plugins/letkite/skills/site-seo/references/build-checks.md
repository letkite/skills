# Build checks

Put these in the build script, after the pages are written, and exit non-zero when any fails. The deploy runs the build, so a broken page never reaches the server.

## The checks

1. **Canonical**: present, absolute, and equal to the page's own URL.
2. **hreflang**: the set is exactly the page's languages plus `x-default`; for every pair, the target page lists this page back.
3. **JSON-LD**: parses as JSON; every item has `@context` `https://schema.org`; only the types you expect; exactly one Organization; WebSite on home pages only; one BreadcrumbList per inner page with positions 1..n and every item in the same language.
4. **Titles and descriptions**: none missing, none duplicated across the site, description length in range for the main language.
5. **Headings**: exactly one `<h1>` per page.
6. **Links**: every internal link resolves to a built page or file; every `#anchor` exists on its target; no link to a development host.
7. **Sitemap**: exactly the indexable pages, each once, with the right hreflang alternates.
8. **Home links**: each language's home page links with a plain `<a href>` to every page in the navigation and footer.
9. **Translations** (when strings live in tables): list strings a language still lacks. A missing string falls back to the source language silently, so the list is the only signal.

## How letkite.com does it

- One Python script (`site/build.py`) reads a page registry (`site/pages.py`: key, path, languages, and per language name, title, description, social-card lines), renders every page with one shared `head()` function, writes `sitemap.xml`, `llms.txt` and `robots.txt`, then runs `check()`. It prints `N pages, 0 problems` or the list of problems and exits 1.
- Languages other than English live in JSON tables, one file per language. Pages designed as HTML are translated by exact match of their text runs against a table of `{english: translation}`; a helper lists runs each language lacks.
- CI runs the same build on every pull request; the deploy script on the server pulls, builds, runs the checks, tests and reloads the web server, then submits changed URLs to IndexNow.
- After a release that adds or removes pages, the person resubmits the sitemap in Google Search Console.
