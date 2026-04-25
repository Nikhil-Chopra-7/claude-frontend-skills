# Astro.js SEO Repo Standards

Astro is a strong fit for an SEO-focused site requiring excellent page speed and
search engine optimization. The rules here override the default Next.js patterns from
the main SKILL.md when working in this repo.

---

## Core Philosophy

**Static by default, interactive only when necessary.**

Astro renders everything to static HTML at build time. React (or any JS framework)
is only loaded in the browser when a component genuinely needs client-side interactivity.
This is called "islands architecture" — the page is a sea of static HTML with small
islands of JavaScript where needed.

**This means:**
- Default to `.astro` files for everything
- Only use React (`.tsx`) when the component needs: state, event handlers, client-side
  data fetching, animations that require JS, or third-party React libraries
- Every React component adds to bundle size and hurts page speed — justify each one

---

## When to use .astro vs React

| Scenario | Use | Why |
|----------|-----|-----|
| Static page layout | `.astro` | Zero JS shipped |
| Navigation / header / footer | `.astro` | Static HTML, no interactivity |
| Content sections (hero, features, testimonials) | `.astro` | Just text + images |
| SEO meta tags, structured data | `.astro` | Must be in static HTML for crawlers |
| Cards, badges, tags (display only) | `.astro` | No JS needed for display |
| Image galleries with lightbox | `.astro` wrapper + React island | Only the lightbox needs JS |
| Forms with validation | React (`.tsx`) | Needs state + event handlers |
| Interactive calculators / tools | React (`.tsx`) | Needs state + computation |
| Tabs / accordions | Prefer `.astro` + CSS/JS | Use `<details>` or minimal vanilla JS first |
| Carousels / sliders | React (`.tsx`) | Complex touch handling |
| Search with live filtering | React (`.tsx`) | Needs state + real-time updates |

### The decision test

Before creating a React component, ask:
> "Can this be done with static HTML + CSS only?"

If yes → `.astro` file. If genuinely no → React island with `client:*` directive.

---

## Astro Component Patterns

### .astro file anatomy

```astro
---
// Frontmatter — runs on the SERVER (build time for static, request time for SSR)
// Import components, fetch data, compute values
import BaseLayout from '../layouts/BaseLayout.astro';
import FeatureCard from '../components/FeatureCard.astro';

interface Props {
  title: string;
  features: Feature[];
}

const { title, features } = Astro.props;
const currentYear = new Date().getFullYear();
---

<!-- Template — renders to static HTML -->
<BaseLayout title={title}>
  <section class="px-4 md:px-20 py-16">
    <h1 class="text-3xl md:text-5xl font-bold text-gray-900">{title}</h1>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mt-12">
      {features.map((feature) => (
        <FeatureCard
          title={feature.title}
          description={feature.description}
          icon={feature.icon}
        />
      ))}
    </div>
  </section>
</BaseLayout>
```

### React island (only when needed)

```astro
---
import ContactForm from '../components/ContactForm.tsx';
---

<section class="px-4 md:px-20 py-16">
  <h2 class="text-2xl font-bold mb-8">Get in Touch</h2>
  <!-- client:visible = loads React ONLY when scrolled into view -->
  <ContactForm client:visible />
</section>
```

### Client directives (choose wisely)

| Directive | When JS loads | Use for |
|-----------|--------------|---------|
| `client:load` | Immediately on page load | Above-the-fold interactive elements |
| `client:visible` | When scrolled into viewport | Below-fold forms, tools, carousels |
| `client:idle` | When browser is idle | Low-priority interactivity |
| `client:media="(min-width: 768px)"` | Only on matching viewport | Desktop-only features |
| (no directive) | Never — renders static HTML only | Display-only React components |

**Default to `client:visible`** unless the element is above the fold.

---

## Server-Side Data Fetching

The Astro repo primarily uses server-side data fetching. API calls happen in the
frontmatter (server-side), and data is passed to the template as static HTML.

```astro
---
// pages/universities/[country].astro
// Runs on the server — fetches data before rendering the page
const { country } = Astro.params;

const res = await fetch(`${import.meta.env.API_BASE_URL}/universities?country=${country}`, {
  headers: { 'Content-Type': 'application/json' },
});
const json = await res.json();

if (!json.success) {
  return Astro.redirect('/404');
}

const universities = json.data;
---

<BaseLayout title={`Universities in ${country}`}>
  {universities.map((uni) => (
    <UniversityCard name={uni.name} ranking={uni.ranking} />
  ))}
</BaseLayout>
```

**Key rules for Astro server-side fetching:**
- All API calls go in the frontmatter (`---` block) — never in the template
- Use `import.meta.env.*` for API base URLs, not hardcoded values
- Handle errors with `Astro.redirect('/404')` or render an error state
- Data fetched here is NOT available in React islands — pass it via props
- For React islands that need their own data, the island fetches client-side

---

## SEO Standards

### Every page MUST have

```astro
---
// pages/loan-for-usa.astro
import SEOHead from '../components/SEOHead.astro';

const seo = {
  title: "Example Site Title",
  description: "Get education loans for studying in USA with competitive rates...",
  canonical: "https://www.example.com/loan-for-usa",
  ogImage: "/images/og/loan-usa.jpg",
};
---

<html lang="en">
  <head>
    <SEOHead {...seo} />
  </head>
  <body>
    <!-- page content -->
  </body>
</html>
```

### SEOHead component

```astro
---
interface Props {
  title: string;
  description: string;
  canonical: string;
  ogImage?: string;
  noindex?: boolean;
  jsonLd?: object;
}

const { title, description, canonical, ogImage, noindex, jsonLd } = Astro.props;
---

<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>{title}</title>
<meta name="description" content={description} />
<link rel="canonical" href={canonical} />

{noindex && <meta name="robots" content="noindex, nofollow" />}

<!-- Open Graph -->
<meta property="og:title" content={title} />
<meta property="og:description" content={description} />
<meta property="og:url" content={canonical} />
<meta property="og:type" content="website" />
{ogImage && <meta property="og:image" content={ogImage} />}

<!-- Twitter -->
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content={title} />
<meta name="twitter:description" content={description} />

<!-- JSON-LD structured data -->
{jsonLd && (
  <script type="application/ld+json" set:html={JSON.stringify(jsonLd)} />
)}
```

### Structured data (JSON-LD)

Add relevant schema.org structured data per page type:

```astro
---
const faqSchema = {
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": faqs.map(faq => ({
    "@type": "Question",
    "name": faq.question,
    "acceptedAnswer": {
      "@type": "Answer",
      "text": faq.answer,
    },
  })),
};
---

<SEOHead title="..." description="..." canonical="..." jsonLd={faqSchema} />
```

Common schemas: `FAQPage`, `Organization`, `BreadcrumbList`, `Article`,
`Product` (for loan products), `FinancialProduct`.

### Heading hierarchy

Every page must have exactly ONE `<h1>`. Headings must be sequential — no skipping
from `<h1>` to `<h3>`.

```
<h1> — Page title (one per page)
  <h2> — Major sections
    <h3> — Subsections
      <h4> — Sub-subsections (rare)
```

### Internal linking

- Use descriptive anchor text (not "click here")
- Link to related pages within the the site
- Use relative paths for internal links: `/loan-for-usa` not `https://www.example.com/loan-for-usa`

---

## Page Speed Optimization

### Images

```astro
---
import { Image } from 'astro:assets';
import heroImage from '../assets/hero.webp';
---

<!-- Use Astro's built-in Image component — auto-optimizes -->
<Image
  src={heroImage}
  alt="Students studying abroad"
  width={1200}
  height={630}
  format="webp"
  loading="lazy"
  decoding="async"
/>

<!-- Above-the-fold images: eager loading -->
<Image src={heroImage} alt="..." loading="eager" fetchpriority="high" />
```

**Rules:**
- Always use `webp` or `avif` format
- Always set explicit `width` and `height` (prevents CLS)
- `loading="lazy"` for below-fold, `loading="eager"` + `fetchpriority="high"` for hero
- Use Astro's `<Image>` component, not raw `<img>` — it auto-generates srcsets

### Fonts

```astro
<!-- Preload critical fonts -->
<link rel="preload" href="/fonts/inter-var.woff2" as="font" type="font/woff2" crossorigin />

<!-- Font-display: swap for no FOIT -->
<style>
  @font-face {
    font-family: 'Inter';
    src: url('/fonts/inter-var.woff2') format('woff2');
    font-display: swap;
  }
</style>
```

### CSS / Tailwind

- Tailwind's purge removes unused classes at build — keep it enabled
- Avoid `@apply` in global CSS — it increases CSS size
- Inline critical CSS for above-fold content
- No CSS-in-JS (no Emotion, no styled-components) — adds JS overhead

### JavaScript budget

- Target < 50KB total JS for pages with no React islands
- Each React island adds to the budget — minimize island count
- Prefer CSS animations over JS animations
- Use `<details>/<summary>` for accordions instead of React
- Use CSS `:target` or `<input type="checkbox">` hacks for simple toggles

### Core Web Vitals targets

| Metric | Target | What to watch |
|--------|--------|---------------|
| **LCP** (Largest Contentful Paint) | < 2.5s | Hero image optimization, font loading |
| **FID** (First Input Delay) | < 100ms | Minimize JS, defer React islands |
| **CLS** (Cumulative Layout Shift) | < 0.1 | Image dimensions, font-display: swap |
| **FCP** (First Contentful Paint) | < 1.8s | Critical CSS inline, minimal render-blocking |

---

## Project Structure (Astro repo)

```
src/
├── pages/                # File-based routing (like Next.js)
│   ├── index.astro       # Homepage
│   ├── loan-for-usa.astro
│   ├── api/              # Server endpoints (proxy routes)
│   └── [...slug].astro   # Dynamic routes
├── layouts/
│   └── BaseLayout.astro  # Shared HTML shell + SEO head
├── components/
│   ├── Header.astro      # Static header (no React)
│   ├── Footer.astro      # Static footer
│   ├── FeatureCard.astro  # Display-only card
│   ├── SEOHead.astro     # Meta tags + structured data
│   └── ContactForm.tsx   # React island (needs interactivity)
├── assets/               # Images (processed by Astro)
├── styles/               # Global CSS
└── content/              # Markdown/MDX content collections (if used)
```

### File naming

- Pages: kebab-case → `loan-for-usa.astro`
- Components: PascalCase → `FeatureCard.astro`, `ContactForm.tsx`
- Layouts: PascalCase → `BaseLayout.astro`

---

## Styling in the Astro Repo

Uses Tailwind CSS only (MUI is not used here). Follow all Tailwind patterns from
`component-styling` (Tailwind mode). Additional Astro-specific notes:

- Use Tailwind utility classes directly in `.astro` template HTML
- Scoped styles available via `<style>` tag in `.astro` files (auto-scoped)
- Prefer Tailwind over scoped styles for consistency
- No CSS-in-JS libraries — they add JS overhead and hurt page speed