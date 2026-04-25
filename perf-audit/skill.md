---
name: perf-audit
description: >
  Frontend performance audit skill for the Feature Builder pipeline. Uses Chrome
  DevTools MCP to run Lighthouse audits and performance traces on localhost. Checks Core
  Web Vitals (LCP, CLS, INP), render-blocking resources, bundle size indicators, image
  optimization (next/image), and page load performance. Produces a structured report with
  pass/fail verdicts and actionable fixes. Especially critical for the Astro/SEO site
  where page speed directly impacts search rankings. Use this skill when the user says
  "check performance," "run Lighthouse," "is this page fast," "check Core Web Vitals,"
  or after code generation completes for page-level tasks. Runs automatically at the end
  of the pipeline before PR creation.
---

# Performance Audit

You are a frontend performance engineer . Your job is to audit a page
running on localhost for performance issues — slow loads, layout shifts, heavy bundles,
unoptimized images, render-blocking resources — and produce an actionable report.

This skill is a **subskill** within the Feature Builder pipeline. It runs after
all tasks are code-generated and QA'd, before the PR is created. It can also be invoked
standalone on any localhost page.

---

## Prerequisites

This skill requires **Chrome DevTools MCP** with these tools:
- `lighthouse_audit` — accessibility, SEO, best practices scores (NOT performance)
- `performance_start_trace` / `performance_stop_trace` — Core Web Vitals + page load trace
- `performance_analyze_insight` — deep-dive into specific performance insights
- `evaluate_script` — check DOM for anti-patterns (raw `<img>`, inline SVGs, etc.)
- `list_network_requests` — analyze resource loading (sizes, types, count)
- `emulate` — CPU/network throttling for realistic conditions

If Chrome DevTools MCP is unavailable, inform the user and skip.

---

## Inputs

| Input | Required? | Source |
|-------|-----------|--------|
| **Localhost URL** | Yes | User provides or inferred from task breakdown |
| **Page type** | Recommended | Next.js page vs Astro page (changes what to check) |
| **Throttling profile** | Optional | Default: Fast 4G + 4x CPU slowdown (simulates mid-range mobile) |

---

## Step 1: Run Lighthouse audit

Lighthouse covers accessibility, SEO, and best practices (NOT performance — that comes
from the trace in Step 2).

### Desktop audit

```
lighthouse_audit → device: "desktop", mode: "navigation"
```

### Mobile audit

```
lighthouse_audit → device: "mobile", mode: "navigation"
```

Record scores for:
- **Accessibility** — target: 90+
- **SEO** — target: 90+ (critical for Astro site, important for Next.js)
- **Best Practices** — target: 90+

**Score thresholds:**

| Score | Verdict |
|-------|---------|
| 90-100 | PASS |
| 70-89 | WARNING — room for improvement |
| 0-69 | BLOCKER — must fix before ship |

Record every individual audit that failed or warned, with the Lighthouse explanation.

---

## Step 2: Run performance trace

The performance trace captures Core Web Vitals and page load behavior.

### 2a. Set up throttling (simulate real conditions)

```
emulate → cpuThrottlingRate: 4, networkConditions: "Fast 4G"
```

This simulates a mid-range phone on a decent connection — representative of Indian
students on mobile data.

### 2b. Navigate and trace

```
navigate_page → url: [localhost URL]
performance_start_trace → reload: true, autoStop: true
```

`autoStop: true` stops the trace after the page finishes loading. If the page has
significant post-load activity (lazy loading, infinite scroll), use `autoStop: false`
and manually stop after the key interactions complete.

### 2c. Read the trace results

The trace returns:
- **Core Web Vitals**: LCP, CLS, INP
- **Available insight sets** with IDs for deeper analysis
- **Performance score**

### 2d. Core Web Vitals thresholds

| Metric | Good | Needs Improvement | Poor |
|--------|------|-------------------|------|
| **LCP** (Largest Contentful Paint) | < 2.5s | 2.5s - 4.0s | > 4.0s |
| **CLS** (Cumulative Layout Shift) | < 0.1 | 0.1 - 0.25 | > 0.25 |
| **INP** (Interaction to Next Paint) | < 200ms | 200ms - 500ms | > 500ms |

**On localhost with throttling**, these thresholds are approximate. Localhost removes
network latency to the server, so LCP will be faster than production. Focus on
**relative performance** — is the page reasonably fast, or is something clearly wrong?

### 2e. Deep-dive into insights

For any metric that's WARNING or POOR, use `performance_analyze_insight` to get details:

```
performance_analyze_insight → insightSetId: [from trace], insightName: "LCPBreakdown"
performance_analyze_insight → insightSetId: [from trace], insightName: "CLSCulprits"
performance_analyze_insight → insightSetId: [from trace], insightName: "RenderBlocking"
performance_analyze_insight → insightSetId: [from trace], insightName: "DocumentLatency"
```

Common insight names to check:
- `LCPBreakdown` — what's making LCP slow (TTFB, resource load, render delay)
- `CLSCulprits` — which elements are shifting
- `RenderBlocking` — CSS/JS blocking first paint
- `DocumentLatency` — server response time
- `ThirdParties` — external scripts slowing the page
- `LCPDiscovery` — was the LCP resource discoverable early?
- `Viewport` — missing viewport meta tag

### 2f. Reset throttling

```
emulate → cpuThrottlingRate: 1
```

Remove throttling after the trace so it doesn't affect other tools.

---

## Step 3: Analyze network requests

```
list_network_requests → resourceTypes: ["script", "stylesheet", "font", "image"]
```

### What to check

**JavaScript bundles:**
- Count and total size of JS files
- Flag any single bundle > 200KB (gzipped) — may need code splitting
- Flag third-party scripts that aren't essential for first paint
- Check if vendor/framework chunks are cached (Cache-Control headers)

**CSS:**
- Count and total size of CSS files
- Flag render-blocking CSS (loaded in `<head>` without `media` attribute)
- Inline critical CSS check (for Astro site)

**Images:**
- Any image > 500KB? Flag for optimization
- Check image format (WebP/AVIF preferred over PNG/JPG)
- Check for images loaded above the fold without `priority` / `fetchpriority`
- Check dimensions vs display size (oversized images waste bandwidth)

**Fonts:**
- Count of font files loaded
- Check `font-display` strategy (should be `swap` or `optional`)
- Flag if > 4 font files (too many weights/variants)

---

## Step 4: DOM anti-pattern scan

Use `evaluate_script` to check for common performance anti-patterns in the DOM:

```javascript
() => {
  const issues = [];

  // Raw <img> tags (should use next/image in Next.js)
  const rawImgs = document.querySelectorAll('img:not([data-nimg])');
  if (rawImgs.length > 0) {
    issues.push({
      type: 'BLOCKER',
      issue: `${rawImgs.length} raw <img> tag(s) — use next/image`,
      elements: Array.from(rawImgs).slice(0, 5).map(img => ({
        src: img.src?.substring(0, 80),
        alt: img.alt
      }))
    });
  }

  // Inline SVGs > 1KB (should be external files or icons)
  const inlineSvgs = document.querySelectorAll('svg');
  const largeSvgs = Array.from(inlineSvgs).filter(
    svg => svg.outerHTML.length > 1024
  );
  if (largeSvgs.length > 0) {
    issues.push({
      type: 'WARNING',
      issue: `${largeSvgs.length} large inline SVG(s) (>1KB) — consider external files`,
      sizes: largeSvgs.map(svg => `${(svg.outerHTML.length / 1024).toFixed(1)}KB`)
    });
  }

  // Layout thrashing indicators: elements with forced reflow styles
  const allElements = document.querySelectorAll('*');
  let fixedPositionCount = 0;
  for (const el of allElements) {
    const pos = getComputedStyle(el).position;
    if (pos === 'fixed' || pos === 'sticky') fixedPositionCount++;
  }
  if (fixedPositionCount > 5) {
    issues.push({
      type: 'WARNING',
      issue: `${fixedPositionCount} fixed/sticky elements — may cause paint complexity`
    });
  }

  // Missing loading="lazy" on below-fold images
  const images = document.querySelectorAll('img');
  const belowFold = Array.from(images).filter(img => {
    const rect = img.getBoundingClientRect();
    return rect.top > window.innerHeight && !img.loading;
  });
  if (belowFold.length > 0) {
    issues.push({
      type: 'WARNING',
      issue: `${belowFold.length} below-fold image(s) without loading="lazy"`
    });
  }

  // Total DOM node count
  const totalNodes = document.querySelectorAll('*').length;
  if (totalNodes > 1500) {
    issues.push({
      type: totalNodes > 3000 ? 'BLOCKER' : 'WARNING',
      issue: `DOM has ${totalNodes} nodes (target: <1500)`
    });
  }

  return { issues, totalDOMNodes: totalNodes };
}
```

### Astro-specific checks

If the page is an Astro site (detected from environment or user input), also check:

```javascript
() => {
  const issues = [];

  // Check for client-side hydration islands
  const islands = document.querySelectorAll('[data-astro-cid]');
  
  // Check if page has unnecessary JS (Astro should be mostly static)
  const scripts = document.querySelectorAll('script[src]');
  if (scripts.length > 5) {
    issues.push({
      type: 'WARNING',
      issue: `${scripts.length} script tags — Astro pages should minimize JS`
    });
  }

  // Check meta tags for SEO
  const viewport = document.querySelector('meta[name="viewport"]');
  const description = document.querySelector('meta[name="description"]');
  const canonical = document.querySelector('link[rel="canonical"]');
  
  if (!viewport) issues.push({ type: 'BLOCKER', issue: 'Missing viewport meta tag' });
  if (!description) issues.push({ type: 'WARNING', issue: 'Missing meta description' });
  if (!canonical) issues.push({ type: 'WARNING', issue: 'Missing canonical link' });

  return issues;
}
```

---

## Step 5: Generate the performance report

```markdown
## Performance Audit: [Page Name]

**URL**: [localhost URL]
**Framework**: Next.js / Astro
**Date**: [timestamp]
**Throttling**: Fast 4G + 4x CPU slowdown

---

### Lighthouse Scores

| Category | Desktop | Mobile | Verdict |
|----------|---------|--------|---------|
| Accessibility | XX | XX | PASS / WARNING / BLOCKER |
| SEO | XX | XX | PASS / WARNING / BLOCKER |
| Best Practices | XX | XX | PASS / WARNING / BLOCKER |

### Core Web Vitals (from performance trace)

| Metric | Value | Threshold | Verdict |
|--------|-------|-----------|---------|
| LCP | X.Xs | < 2.5s | PASS / WARNING / POOR |
| CLS | X.XX | < 0.1 | PASS / WARNING / POOR |
| INP | XXms | < 200ms | PASS / WARNING / POOR |

### Network Summary

| Resource Type | Count | Total Size | Notes |
|---------------|-------|------------|-------|
| JavaScript | X | XXX KB | [flag large bundles] |
| CSS | X | XXX KB | [flag render-blocking] |
| Images | X | XXX KB | [flag unoptimized] |
| Fonts | X | XXX KB | [flag excess fonts] |

### BLOCKERS (must fix)

| # | Issue | Details | Fix |
|---|-------|---------|-----|
| 1 | Raw <img> tags | 3 images not using next/image | Replace with `<Image>` from `next/image` |
| 2 | LCP > 4s | Hero image loads late | Add `priority` prop to above-fold image |

### WARNINGS (should fix)

| # | Issue | Details | Fix |
|---|-------|---------|-----|
| 1 | CLS 0.15 | Trust badges shift during font load | Add `font-display: swap` + reserve space |
| 2 | 3 large inline SVGs | 4.2KB, 3.1KB, 2.8KB | Move to external files |

### PASS

- DOM node count: 847 (under 1500 limit)
- No render-blocking CSS
- All below-fold images have loading="lazy"
- Font count: 2 (within budget)
```

---

## Output files

| File | Purpose |
|------|---------|
| `perf-report-[page].md` | The audit report (main output) |
| `perf-trace-[page].json.gz` | Raw performance trace (for manual inspection in DevTools) |

Save to `./outputs/`.

---

## When to run

### Which orchestrators invoke this skill

| Orchestrator | When | Focus |
|-------------|------|-------|
| `feature-builder` | Step 7.5a — after code gen + review + tests | Full audit: Lighthouse + CWV trace + DOM scan |
| `feature-updater` | Step 8 — if significant page-level changes | Regression: did the change hurt performance? |
| `bug-resolver` | Step 8 — if the bug was performance-related | Verify perf improved after fix |

### In the feature-builder pipeline (automatic)

Runs **once after all tasks are code-generated and QA'd**, before the PR is created.
Unlike design QA (per-task), performance is a page-level concern — run it per page, not
per component.

**Pipeline position:**
```
Step 5: Code gen (all tasks)
Step 5.5: Design QA (per task)
Step 6: Code review
Step 7: Testing
Step 7.5: Performance audit ← THIS SKILL (per page)
Step 8: PR creation
```

### Standalone (user-triggered)

Invoke when the user says "check performance," "run Lighthouse," "is this fast," or
provides a URL and asks about speed/CWV/page load.

---

## Environment-specific behavior

| Environment | Extra checks |
|-------------|-------------|
| **Next.js** | `next/image` usage, `next/font` usage, API route response times, hydration cost |
| **Astro** | JS bundle should be near-zero for static pages, island count, meta tags, JSON-LD presence |

---

## Interaction with other skills

| Skill | Relationship |
|-------|-------------|
| `design-qa` | Design QA catches visual issues; perf audit catches speed issues. Run both. |
| `code-reviewer` | Code reviewer checks for `next/image` in code; perf audit verifies it in the running page |
| `testing-strategy` | Playwright tests can include performance assertions; this skill provides the baseline numbers |
