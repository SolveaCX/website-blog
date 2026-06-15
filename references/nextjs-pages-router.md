# Next.js Pages Router Reference

Use this reference when the target website uses Next.js Pages Router, as in `/Users/boyuangao/Documents/shulex-voc-next`.

## Route Shape

Reference routes:

- `src/pages/blog/index.tsx`: English blog list wrapper.
- `src/pages/blog/category/[slug].tsx`: shared list/category implementation.
- `src/pages/blog/search/index.tsx`: search results page.
- `src/pages/blog/[slug].tsx`: article detail page.
- `src/pages/{de,fr,es,pt,jp}/blog/index.tsx`: locale wrappers that call the shared list route with locale category ids.
- `src/pages/{de,fr,es,pt,jp}/blog/[slug].tsx`: locale wrappers that call the shared detail route with locale category ids.

Recommended pattern:

```tsx
import BlogList, { getServerSideData } from 'pages/blog/category/[slug]';

export async function getServerSideProps(params) {
  return getServerSideData({
    ...params,
    locale: 'de-DE',
    categoryIds: [129],
  });
}

export default function Blog(props) {
  return <BlogList {...props} />;
}
```

Avoid copying whole pages for each locale. Locale files should be thin wrappers around shared route implementations.

## Category IDs

The reference project maps locale to backend category ids:

```ts
export const BLOG_CATEGORY_MAP = {
  en: [2, 3, 4, 5, 6, 7, 8, 134],
  jp: [18],
  de: [129],
  pt: [126],
  fr: [128],
  es: [127],
};
```

Keep this mapping in one config file. If Chinese/support routes are enabled, separate support categories from blog categories so detail routes can reject mismatched content types.

## Data Fetching

Use `getServerSideProps` or a shared `getServerSideData` called by each wrapper.

Before coding, ask the integration owner for `BLOG_SITE_KEY`, category ids per locale, supported locales, URL prefixes/domains, and the backend canonical/source URL field. Then create server-side blog configuration before writing page logic:

```ts
function requireServerConfig(name: string) {
  const value = process.env[name];
  if (!value) throw new Error(`Missing server config: ${name}`);
  return value;
}

function parseCategoryIds(name: string) {
  return requireServerConfig(name).split(',').map(Number).filter(Boolean);
}

export const blogConfig = {
  slxHost: 'https://apps.voc.ai',
  siteKey: requireServerConfig('BLOG_SITE_KEY'),
  pageSize: Number(process.env.BLOG_PAGE_SIZE || 30),
  categoryIdsByLocale: {
    'en-US': parseCategoryIds('BLOG_CATEGORY_IDS_EN'),
    'ja-JP': parseCategoryIds('BLOG_CATEGORY_IDS_JP'),
    'de-DE': parseCategoryIds('BLOG_CATEGORY_IDS_DE'),
    'pt-PT': parseCategoryIds('BLOG_CATEGORY_IDS_PT'),
    'fr-FR': parseCategoryIds('BLOG_CATEGORY_IDS_FR'),
    'es-ES': parseCategoryIds('BLOG_CATEGORY_IDS_ES'),
  },
};
```

Use the config object in API calls. Do not write `site: 'voc.ai'` directly in route files.

List/category/search:

```ts
const blogRes = await fetch(`${blogConfig.slxHost}/n/blog/listDataV2?${stringify({
  search: value,
  type: slug || null,
  categoryIds: categoryIds?.join(','),
  pageNum,
  pageSize: blogConfig.pageSize,
  site: blogConfig.siteKey,
})}`, { headers });
const blogListData = (await blogRes.json())?.data || {};
```

Detail:

```ts
const blogRes = await fetch(`${blogConfig.slxHost}/n/blog/detailData?${stringify({
  slug: encodeURIComponent(slug),
  site: blogConfig.siteKey,
  categoryIds: categories.join(','),
})}`, { headers, credentials: 'include' });
const detail = ((await blogRes.json())?.data || [])[0];
if (!detail) return { notFound: true };
```

Pass cookies through when the backend needs them:

```ts
const headers = new Headers();
headers.set('Cookie', req?.headers?.cookie || '');
```

## Locale and URL Model

Use two maps: one for locale codes and one for site origins/prefixes.

```ts
const localeToHtmlLang = {
  'en-US': 'en',
  'zh-CN': 'zh',
  'ja-JP': 'ja',
  'de-DE': 'de',
  'fr-FR': 'fr',
  'es-ES': 'es',
  'pt-PT': 'pt',
};

const localePath = {
  'en-US': '',
  'zh-CN': '/cn',
  'ja-JP': '/jp',
  'de-DE': '/de',
  'fr-FR': '/fr',
  'es-ES': '/es',
  'pt-PT': '/pt',
};
```

Set `<Html lang={localeToHtmlLang[currentLocale]}>` in `_document.tsx` from `pageProps.lang` or an equivalent server-resolved locale. Every blog SSR response should include that locale prop.

Chinese may use a different domain, such as `https://www.shulex.com`, while other locales may use `https://www.voc.ai/{locale}`. Keep that exception inside the URL helper.

## Canonical Rules

Build canonical URLs in this order:

1. For detail pages, use a trusted backend canonical/source URL field if present.
2. Otherwise derive from locale origin and encoded slug: `${origin}${prefix}/blog/${encodeURIComponent(slug)}`.
3. For list: `${origin}${prefix}/blog`.
4. For category: `${origin}${prefix}/blog/category/${categorySlug}`.
5. For search: `${origin}${prefix}/blog/search` plus query only if the search page should be indexed as a unique page.

Do not pass temporary or copied canonicals from locale wrappers. The reference has thin wrappers such as `pt/blog/index.tsx`; in a production integration, those should pass locale/category config and let the shared URL helper compute `https://www.voc.ai/pt/blog`.

## hreflang

Create a helper that receives a route kind and route params, then returns absolute equivalent URLs:

```ts
type BlogRoute =
  | { kind: 'list' }
  | { kind: 'category'; slugByLocale: Partial<Record<Locale, string>> }
  | { kind: 'detail'; slugByLocale: Partial<Record<Locale, string>> }
  | { kind: 'search'; query?: string };
```

Output:

```tsx
{alternates.map((item) => (
  <link
    key={item.hrefLang}
    rel="alternate"
    hrefLang={item.hrefLang}
    href={item.href}
  />
))}
<link rel="alternate" hrefLang="x-default" href={englishUrl} />
```

Rules:

- Use `en-US`, `zh-CN`, `ja-JP`, `de-DE`, `es-ES`, `fr-FR`, `pt-PT` if those locales are published.
- Do not include a locale if the equivalent article/category does not exist.
- Detail hreflang must use translated article slugs when the backend provides them. If there is no translation relation, output only current locale plus `x-default` if appropriate.
- hreflang URLs must be absolute and reciprocal across variants.

## JSON-LD

The reference `BreadCrumb` component emits visible breadcrumbs and `BreadcrumbList`. Keep or recreate that behavior.

Breadcrumb shape:

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "item": { "@id": "https://www.voc.ai", "name": "Home" } },
    { "@type": "ListItem", "position": 2, "item": { "@id": "https://www.voc.ai/blog", "name": "Blog" } },
    { "@type": "ListItem", "position": 3, "item": { "name": "Article title" } }
  ]
}
```

Detail pages should also output either backend-provided `schemaJsonTrimmed` or a generated `BlogPosting`:

```ts
{
  '@context': 'https://schema.org',
  '@type': 'BlogPosting',
  headline: clearHtml(detail.post_title),
  description: detail.meta?.desc || clearHtml(detail.post_content).slice(0, 160),
  image: detail.twitter_image ? [detail.twitter_image] : undefined,
  datePublished: detail.post_date,
  dateModified: detail.post_modified || detail.post_date,
  mainEntityOfPage: canonicalUrl,
}
```

If `post_content` contains a YouTube URL or iframe, add a `VideoObject` with `name`, `contentUrl` or `embedUrl`, `thumbnailUrl`, and `uploadDate`.

## SSR Rendering

In Pages Router:

- Use `getServerSideProps`, not `useEffect`, for initial article data.
- Render article body with `dangerouslySetInnerHTML` only after sanitizing or trusting backend HTML by contract.
- Client-side search refinement is fine, but the initial `?value=` query should render server-side.
- Pagination links should be anchor tags with hrefs so crawlers can discover pages.

## Failure Handling

- Return `notFound: true` for missing detail data.
- Return `notFound: true` when backend `detail.type` does not match the route family, for example `support` content under `/blog/`.
- Log backend failures server-side, but render an empty-state page for list/search only when that is the intended user experience.

## Quick Audit Commands

Use equivalents for the target project:

```bash
npm run lint
npm run build
curl -s http://localhost:3000/blog/example-slug | rg "canonical|application/ld\\+json|<h1|article"
curl -s http://localhost:3000/de/blog | rg "hreflang|<html lang"
```

For `next build`, watch for routes that accidentally opt into static rendering without data or fail because server-only environment variables are missing.
