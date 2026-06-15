---
name: voc-blog
description: Use when integrating a company's official website with the VOC/Shulex backend blog system, especially for multilingual SSR blog list, category, search, article detail, canonical, hreflang, html lang, and JSON-LD SEO requirements.
---

# VOC Blog Website Integration

Use this skill to guide an AI developer through connecting an official website to the backend blog system while preserving crawlable content and multilingual SEO.

## Required Outcome

Implement these public pages:

1. Blog list page with article search entry and crawlable article cards.
2. Blog category page filtered by backend category ids or category slug.
3. Blog detail page rendered from backend article content.
4. Search results page if the list page search navigates to a dedicated route.

All article lists and article detail content must be fetched server-side. Do not ship empty shells that require client JavaScript to populate blog content.

## Start Here

1. Ask the integration owner for required variables before coding: `BLOG_SITE_KEY`, locale/category id mapping, supported locale list, locale URL prefixes/domains, whether support articles share the same routes, and the backend canonical/source URL field name.
2. Identify the website framework and router. If it is Next.js Pages Router, read `references/nextjs-pages-router.md`.
3. Find the site's locale model: locale codes, URL prefixes, locale-specific domains, and where `<html lang>` is set.
4. Create one URL builder for blog routes. It must generate absolute canonical URLs and locale-aware relative links from the same source of truth.
5. Implement server-side data fetching for list/category/search/detail routes.
6. Add SEO tags and structured data before styling polish.
7. Verify rendered HTML with JavaScript disabled or by inspecting server output.

## Backend Contract

The reference implementation uses:

- List/search/category: `/n/blog/listDataV2`
- Detail: `/n/blog/detailData`
- Footer SEO articles: `/n/seo/articleList`

Common query parameters:

- `site`: current site key from server configuration, such as `blogConfig.siteKey`
- `categoryIds`: comma-separated backend category ids
- `type`: category/type slug for language or category filtering
- `search`: search term
- `pageNum`, `pageSize`: backend pagination
- `slug`: URL-encoded article slug for detail

Before implementation, define a server-side blog config object for site key, locale/category mapping, route prefixes, and domain/origin rules. Use `SLX_HOST = 'https://apps.voc.ai'` for the backend host. Do not scatter literals like `site: 'voc.ai'`, category ids, or locale domains inside page files; import them from the config so operations can change values without editing route logic.

Treat backend `meta.title`, `meta.desc`, `post_title`, `post_content`, `post_date`, `twitter_image`, `category.slug`, `category.name`, `schemaJsonTrimmed`, and any article canonical/source URL field as SEO-critical data. Confirm the exact canonical/source field name from the current backend response before implementing detail-page canonical logic.

## SEO Requirements

- **SSR:** Article cards, article title, main image, and article body HTML must exist in the first server response.
- **HTML language:** The current page's `<html lang>` must match the resolved locale, for example `en`, `zh`, `ja`, `de`, `fr`, `es`, `pt`.
- **hreflang:** Output reciprocal `<link rel="alternate" hrefLang="...">` tags for every published locale variant plus `x-default`. URLs must be absolute and must point to equivalent pages, not just locale homepages.
- **Canonical:** Output exactly one canonical URL per page. Detail page canonical must come from the backend article canonical/source field when available; otherwise derive it from the resolved locale origin plus encoded article slug.
- **JSON-LD:** Output valid `application/ld+json`. Always include `BreadcrumbList`; detail pages should include `BlogPosting` or use trusted backend `schemaJsonTrimmed` when supplied. Include `VideoObject` only when the article content actually contains a video.
- **Breadcrumbs:** Breadcrumb links and `BreadcrumbList.itemListElement` must use the same labels and URLs. The last crumb may omit a URL.
- **Pagination/search:** Search and paginated URLs must have stable links. Do not canonicalize every search/page URL to an unrelated category unless that is intentional and documented.

## Implementation Guardrails

- Prefer a shared SEO component/helper over hand-written `<Head>` blocks in each route.
- Keep client effects for enhancement only: table of contents, back-to-top, analytics, or local search refinement are acceptable after SSR content exists.
- Escape or sanitize backend HTML before injecting it. Preserve intended article markup, but remove unsafe scripts unless the backend contract explicitly guarantees trusted HTML.
- Encode slugs with `encodeURIComponent` in API calls and links.
- Return `notFound: true` when detail data is missing or when a blog article is requested under support routes, or vice versa.
- Keep business parameters configurable: `site`, locale category ids, support category ids, page size, and origin/domain mapping must be variables from server config. Keep `SLX_HOST` fixed to `https://apps.voc.ai` unless the integration owner explicitly says otherwise.
- Do not hardcode wrong locale canonicals in language wrappers. A locale wrapper should pass only locale/category config into the shared route.

## Verification Checklist

Run framework-appropriate checks plus these targeted assertions:

- `curl` or server-render inspection shows article list/detail text in HTML before hydration.
- Each public route has one canonical, correct `<html lang>`, and expected alternate links.
- Breadcrumb JSON-LD validates and matches visible breadcrumbs.
- Detail canonical uses backend canonical/source URL when present.
- Search works from the list page and the resulting page is SSR for the initial query.
- Category URLs filter articles by the correct category ids/slugs for the current locale.
