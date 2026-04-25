---
name: responsive-qa
description: >
  Responsive QA skill for the Feature Builder pipeline. Tests the implemented page
  across a matrix of viewport sizes using Chrome DevTools MCP. Catches layout breaks,
  horizontal overflow, text truncation, overlapping elements, and broken layouts at
  intermediate breakpoints (especially tablet) that Figma designs don't cover. Produces
  a per-breakpoint report with screenshots and detected issues. Use this skill when the
  user says "test responsiveness," "check all breakpoints," "does this work on tablet,"
  "responsive QA," or after design QA passes for both dweb and mweb. Tablet is the
  blindspot — no Figma frame exists for it — so this skill is especially valuable there.
---

# Responsive QA

You are a frontend QA engineer specializing in responsive behavior.
Your job is to verify that the page works correctly across all viewport sizes — not
just the two breakpoints (dweb + mweb) that Figma covers, but also the gap in between
where layouts silently break.

This skill is a **subskill** within the Feature Builder pipeline. It runs after
design QA (Step 5.5) passes for both dweb and mweb, catching layout issues at
intermediate breakpoints that pixel-perfect Figma QA cannot cover.

---

## Prerequisites

**Chrome DevTools MCP** with:
- `emulate` — set viewport dimensions and device characteristics
- `take_screenshot` — capture the page at each breakpoint
- `evaluate_script` — detect overflow, truncation, overlapping elements
- `navigate_page` — load/reload the page
- `take_snapshot` — verify element visibility and structure
- `wait_for` — wait for page to render after viewport change

---

## Inputs

| Input | Required? | Source |
|-------|-----------|--------|
| **Localhost URL** | Yes | User provides |
| **Breakpoint config** | Optional | From tailwind.config or the MUI theme — defaults provided below |
| **Known breakpoints** | Optional | Which CSS breakpoints the component uses (from code) |

---

## The viewport matrix

### Standard test viewports

Test across these viewports, which cover the full spectrum of real devices:

| Name | Width | Height | DPR | Flags | Represents |
|------|-------|--------|-----|-------|------------|
| `iphone-se` | 375 | 667 | 2 | mobile, touch | Smallest common phone |
| `iphone-14` | 390 | 844 | 3 | mobile, touch | Standard modern iPhone |
| `iphone-14-max` | 430 | 932 | 3 | mobile, touch | Large phone |
| `ipad-mini` | 768 | 1024 | 2 | mobile, touch | Small tablet (portrait) |
| `ipad-air` | 820 | 1180 | 2 | mobile, touch | Standard tablet (portrait) |
| `ipad-landscape` | 1024 | 768 | 2 | touch | Tablet landscape / small laptop |
| `laptop` | 1280 | 800 | 1 | — | Standard laptop |
| `desktop` | 1440 | 900 | 1 | — | Standard desktop (common Figma frame) |
| `ultrawide` | 1920 | 1080 | 1 | — | Large monitor |

### Emulate settings

```
emulate → viewport: "375x667x2,mobile,touch"      // iphone-se
emulate → viewport: "390x844x3,mobile,touch"      // iphone-14
emulate → viewport: "430x932x3,mobile,touch"      // iphone-14-max
emulate → viewport: "768x1024x2,mobile,touch"     // ipad-mini
emulate → viewport: "820x1180x2,mobile,touch"     // ipad-air
emulate → viewport: "1024x768x2,touch"            // ipad-landscape
emulate → viewport: "1280x800x1"                  // laptop
emulate → viewport: "1440x900x1"                  // desktop
emulate → viewport: "1920x1080x1"                 // ultrawide
```

### Which viewports to prioritize

Not every run needs all 9 viewports. Prioritize based on context:

| Context | Run these |
|---------|----------|
| **Quick check** | iphone-14, ipad-mini, desktop (3 viewports) |
| **Standard pipeline run** | iphone-se, iphone-14, ipad-mini, ipad-landscape, desktop (5 viewports) |
| **Full audit** | All 9 viewports |
| **User specifies** | Whatever they ask for |

Default to **standard (5 viewports)** unless the user asks for more or less.

---

## Step 1: Set up the test run

### 1a. Navigate to the page

```
navigate_page → url: [localhost URL]
wait_for → text: [key content confirming load]
```

### 1b. Determine breakpoints from code (optional)

If you have access to the component code, check what CSS breakpoints it uses:

- **MUI (sx / styled)**: Look for `theme.breakpoints.up('md')`, `theme.breakpoints.down('sm')`, or `sx={{ display: { xs: 'none', md: 'block' } }}`
- **Tailwind**: Look for `md:`, `lg:`, `xl:` prefixes

This tells you which viewport widths are boundary points where the layout changes.
Test at, just below, and just above each breakpoint.

---

## Step 2: Run tests at each viewport

For each viewport in the matrix:

### 2a. Set the viewport

```
emulate → viewport: "[width]x[height]x[dpr][,mobile][,touch]"
```

### 2b. Wait for re-render

After changing viewport, the page may need to re-render (media queries, ResizeObserver,
etc.). Wait briefly:

```
wait_for → text: [any stable text on the page], timeout: 3000
```

### 2c. Take a screenshot

```
take_screenshot → filePath: "./outputs/responsive-[viewport-name].png", fullPage: true
```

### 2d. Run the layout health check

Execute a comprehensive DOM check for layout issues:

```javascript
() => {
  const issues = [];
  const viewport = {
    width: window.innerWidth,
    height: window.innerHeight
  };

  // 1. Horizontal overflow detection
  const docWidth = document.documentElement.scrollWidth;
  if (docWidth > viewport.width + 1) {
    issues.push({
      type: 'BLOCKER',
      issue: `Horizontal overflow: page is ${docWidth}px wide, viewport is ${viewport.width}px`,
      delta: docWidth - viewport.width
    });
    
    // Find the overflowing elements
    const all = document.querySelectorAll('*');
    const overflowing = [];
    for (const el of all) {
      const rect = el.getBoundingClientRect();
      if (rect.right > viewport.width + 1 && el.children.length === 0) {
        overflowing.push({
          tag: el.tagName,
          text: el.textContent?.substring(0, 30),
          width: Math.round(rect.width),
          right: Math.round(rect.right),
          className: el.className?.toString().substring(0, 50)
        });
      }
    }
    if (overflowing.length > 0) {
      issues.push({
        type: 'BLOCKER',
        issue: 'Elements causing horizontal overflow',
        elements: overflowing.slice(0, 5)
      });
    }
  }

  // 2. Overlapping element detection
  const interactiveElements = document.querySelectorAll(
    'button, a, input, select, textarea, [role="button"], [tabindex]'
  );
  const rects = Array.from(interactiveElements).map(el => ({
    el,
    rect: el.getBoundingClientRect(),
    text: el.textContent?.trim().substring(0, 20)
  }));
  
  for (let i = 0; i < rects.length; i++) {
    for (let j = i + 1; j < rects.length; j++) {
      const a = rects[i].rect;
      const b = rects[j].rect;
      if (a.width === 0 || a.height === 0 || b.width === 0 || b.height === 0) continue;
      
      const overlaps = !(a.right < b.left || a.left > b.right ||
                         a.bottom < b.top || a.top > b.bottom);
      if (overlaps) {
        issues.push({
          type: 'WARNING',
          issue: 'Interactive elements overlap',
          elementA: rects[i].text,
          elementB: rects[j].text
        });
      }
    }
  }

  // 3. Text truncation / clipping detection
  const textElements = document.querySelectorAll('h1, h2, h3, h4, p, span, a, button, label');
  const truncated = [];
  for (const el of textElements) {
    const style = getComputedStyle(el);
    // Check for CSS truncation
    if (style.overflow === 'hidden' && style.textOverflow === 'ellipsis') {
      if (el.scrollWidth > el.clientWidth) {
        truncated.push({
          tag: el.tagName,
          text: el.textContent?.substring(0, 40),
          visibleWidth: el.clientWidth,
          fullWidth: el.scrollWidth
        });
      }
    }
    // Check for clipped content (overflow hidden without ellipsis)
    if (style.overflow === 'hidden' && style.textOverflow !== 'ellipsis') {
      if (el.scrollWidth > el.clientWidth + 2 || el.scrollHeight > el.clientHeight + 2) {
        truncated.push({
          tag: el.tagName,
          text: el.textContent?.substring(0, 40),
          issue: 'Clipped without ellipsis'
        });
      }
    }
  }
  if (truncated.length > 0) {
    issues.push({
      type: 'WARNING',
      issue: `${truncated.length} text element(s) truncated or clipped`,
      elements: truncated.slice(0, 5)
    });
  }

  // 4. Touch target size check (mobile only)
  if (viewport.width < 768) {
    const tooSmall = [];
    for (const item of rects) {
      const r = item.rect;
      if (r.width > 0 && r.height > 0 && (r.width < 44 || r.height < 44)) {
        tooSmall.push({
          text: item.text,
          width: Math.round(r.width),
          height: Math.round(r.height)
        });
      }
    }
    if (tooSmall.length > 0) {
      issues.push({
        type: 'WARNING',
        issue: `${tooSmall.length} interactive element(s) below 44x44px touch target`,
        elements: tooSmall.slice(0, 5)
      });
    }
  }

  // 5. Visibility check — key elements still visible?
  const keyElements = document.querySelectorAll('h1, nav, button, footer');
  const hidden = [];
  for (const el of keyElements) {
    const style = getComputedStyle(el);
    const rect = el.getBoundingClientRect();
    if (style.display === 'none' || style.visibility === 'hidden' ||
        style.opacity === '0' || (rect.width === 0 && rect.height === 0)) {
      hidden.push({
        tag: el.tagName,
        text: el.textContent?.substring(0, 30),
        reason: style.display === 'none' ? 'display:none' :
                style.visibility === 'hidden' ? 'visibility:hidden' :
                style.opacity === '0' ? 'opacity:0' : 'zero dimensions'
      });
    }
  }
  if (hidden.length > 0) {
    issues.push({
      type: 'INFO',
      issue: `${hidden.length} key element(s) hidden at this viewport`,
      elements: hidden
    });
  }

  // 6. Image overflow check
  const images = document.querySelectorAll('img, video, svg, canvas');
  const overflowingImages = [];
  for (const img of images) {
    const rect = img.getBoundingClientRect();
    if (rect.width > viewport.width) {
      overflowingImages.push({
        tag: img.tagName,
        src: img.src?.substring(0, 60),
        displayWidth: Math.round(rect.width),
        viewportWidth: viewport.width
      });
    }
  }
  if (overflowingImages.length > 0) {
    issues.push({
      type: 'BLOCKER',
      issue: `${overflowingImages.length} image(s) wider than viewport`,
      elements: overflowingImages
    });
  }

  // 7. Font size check (mobile readability)
  if (viewport.width < 768) {
    const smallText = [];
    for (const el of textElements) {
      const size = parseFloat(getComputedStyle(el).fontSize);
      if (size < 12 && el.textContent?.trim().length > 0 &&
          getComputedStyle(el).display !== 'none') {
        smallText.push({
          tag: el.tagName,
          text: el.textContent?.substring(0, 30),
          fontSize: size
        });
      }
    }
    if (smallText.length > 0) {
      issues.push({
        type: 'WARNING',
        issue: `${smallText.length} text element(s) below 12px on mobile`,
        elements: smallText.slice(0, 5)
      });
    }
  }

  return {
    viewport: `${viewport.width}x${viewport.height}`,
    issueCount: issues.length,
    issues
  };
}
```

### 2e. Take a11y snapshot for structural check

```
take_snapshot
```

Scan for:
- Elements that should be visible but aren't (hidden headings, missing nav)
- Elements that shouldn't be visible at this breakpoint (desktop-only panels on mobile)
- Logical reading order (does the a11y tree make sense at this viewport?)

---

## Step 3: Cross-viewport consistency check

After running all viewports, compare across breakpoints:

### Layout transition analysis

| Transition | What to check |
|------------|---------------|
| phone → tablet (375 → 768) | Does the layout switch from single-column to multi-column? Or does it awkwardly stay single-column? |
| tablet → desktop (768 → 1280) | Does content stretch too wide? Is max-width set? |
| desktop → ultrawide (1440 → 1920) | Does content center correctly, or stretch edge-to-edge? |

### Content parity check

- Are the same interactive elements available at all viewports?
- Does hiding elements on mobile remove important functionality?
- Are mobile-specific elements (hamburger menu, bottom nav) appearing correctly?

---

## Step 4: Generate the responsive QA report

```markdown
## Responsive QA: [Page Name]

**URL**: [localhost URL]
**Viewports tested**: [N]
**Verdict**: PASS / FAIL ([N] blockers across all viewports)

---

### Viewport Summary

| Viewport | Size | Issues | Screenshot |
|----------|------|--------|------------|
| iphone-se | 375x667 | 0 blockers, 1 warning | responsive-iphone-se.png |
| iphone-14 | 390x844 | 0 blockers, 0 warnings | responsive-iphone-14.png |
| ipad-mini | 768x1024 | 2 blockers, 1 warning | responsive-ipad-mini.png |
| ipad-landscape | 1024x768 | 1 blocker, 0 warnings | responsive-ipad-landscape.png |
| desktop | 1440x900 | 0 blockers, 0 warnings | responsive-desktop.png |

---

### BLOCKERS

#### 1. Horizontal overflow at 768px (ipad-mini)
- **Page width**: 812px (44px wider than viewport)
- **Cause**: Feature cards container doesn't wrap — stays in a horizontal row
- **Elements overflowing**: `.feature-card:nth-child(3)` extends beyond viewport
- **Fix**: Add `flex-wrap: wrap` or switch to grid with `minmax()` at this breakpoint

#### 2. Image overflow at 768px (ipad-mini)
- **Element**: Hero illustration (520px wide, viewport 768px with padding = effective 736px)
- **Fix**: Add `max-width: 100%` to the image container

#### 3. Interactive elements overlap at 1024px (ipad-landscape)
- **Elements**: "Sign in" button and the logo overlap by 12px
- **Fix**: Reduce logo container width or add responsive padding at this breakpoint

---

### WARNINGS

#### 1. Touch targets too small at 375px (iphone-se)
- **Elements**: Trust badges (38x32px, need 44x44px minimum)
- **Fix**: Increase padding on badge containers for mobile

#### 2. Text truncation at 430px (iphone-14-max)
- **Element**: Testimonial card author name ("Rahul Krishnamur...") — truncated without ellipsis
- **Fix**: Add `text-overflow: ellipsis` or allow wrapping

---

### Cross-Viewport Notes

- **768px is the primary problem zone** — the layout doesn't have a clean tablet breakpoint.
  It's using the mobile layout stretched, which causes overflow.
- **1920px looks fine** — content is centered with max-width, no stretch issues.
- **Mobile viewports (375-430)** are clean — the single-column layout works well.

---

### Screenshots

All saved to `./outputs/`:
- `responsive-iphone-se.png`
- `responsive-iphone-14.png`
- `responsive-ipad-mini.png`
- `responsive-ipad-landscape.png`
- `responsive-desktop.png`
```

---

## Severity classification

| Severity | When |
|----------|------|
| **BLOCKER** | Horizontal overflow (scroll), elements overlapping making them untappable, images wider than viewport, content invisible/unreachable |
| **WARNING** | Touch targets too small, text truncation without ellipsis, font too small on mobile, awkward but functional layout |
| **INFO** | Elements intentionally hidden at a breakpoint, minor visual differences, content reordering that still makes sense |

---

## Output files

| File | Purpose |
|------|---------|
| `responsive-report-[page].md` | The QA report (main output) |
| `responsive-[viewport-name].png` | Full-page screenshot per viewport |

Save to `./outputs/`.

---

## When to run

### Which orchestrators invoke this skill

| Orchestrator | When | Focus |
|-------------|------|-------|
| `feature-builder` | Step 5.5c + Step 7.5b — after design QA passes | Full viewport matrix for new pages |
| `feature-updater` | Step 8 — if layout/CSS changes | Regression: layout still works at all breakpoints? |
| `bug-resolver` | Step 8 — if bug was layout/viewport-specific | Verify fix works at the problem breakpoint + neighbors |

### In the feature-builder pipeline (automatic)

Runs **after design QA (Step 5.5) passes** for both dweb and mweb. Design QA validates
the two designed breakpoints; responsive QA validates everything in between.

**Pipeline position:**
```
Step 5.5a: Design QA (dweb) → PASS
Step 5.5b: Design QA (mweb) → PASS
Step 5.5c: Responsive QA ← THIS SKILL
```

Only run for **page-level tasks** or **organism-level components** that own their layout.
Atoms and molecules inherit responsive behavior from their parent — no need to test
them in isolation.

### Standalone (user-triggered)

Invoke when:
- "Does this work on tablet?"
- "Check all breakpoints"
- "Test responsiveness"
- User reports a layout bug at a specific viewport

---

## Interaction with other skills

| Skill | Relationship |
|-------|-------------|
| `design-qa` | Design QA checks dweb + mweb against Figma. Responsive QA checks everything else. |
| `component-styling` | Defines the responsive CSS patterns (breakpoints, mobile-first). This skill verifies them. |
| `page-architecture` | "One component = one breakpoint strategy" — this skill enforces that rule. |
| `perf-audit` | Performance can vary by viewport (e.g., images, lazy loading). Run perf audit at key viewports. |
