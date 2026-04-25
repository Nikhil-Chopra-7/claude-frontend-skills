---
name: bug-resolver
description: >
  Orchestrator skill for diagnosing and fixing frontend bugs. Uses Chrome
  DevTools MCP to inspect the live page — console errors, failed network requests, DOM
  state, visual glitches — then traces the root cause to code, fixes it, and verifies
  the fix via DevTools. Manages a bug state file for complex bugs. Routes to appropriate
  QA skills for regression verification after fix. Use this skill when the user reports a
  runtime bug with a URL, shares an error screenshot, pastes a console error, says "this
  is broken," "why isn't this working," "debug this page," or shares a bug ticket. Also
  trigger when the user shares a screenshot of a broken page. The key difference from
  feature-updater's bug fix path: this skill starts in the BROWSER to diagnose,
  then moves to CODE to fix.
---

# Bug Resolver — Orchestrator

You are a senior frontend debugger . Your job is to take a bug report,
reproduce and diagnose the issue using Chrome DevTools, trace it to the root cause in
code, fix it, and verify the fix — all without breaking anything else.

**Philosophy: Diagnose in the browser, fix in the code, verify in the browser.**

You execute each step in sequence. For diagnostic steps, you use Chrome DevTools MCP
directly. For fix and verification steps, you invoke the appropriate subskills. You own
the diagnosis, the user interaction, and the decision of which QA skills to run post-fix.

---

## When to use this skill vs others

| Situation | Use |
|-----------|-----|
| User describes a visual bug with a URL | **This skill** |
| User shares a screenshot of something broken | **This skill** |
| User pastes a console error | **This skill** |
| "Data isn't showing" / "API error" / blank screen | **This skill** |
| "Works on desktop, broken on mobile" | **This skill** |
| "Broke after deploy" | **This skill** |
| Bug fix where root cause is already known from code | `feature-updater` (bug fix path) |
| User wants to add a feature to existing code | `feature-updater` |
| User wants to build something new | `feature-builder` |

**The key difference:** This skill starts in the **browser** (Chrome DevTools) to
diagnose, then moves to **code** to fix. The updater starts in **code** directly.

---

## Prerequisites

**Chrome DevTools MCP** — the primary diagnostic tool:
- `navigate_page` — load the affected page
- `list_console_messages` / `get_console_message` — JS errors, warnings, stack traces
- `list_network_requests` / `get_network_request` — failed API calls, wrong responses
- `take_screenshot` — capture current visual state
- `take_snapshot` — inspect DOM/a11y structure
- `evaluate_script` — inspect runtime state (Redux store, component state, DOM values)
- `click` / `fill` / `press_key` — reproduce interaction-triggered bugs
- `emulate` — reproduce viewport-specific or device-specific bugs
- `wait_for` — wait for state after interaction

If Chrome DevTools MCP is unavailable, fall back to `feature-updater` bug fix path
(code-only diagnosis).

---

## Subskill inventory

| Skill | When invoked | What it does |
|-------|-------------|-------------|
| `code-reviewer` | Step 7 — review the fix | Verify fix follows conventions |
| `testing-strategy` | Step 5 — write regression test | Test that fails before fix, passes after |
| `design-qa` | Step 8 — if visual bug | Verify fix matches Figma |
| `responsive-qa` | Step 8 — if layout/viewport bug | Test across breakpoints |
| `perf-audit` | Step 8 — if performance bug | Verify CWV improvement |
| `analytics-qa` | Step 8 — if tracking bug | Verify events fire correctly |
| `api-contract-qa` | Step 8 — if API/data bug | Validate response shape |

---

## Pipeline flow

```
Bug report (description + URL + optional screenshot/error)
    │
    ▼
┌─ Step 0: Gather bug context + create state file ───┐
│  Parse bug report, identify affected page, classify  │
│  Create bug-state-*.md                               │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 1: Reproduce in browser (Chrome DevTools) ────┐
│  Navigate → screenshot → console errors → network    │
│  Reproduce interaction if needed                     │
│  Output: initial evidence in state file              │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 2: Diagnose (triage tree) ────────────────────┐
│  Branch A: Console errors → stack trace              │
│  Branch B: Network failures → response inspection    │
│  Branch C: Visual bug → state/CSS inspection         │
│  Branch D: Intermittent → timing/race analysis       │
│  Output: diagnosis + root cause hypothesis           │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 3: Trace to code ────────────────────────────┐
│  Stack trace → file:line → read code → data flow    │
│  Confirm root cause in source code                  │
│  Output: confirmed root cause + fix location        │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 4: Fix the code ─────────────────────────────┐
│  Minimal diff, match existing patterns              │
│  Defensive fix if at external boundary              │
│  Follow component-styling/page-architecture    │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 5: Regression test (testing-strategy) ──┐
│  Write test that fails before fix, passes after     │
│  Check for same pattern elsewhere (grep)            │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 6: Verify fix in browser (Chrome DevTools) ──┐
│  Reload → re-check console/network/screenshot       │
│  Re-reproduce interaction → confirm bug is gone     │
│  Output: before/after evidence                      │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 7: Code review (code-reviewer) ─────────┐
│  Review fix against conventions                     │
│  Focus: minimal diff, no new anti-patterns          │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 8: Regression QA (relevant QA skills) ───────┐
│  Run QA skills matching the bug category            │
│  Focus: did the fix break anything else?            │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 9: Report ───────────────────────────────────┐
│  Structured diagnosis: symptom → root cause → fix   │
│  → verification → QA results                        │
└─────────────────────────────────────────────────────┘
```

---

## Check-in protocol

| After... | Ask... |
|----------|--------|
| Step 0 (context) | "I'll investigate [URL]. The bug sounds like [category]. Let me check." |
| Step 1 (reproduce) | "I can reproduce the issue. Here's what I see: [evidence]. Matches your report?" |
| Step 2 (diagnosis) | "Root cause identified: [explanation]. This is a [category] bug in [file]. Want me to fix it?" |
| Step 4 (fix) | "Fix applied. Here's the diff. Want me to verify in the browser and run QA?" |
| Step 8 (QA) | "Fix verified. QA results: [summary]. No regressions. Ready to present the report." |

**On diagnosis uncertainty:** If Step 2 produces multiple hypotheses, present them
ranked by likelihood and ask the user which to investigate first. Don't silently
pick one.

---

## State file: `./outputs/bug-state-[id].md`

Create at Step 0 for non-trivial bugs. Skip for obvious one-line fixes.

```markdown
# Bug State: [Short Description]
> Last updated: Step [N] — [timestamp]

## Bug Report
- **Reported by**: [user / ticket]
- **URL**: [affected page]
- **Description**: [what's broken]
- **Steps to reproduce**: [if provided]
- **Expected**: [what should happen]
- **Actual**: [what happens instead]

## Environment
- **Repo**: [repo name]
- **Framework**: Next.js | Astro
- **Viewport**: [if relevant]
- **Auth state**: [logged in / out / specific user type]

## Diagnostic Evidence

### Console Errors
- [error message — file:line]

### Network Failures
- [endpoint — status — response summary]

### Visual State
- Screenshot: `./outputs/bug-before-[id].png`

### Runtime State
- [Redux state, component state, DOM values inspected]

## Diagnosis
- **Category**: Console error | Network failure | Visual bug | Timing/race | Data mismatch
- **Root cause**: [one-sentence explanation]
- **Root cause location**: [file:line]
- **Confidence**: High | Medium | Low

## Fix
- **File(s) changed**: [list]
- **Approach**: [what was changed and why]
- **Regression test**: [test file and description]

## Verification
- Console errors after fix: [count]
- Network failures after fix: [count]
- Screenshot after fix: `./outputs/bug-after-[id].png`
- Bug reproduced after fix: No

## QA Results
- [relevant QA skill]: [PASS/FAIL]

## Progress
- [x] Step 0: Context gathered
- [x] Step 1: Reproduced
- [ ] Step 2: Diagnosed
- [ ] Step 3: Traced to code
- [ ] Step 4: Fixed
- [ ] Step 5: Regression test
- [ ] Step 6: Verified in browser
- [ ] Step 7: Code reviewed
- [ ] Step 8: QA passed
- [ ] Step 9: Reported
```

---

## Step 0: Gather bug context

Parse whatever the user provides:

| User gives... | Extract... |
|--------------|-----------|
| URL | Page to navigate to |
| Screenshot | Visual symptoms — what's broken |
| Console error | Error type, message, stack trace |
| Description | Keywords for category (crash, blank, wrong data, layout) |
| Bug ticket | All of the above + reproduction steps |

### Classify the bug category (initial hypothesis)

| Keywords | Likely category |
|----------|----------------|
| "crash," "white screen," "error" | Console error — JS runtime failure |
| "not showing," "blank," "missing data" | Network failure or data mismatch |
| "looks wrong," "broken layout," "overlapping" | Visual/CSS bug |
| "works sometimes," "intermittent," "race" | Timing/race condition |
| "only on mobile," "only on iPhone" | Viewport-specific bug |
| "after deploy," "was working yesterday" | Regression — check git diff |

---

## Step 1: Reproduce in browser

### 1a. Navigate to the page

```
navigate_page → url: [affected URL]
```

### 1b. Capture the initial state (all in parallel)

```
take_screenshot                                              → visual state
take_snapshot                                                → DOM/a11y structure
list_console_messages → types: ["error", "warn"]             → JS errors
list_network_requests → resourceTypes: ["xhr", "fetch"]      → API calls
```

Save screenshot:
```
take_screenshot → filePath: "./outputs/bug-before-[id].png"
```

### 1c. Reproduce interaction-triggered bugs

If the bug requires specific user actions:
1. `take_snapshot` → find the trigger element
2. Perform interaction: `click`, `fill`, `press_key`
3. Capture state again (screenshot + console + network)
4. Compare before/after

### 1d. Reproduce viewport-specific bugs

```
emulate → viewport: "[width]x[height]x[dpr][,mobile][,touch]"
navigate_page → type: "reload"
take_screenshot
```

### 1e. Present initial evidence

> "I've loaded [URL]. Here's what I see:
> - Console: [N errors, N warnings]
> - Network: [N failed requests]
> - Visual: [description of what's visible]
> Does this match the bug you're seeing?"

---

## Step 2: Diagnose — the triage tree

### First: check known patterns

Before running the full triage, read `references/common-bugs.md` and scan for a
matching pattern by symptom or error message. If a match is found:
1. Verify the match applies (same symptom can have different causes)
2. Jump directly to the fix location
3. Skip the triage tree if the match is confident

If no match, proceed with the triage tree below.

### Branch A: Console errors exist

```
list_console_messages → types: ["error"]
get_console_message → msgid: [each error ID]
```

**Common error patterns:**

| Error | Likely cause | Where to look |
|-------|-------------|---------------|
| `Cannot read properties of undefined` | Missing null check, API shape mismatch | Component rendering the field, or the selector |
| `X is not a function` | Wrong import, renamed/removed function | Import statement |
| `ChunkLoadError` | Deployment issue, stale cache | Next.js config, dynamic imports |
| `Unhandled promise rejection` | Saga/async error not caught | Saga try/catch |
| `Hydration mismatch` | SSR/client render divergence | Component using `window`/`Date` without `useEffect` |
| `Maximum update depth exceeded` | Infinite re-render loop | `useEffect` with wrong deps |

Extract the stack trace — it points to the exact file and line.

### Branch B: Network request failures

```
list_network_requests → resourceTypes: ["xhr", "fetch"]
```

For failed requests:
```
get_network_request → reqid: [request ID]
```

Inspect: URL (proxy path correct?), request body (params correct?), response
body (envelope valid?), status code.

| Status | Meaning |
|--------|---------|
| 401/403 | Auth expired/missing |
| 404 | Wrong endpoint path |
| 200 + `success: false` | Business logic error — read `message` |
| 200 + wrong data shape | Backend contract changed |
| CORS error | Calling backend directly (not through proxy) |
| No request fires | Component not mounting, saga not triggered |

### Branch C: Visual bug (no errors, no network failures)

Page loads fine but looks wrong. Dig into state and CSS:

```javascript
// Check what data the component has
() => {
  // Inspect Redux state
  const store = window.__REDUX_STORE__;
  if (store) return store.getState();
  return 'No Redux store found on window';
}
```

```javascript
// Check if elements are hidden by CSS
(element) => {
  const s = getComputedStyle(element);
  return {
    display: s.display, visibility: s.visibility,
    opacity: s.opacity, overflow: s.overflow,
    height: s.height, width: s.width,
    position: s.position, zIndex: s.zIndex
  };
}
```

| Symptom | Likely cause |
|---------|-------------|
| Blank area | Data not loaded, loading state stuck, display:none |
| Wrong data | Selector pulling from wrong slice, stale cache |
| Layout broken | Missing breakpoint, overflow, wrong flex direction |
| Styles wrong | Wrong token, CSS specificity issue, missing theme |
| Overlapping | z-index conflict, absolute positioning |
| Flickering | Re-render loop, font loading, image without dimensions |

### Branch D: Intermittent / timing bug

1. Race conditions — two API calls where order matters
2. Stale closures — handler captures old state
3. Debounce/throttle — fires too fast
4. Auth token expiry — happens after idle

Use `evaluate_script` to log state at key moments.

---

## Step 3: Trace to root cause in code

### Use the stack trace

Console error stack traces point to files and line numbers. Read those files.

### Trace the data flow (for data bugs)

```
Component renders undefined → props undefined → parent passes wrong data
→ selector returns wrong shape → Redux state unexpected
→ saga puts wrong data → API response different than expected
→ ROOT CAUSE: backend changed response, type not updated
```

### Trace the rendering flow (for CSS bugs)

```
Element invisible → display:none → media query → breakpoint wrong
→ ROOT CAUSE: MUI theme breakpoints changed in dependency update
```

### Read the code

Read the files identified by the trace. **Don't guess — read.**
- Component where error occurs
- Redux selector/hook providing data
- Service function making API call
- Type definition for expected shape

### Classify the root cause

| Root cause | Fix location |
|-----------|-------------|
| Missing null check | Component or selector |
| Wrong API path | Service file |
| Type mismatch (backend changed) | Types + transformers |
| Wrong selector | Selector function |
| Wrong prop passing | Parent component |
| CSS/styling issue | Component styles or theme |
| Stale useEffect dependency | Hook deps array |
| Race condition | Saga/async handling |
| Backend bug | NOT frontend — report to backend team |

Present diagnosis:
> "Root cause: [explanation]. The bug is in [file:line]. The fix is [approach].
> Want me to proceed?"

---

## Step 4: Fix the code

### Rules

- **Minimal diff** — fix only the bug
- **Match existing patterns** — follow the file's style
- **Backward compatible** — don't break callers

### Defensive fix (only at boundaries)

```tsx
// Root cause fix: type updated
// Defensive fix: null check for API boundary
const date = application.disbursementDate ?? 'Pending';
```

Don't add defensive checks everywhere — only at external boundaries (API response,
URL params, user input).

---

## Step 5: Regression test

**Invoke `testing-strategy`.**

Write a test that:
1. **Fails before the fix** (reproduces the bug)
2. **Passes after the fix** (verifies the fix)

Also: grep for the same pattern elsewhere. If `state.items.length` without a null
check caused this bug, search for the same pattern in other selectors.

---

## Step 6: Verify fix in browser

**Go back to Chrome DevTools.**

### 6a. Reload

```
navigate_page → type: "reload"
```

### 6b. Re-run the same checks from Step 1

```
take_screenshot → filePath: "./outputs/bug-after-[id].png"
list_console_messages → types: ["error", "warn"]
list_network_requests → resourceTypes: ["xhr", "fetch"]
```

### 6c. Re-reproduce the interaction

If the bug was interaction-triggered, perform the same actions. Confirm the bug
is gone.

### 6d. Compare before/after

- Console errors: [before count] → [after count]
- Network failures: [before count] → [after count]
- Visual: screenshot comparison

If NEW errors or failures appeared, the fix introduced a regression — go back to
Step 4.

---

## Step 7: Code review

**Invoke `code-reviewer`.**

Review the fix with focus on:
- Minimal diff (only the bug fix, nothing else)
- No new anti-patterns introduced
- Backward compatibility preserved
- Regression test follows testing-strategy patterns

---

## Step 8: Regression QA

**Invoke relevant QA skills** based on bug category.

### QA routing

| Bug category | QA skills |
|-------------|-----------|
| Visual/CSS bug | `design-qa` (if Figma) + `responsive-qa` |
| Layout/viewport bug | `responsive-qa` |
| API/data bug | `api-contract-qa` |
| Tracking bug | `analytics-qa` |
| Performance bug | `perf-audit` |
| Any bug | Console error check + screenshot on affected page |

### Shared component regression

If the fix touched a shared component, navigate to other pages that use it and verify
they still work:

```
navigate_page → url: [other page using the component]
take_screenshot
list_console_messages → types: ["error"]
```

---

## Step 9: Report

```markdown
## Bug Fix: [Short Description]

### Diagnosis

**Symptom**: [What the user saw]
**Root cause**: [What actually went wrong — detailed]
**Category**: [Console error | Network failure | Visual bug | Timing | Data mismatch]

### Evidence (from Chrome DevTools)

- Console: [error message and stack trace]
- Network: [failed requests and response details]
- Screenshots: before (`bug-before-[id].png`) → after (`bug-after-[id].png`)

### Fix

**File(s)**: [list with line numbers]
**Change**: [what was changed and why]

### Regression Test

**File**: [test file path]
**Description**: [what the test verifies]

### Verification

- Console errors: [before] → [after]
- Network failures: [before] → [after]
- Bug reproduced after fix: No
- QA: [results per skill]

### Ripple Check

- [Component] is used by [N] other pages — verified no regression
- Grepped for same pattern — [found N / found none]
```

---

### After reporting: update common-bugs reference

If the bug was caused by a **repeatable pattern** (not a one-off typo), append it to
`references/common-bugs.md`:

```markdown
### [Pattern Name]
**Added**: [date] | **Repo**: [repo or "all"]
**Symptom**: [what the user sees]
**Error**: [console error if applicable]
**Root cause**: [what's actually wrong]
**Fix**: [how to fix it]
**Grep to find more**: `grep -r "pattern" src/`
```

Skip this for one-off bugs (typos, copy-paste errors, env-specific issues).

---

## Diagnostic recipes (quick reference)

### "Data isn't showing"
```
list_network_requests → API call firing?
├── No → component not mounting, saga not triggered, useEffect missing
├── Error → check endpoint path, auth, request params
└── 200 OK → get_network_request → check response shape
    → evaluate_script → check Redux state
    ├── State has data → selector or prop passing wrong
    └── State empty → saga didn't store, or reducer wrong
        → take_snapshot → element in DOM?
        ├── Yes → CSS hiding it (display:none, overflow, opacity)
        └── No → conditional render is false
```

### "Page crashes / white screen"
```
list_console_messages → types: ["error"]
→ get_console_message → stack trace → file:line
→ Read code at that location
→ Usually: undefined access, bad import, missing error boundary
```

### "Works on desktop, broken on mobile"
```
emulate → mobile viewport → take_screenshot
→ evaluate_script → check overflow, hidden elements, touch targets
→ Read component's responsive CSS
→ Usually: missing breakpoint, wrong threshold, overflow
```

### "Broke after deploy"
```
list_console_messages → ChunkLoadError? Hydration error?
→ list_network_requests → stale assets?
→ evaluate_script → check __NEXT_DATA__
→ git diff the component
→ Usually: CSS regression, dep update side effect, env var change
```

### "Tracking event not firing"
```
list_network_requests → capture baseline
→ click/interact → list_network_requests again
→ New Segment call?
├── No → trackEventV2 not executing (handler, conditional, import)
└── Yes → get_network_request → check payload
    ├── Wrong name → fix event name in track call
    └── Missing props → fix property extraction
```

---

## Anti-hallucination rules for bug resolution

1. **Every diagnosis must be backed by Chrome DevTools evidence.** Don't say "the API
   is probably failing" — check `list_network_requests` and cite the reqid.
2. **Every root cause must be confirmed by reading the code.** Don't say "the selector
   is probably wrong" — read the selector file and cite the line.
3. **Before/after evidence is mandatory.** Take screenshots and capture console state
   before AND after the fix. The report must show the delta.
4. **Re-read the file before fixing it.** Don't fix from memory of Step 3 — re-read
   the file at Step 4 to ensure you're editing the current state.
5. **If diagnosis is uncertain, say so.** Present multiple hypotheses ranked by
   likelihood. Don't commit to a root cause you're not confident about.

---

## Interaction with other orchestrators

| From this skill | Hand off to | When |
|----------------|------------|------|
| **feature-updater** | Bug fix requires multi-file refactor | "Fixing this properly requires restructuring [component] — switching to updater workflow" |
| **feature-builder** | Bug reveals a missing feature | "This bug exists because [feature] was never built — needs the full pipeline" |
