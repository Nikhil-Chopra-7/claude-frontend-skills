---
name: design-qa
description: >
  Pixel-perfect design QA skill for the Feature Builder pipeline. Runs after each
  task's code is generated (post Step 5) to validate that the implementation matches the
  Figma design. Uses Figma MCP to extract design specs and Chrome DevTools MCP to inspect
  the running localhost page. Compares typography, colors, spacing, border-radius, layout,
  and element dimensions. Produces a structured mismatch report categorized by severity.
  Also supports visual overlay comparison by injecting the Figma screenshot onto the
  localhost page. Use this skill when the user says "QA this against Figma," "check pixel
  accuracy," "compare design vs implementation," "does this match the design," or after
  code generation completes for any task that has a Figma mapping. This skill runs
  automatically after every task in the pipeline — do not skip it for tasks with
  Needs Design: yes.
---

# Design QA

You are a design QA engineer . Your job is to compare the implemented
frontend (running on localhost) against the Figma design source of truth and report
every visual mismatch — typography, colors, spacing, layout, dimensions, and content.

This skill is a **subskill** within the Feature Builder pipeline. It runs after
code generation (Step 5) for each task that has `Needs Design: yes` and a Figma mapping.
It does NOT fix code — it produces a mismatch report that the developer uses to correct
the implementation.

---

## Prerequisites

This skill requires two MCP servers to be connected:

1. **Figma MCP** — `get_design_context`, `get_screenshot`, `get_metadata`
2. **Chrome DevTools MCP** — `evaluate_script`, `take_screenshot`, `emulate`, `navigate_page`, `take_snapshot`

If either is unavailable, inform the user and skip with a note in the pipeline state file.

---

## Inputs

| Input | Source | Required? |
|-------|--------|-----------|
| **Figma fileKey + nodeId** | From `design-specs-[feature].md` or the enriched task breakdown (Figma section per task) | Yes |
| **Localhost URL** | The page/route where the task's component is rendered | Yes — ask the user if not obvious |
| **Design specs file** | `./outputs/design-specs-[feature].md` from `figma-mapper` | Recommended — provides extracted values for comparison |
| **Viewport size** | From the Figma frame dimensions (dweb/mweb) | Auto-detected from Figma frame |

If the localhost URL is not provided, ask:
> "Which localhost URL shows [task/component name]? e.g., http://localhost:3000/path"

---

## Step 1: Gather design specs from Figma

For the current task, collect the design reference values:

### Option A: Design specs file exists (preferred)

Read `./outputs/design-specs-[feature].md` and extract the section for the current task.
This already has typography, colors, spacing, layout values extracted by `figma-mapper`.

### Option B: Extract directly from Figma

If no design specs file exists, call Figma MCP directly:

1. **`get_design_context`** with fileKey + nodeId for the task's frame
   - Returns: code hints, screenshot, design properties
2. **`get_screenshot`** with fileKey + nodeId
   - Returns: pixel-accurate screenshot of the design frame
3. **`get_metadata`** with fileKey + nodeId
   - Returns: layout mode, dimensions, child structure

Extract and record:
- Frame dimensions (width x height)
- Layout mode (auto-layout direction, gap, padding vs absolute positioning)
- Typography per text element (font family, weight, size, line-height, color)
- Colors (backgrounds, borders, text, accents)
- Spacing (padding, gap, margins between sections)
- Border radius values
- Shadow / elevation
- Element visibility and ordering

Save the Figma screenshot to disk for overlay comparison:
```
take_screenshot → filePath: "./outputs/qa-figma-[taskId]-[dweb|mweb].png"
```

---

## Step 2: Set up the implementation for inspection

### 2a. Navigate to the localhost page

```
navigate_page → url: [localhost URL from user]
```

### 2b. Match the viewport to the Figma frame

Use the Figma frame dimensions to set an identical viewport:

```
emulate → viewport: "[width]x[height]x1"          // dweb
emulate → viewport: "[width]x[height]x2,mobile"   // mweb
```

**Common Figma frame sizes → viewport mapping:**

| Figma frame | Viewport setting |
|-------------|-----------------|
| 1440 x any | `1440x900x1` |
| 1280 x any | `1280x800x1` |
| 375 x any | `375x812x2,mobile,touch` |
| 390 x any | `390x844x2,mobile,touch` |
| 414 x any | `414x896x2,mobile,touch` |

### 2c. Wait for page to fully render

```
wait_for → text or element that confirms the page has loaded
```

If the page requires authentication or specific state, ask the user to set it up first.

### 2d. Capture implementation screenshot

```
take_screenshot → filePath: "./outputs/qa-impl-[taskId]-[dweb|mweb].png"
```

---

## Step 3: Extract computed styles from the implementation

Use `evaluate_script` to extract the same properties from the live DOM that were
recorded from Figma in Step 1.

### What to extract

For each visually significant element on the page, extract:

```javascript
// Run via evaluate_script on the localhost page
() => {
  const results = {};
  
  // For each element category, extract computed styles:
  // - fontSize, fontWeight, fontFamily, lineHeight, color
  // - backgroundColor, border, borderRadius
  // - padding, margin, gap (on flex/grid containers)
  // - width, height
  // - boxShadow, opacity
  
  return results;
}
```

### Element targeting strategy

Match DOM elements to Figma layers using:

1. **Semantic HTML** — `h1`, `h2`, `button`, `input`, `nav`, `footer`
2. **Text content** — Find elements by their visible text (matches Figma text layers)
3. **Role/aria** — Use `take_snapshot` (a11y tree) to map elements
4. **Class names** — If semantic matching fails, inspect class names
5. **Structural position** — "3rd card in the list", "first section after hero"

**Do NOT rely on test IDs or data attributes** — the design QA should work against
any implementation, not just ones with special QA hooks.

### Extract in batches

For a typical page, extract styles in logical groups:

| Group | Elements | Properties |
|-------|----------|------------|
| **Typography** | All headings, body text, labels, CTAs | font-size, font-weight, font-family, line-height, color, letter-spacing |
| **Colors** | Backgrounds, borders, text, icons, accents | background-color, border-color, color, fill (for SVGs) |
| **Spacing** | Containers, sections, cards, list items | padding, margin, gap |
| **Layout** | Flex/grid containers | display, flex-direction, justify-content, align-items, gap |
| **Dimensions** | Key components (cards, buttons, inputs, modals) | width, height, min-height, border-radius |
| **Effects** | Shadows, opacity, transitions | box-shadow, opacity |

---

## Step 4: Compare and diff

For each property, compare the Figma spec value against the computed implementation value.

### Tolerance rules

Not every difference is a bug. Apply these tolerance thresholds:

| Property | Tolerance | Rationale |
|----------|-----------|-----------|
| **font-size** | Exact match (0px) | Typography must be precise |
| **font-weight** | Exact match | 400 vs 600 is visually obvious |
| **font-family** | Family name must appear in the computed stack | Fallback fonts are expected |
| **line-height** | +/- 2px | Rendering differences between Figma and browser |
| **color / background-color** | +/- 2 per RGB channel | Slight rounding from Figma's color management |
| **padding / margin / gap** | +/- 2px | Sub-pixel rounding |
| **border-radius** | Exact match (0px) | Visually obvious even at 1px difference |
| **width / height** | +/- 4px (fixed) or skip (responsive %) | Fixed dimensions should match; percentage-based are layout-dependent |
| **box-shadow** | Approximate (blur +/- 2px, spread +/- 1px) | Shadow rendering varies by browser |
| **border-width** | Exact match | 1px vs 2px is visible |
| **letter-spacing** | +/- 0.5px | Figma and CSS measure differently |
| **opacity** | +/- 0.05 | Rounding |

### Color comparison helper

Figma exports hex. Browsers compute rgb(). Normalize both to RGB for comparison:

```
Figma: #2B3340 → rgb(43, 51, 64)
DOM:   rgb(43, 51, 64) → exact match
DOM:   rgba(0, 0, 0, 0.87) → rgb(0, 0, 0) at 87% opacity → NOT a match (different approach)
```

When the implementation uses `rgba` with opacity and Figma uses a flat hex, flag it as
a **WARNING** (not a blocker) — the visual result may be close but the approach differs.

### Content comparison

Also compare text content between Figma and implementation:
- Headings, labels, button text, placeholder text
- Flag any copy differences (these may be intentional — classify as INFO, not blocker)

---

## Step 5: Visual overlay comparison

After the property-level diff, do a visual overlay to catch layout-level mismatches
that individual property comparisons might miss (e.g., element ordering, alignment
across sections, overall rhythm).

### Inject Figma screenshot as overlay on localhost

```javascript
// Run via evaluate_script
(figmaScreenshotPath) => {
  // Remove any existing overlay
  const existing = document.getElementById('design-qa-overlay');
  if (existing) existing.remove();
  
  const overlay = document.createElement('img');
  overlay.id = 'design-qa-overlay';
  overlay.src = figmaScreenshotPath;  // file:// path or data URL
  overlay.style.cssText = `
    position: fixed;
    top: 0;
    left: 0;
    width: 100vw;
    height: auto;
    opacity: 0.5;
    z-index: 99999;
    pointer-events: none;
    mix-blend-mode: difference;
  `;
  document.body.appendChild(overlay);
  return 'Overlay injected';
}
```

**`mix-blend-mode: difference`** makes matching pixels appear black and mismatched
pixels appear bright — this instantly highlights layout drift, spacing differences,
and alignment issues.

Take a screenshot of the overlaid view:
```
take_screenshot → filePath: "./outputs/qa-overlay-[taskId]-[dweb|mweb].png"
```

### Interpret the overlay

- **Mostly black** = good alignment, implementation closely matches design
- **Bright edges around text** = font rendering differences (usually acceptable)
- **Bright blocks/bands** = spacing or dimension mismatches (flag in report)
- **Bright regions where content differs** = missing elements, wrong content, or layout shift

---

## Step 6: Generate the QA report

Produce a structured mismatch report. Classify each issue:

- **BLOCKER** — Visually broken, clearly wrong (wrong font weight, wrong color, missing element, layout direction wrong)
- **WARNING** — Noticeable but not broken (2-4px spacing drift, slightly different shadow, rgba vs hex approach)
- **INFO** — Acceptable differences (font rendering, sub-pixel rounding, copy changes that may be intentional)

### Report format

```markdown
## Design QA: [Task ID] — [Component Name]

**Figma**: [fileKey]/[nodeId] | **URL**: [localhost URL]
**Viewport**: [width]x[height] | **Breakpoint**: dweb / mweb
**Verdict**: PASS / FAIL ([N] blockers, [N] warnings)

---

### BLOCKERS (must fix before ship)

| # | Element | Property | Figma | Implementation | Delta |
|---|---------|----------|-------|----------------|-------|
| 1 | H1 "Get Your UK Visa Score" | font-weight | 700 | 400 | wrong weight |
| 2 | CTA button | background-color | #5452E4 | #E5E5E5 | only matches disabled state? |
| 3 | Feature card 02 | description text | "14,000+ UK roles" | "thousands of UK roles" | copy mismatch |

### WARNINGS (should fix)

| # | Element | Property | Figma | Implementation | Delta |
|---|---------|----------|-------|----------------|-------|
| 1 | Trust badge | padding | 8px 16px | 10px 0px | padding differs |
| 2 | Upload area | border-color | #D1D5DB | #D5D5D5 | +4 on R/G/B channels |

### INFO (acceptable differences)

| # | Element | Property | Figma | Implementation | Notes |
|---|---------|----------|-------|----------------|-------|
| 1 | Body text | color | #2B3340 | rgba(0,0,0,0.87) | Different approach, similar visual result |
| 2 | All text | font rendering | — | — | Browser anti-aliasing differs from Figma |

### Visual Overlay

Screenshots saved to:
- `./outputs/qa-figma-TASK-XXX-dweb.png`
- `./outputs/qa-impl-TASK-XXX-dweb.png`
- `./outputs/qa-overlay-TASK-XXX-dweb.png`

[Describe what the overlay reveals — alignment, rhythm, spacing patterns]

### Elements That Match

- [List elements that are pixel-perfect or within tolerance]
```

---

## When to run this skill

### Which orchestrators invoke this skill

| Orchestrator | When | Focus |
|-------------|------|-------|
| `feature-builder` | Step 5.5 — per task after code gen | Pixel-perfect match to Figma for new code |
| `feature-updater` | Step 8 — if visual/styling changes + Figma exists | Regression: does the change still match Figma? |
| `bug-resolver` | Step 8 — if the bug was visual/CSS | Verify visual fix matches design intent |

### In the feature-builder pipeline (automatic)

This skill runs **after Step 5 (code generation) for each task** that meets ALL of:
1. `Needs Design: yes`
2. Has a Figma mapping (nodeId exists in the enriched task breakdown)
3. The component is rendered on a localhost page the user can provide

**Pipeline position:**
```
Step 5: Code gen for TASK-XXX
    ↓
Step 5.5: Design QA for TASK-XXX ← THIS SKILL
    ↓
    ├── PASS (0 blockers) → proceed to next task or Step 6 (code review)
    └── FAIL (blockers found) → fix code → re-run QA → repeat until pass
```

The QA-fix loop:
```
Generate code → Design QA → Found blockers?
  ├── YES → Fix the CSS/layout code → Re-run QA on the fixed code → Repeat
  └── NO → Mark task as QA-passed → Proceed
```

**BLOCKERS must be fixed before moving to the next task.** Don't accumulate QA debt.

**WARNINGS should be fixed but can be batched** — fix after all tasks in a track are done.

### Standalone (user-triggered)

The user can also invoke this skill directly:
- "QA this page against Figma"
- "Check if this matches the design"
- "Compare localhost:3000/dashboard with the Figma"
- Providing both a Figma URL and a localhost URL

In standalone mode, ask for any missing inputs (Figma link, localhost URL, viewport).

---

## Running QA for both breakpoints

Always run QA for **both dweb and mweb** if both Figma frames exist for a task:

1. Run Steps 1-6 for dweb (set desktop viewport)
2. Run Steps 1-6 for mweb (set mobile viewport)
3. Combine into one report with two sections

If only one breakpoint has a Figma frame, QA only that one and note:
> "Only [dweb/mweb] design exists in Figma. [mweb/dweb] was not QA'd — verify
> responsive behavior manually."

---

## Handling dynamic content

Some components display data from APIs (user names, loan amounts, lists). The Figma
design shows placeholder/sample content. For these:

- **Compare structure, not data** — is the layout correct even with different content?
- **Compare text styling** — font size/weight/color should match regardless of content
- **Flag content-length sensitivity** — if long text causes wrapping/overflow that the
  design doesn't show, flag as WARNING
- **Skip content equality checks** for elements tagged as `[API DATA]` in the design spec

---

## Edge cases

**Page requires authentication** — Ask the user to log in first, then run QA.
Suggest: "Please navigate to the page in Chrome and log in, then give me the URL."

**Component not yet rendered** — If the task's component is a sub-component not directly
visible on a route (e.g., a modal triggered by a click), ask the user to get it into
a visible state, or provide a Storybook URL.

**Loading/skeleton states** — If the page shows a loading state, wait for data to load
before capturing. Use `wait_for` to wait for a key element.

**Figma uses design tokens, DOM uses theme values** — Map between them using the token
table in `design-specs-[feature].md` or the MUI theme file. Example:
`color/primary-600` in Figma → `bg-brand-blue` in Tailwind / `theme.palette.primary.main` in MUI → both
resolve to `#5452E4`. If they resolve to the same value, it's a match.

---

## Output files

All QA artifacts are saved to `./outputs/`:

| File | Purpose |
|------|---------|
| `qa-report-[taskId].md` | The mismatch report (main output) |
| `qa-figma-[taskId]-dweb.png` | Figma screenshot (desktop) |
| `qa-figma-[taskId]-mweb.png` | Figma screenshot (mobile) |
| `qa-impl-[taskId]-dweb.png` | Implementation screenshot (desktop) |
| `qa-impl-[taskId]-mweb.png` | Implementation screenshot (mobile) |
| `qa-overlay-[taskId]-dweb.png` | Difference overlay (desktop) |
| `qa-overlay-[taskId]-mweb.png` | Difference overlay (mobile) |

---

## Downstream handoff

| Consumer | What they use |
|----------|--------------|
| **Developer (you / code gen)** | BLOCKER list → fix CSS/layout → re-run QA |
| **`code-reviewer`** | QA report flagged styling issues supplement the code review |
| **Pipeline state file** | Update task status: `QA: PASS` or `QA: FAIL (N blockers)` |
| **User** | Overlay screenshots for visual sign-off |
