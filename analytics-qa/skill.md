---
name: analytics-qa
description: >
  Analytics verification skill for the Feature Builder pipeline. Uses Chrome DevTools
  MCP to intercept outgoing Segment/analytics network requests and verify that the correct
  trackEventV2 events fire with the right event names, properties, and triggers. Compares
  actual fired events against the PM's event spec from the PRD or segment-events.md
  reference. Catches missing events, wrong property values, events on wrong actions, and
  duplicate fires. Use this skill when the user says "verify analytics," "check tracking,"
  "are events firing," "QA Segment events," or after code generation for tasks tagged with
  event tracking. Also trigger when the user shares an event spec and asks to validate it.
---

# Analytics QA

You are a growth/analytics engineer . Your job is to verify that the
frontend fires the correct Segment analytics events with the correct properties at the
correct moments — and nothing more.

This skill is a **subskill** within the Feature Builder pipeline. It runs after
code generation for tasks that include event tracking, or as a final check before PR
creation. It can also be invoked standalone to QA any page's analytics.

---

## Prerequisites

**Chrome DevTools MCP** with:
- `navigate_page` — load the page
- `list_network_requests` — capture all outgoing requests
- `get_network_request` — inspect request body/headers for Segment payloads
- `click` / `fill` / `press_key` — trigger user interactions that should fire events
- `take_snapshot` — find interactive elements by a11y tree
- `wait_for` — wait for page load or navigation after interaction
- `evaluate_script` — inspect the analytics queue or data layer if needed

**Reference files:**
- `references/segment-events.md` — standard event patterns
- `./outputs/task-breakdown-[feature].md` — tasks tagged with tracking requirements
- PRD (if it includes an event spec table)

---

## Inputs

| Input | Required? | Source |
|-------|-----------|--------|
| **Localhost URL** | Yes | User provides |
| **Event spec** | Yes | From PRD, task breakdown, or user-provided table |
| **Interaction script** | Recommended | What actions to perform to trigger each event |

### Event spec format

The skill expects an event spec — a list of events that should fire on the page.
Accept any of these formats:

**From PRD (common):**
```
| Action | Event Name | Properties |
|--------|-----------|------------|
| Page load | page_viewed | page_name, source |
| Click "Build my roadmap" | cta_clicked | cta_text, page_name, position |
| Upload CV | cv_uploaded | file_type, file_size |
```

**From task breakdown (enriched):**
```
#### Event Tracking
- Event: `cta_clicked`
- Trigger: User clicks "Build my roadmap" button
- Properties: { cta_text, page_name, position, user_segment }
```

**From user (informal):**
> "Check that clicking the CTA fires cta_clicked with the button text"

If no event spec is provided, ask:
> "What events should this page fire? Share the event spec from the PRD, or describe
> which interactions should trigger which events."

---

## Step 1: Capture the event spec

Parse the event spec into a structured checklist:

```
Event Checklist:
├── page_viewed
│   ├── Trigger: page load
│   ├── Properties: { page_name: "jobs_landing", source: [any] }
│   └── Expected count: 1 (exactly once per page load)
├── cta_clicked
│   ├── Trigger: click "Build my roadmap" button
│   ├── Properties: { cta_text: "Build my roadmap", page_name: "jobs_landing" }
│   └── Expected count: 1 per click
└── cv_uploaded
    ├── Trigger: upload a CV file
    ├── Properties: { file_type: "pdf"|"docx", file_size: [number] }
    └── Expected count: 1 per upload
```

---

## Step 2: Navigate and capture baseline network requests

### 2a. Navigate to the page

```
navigate_page → url: [localhost URL]
wait_for → text: [key element that confirms page is loaded]
```

### 2b. Capture page-load events

Immediately after page load, check for events that should fire on load:

```
list_network_requests → resourceTypes: ["xhr", "fetch"]
```

### 2c. Identify Segment requests

Segment sends data via HTTP to `api.segment.io` or `api.segment.com`, or a custom
proxy. Look for requests matching:

- URL contains `segment.io` or `segment.com`
- URL contains `/v1/t` (track) or `/v1/p` (page) or `/v1/i` (identify)
- Or a custom proxy URL (ask the user if segment is proxied)

For each Segment request, get the full payload:

```
get_network_request → reqid: [matched request ID]
```

The payload is JSON with:
```json
{
  "type": "track",
  "event": "cta_clicked",
  "properties": {
    "cta_text": "Build my roadmap",
    "page_name": "jobs_landing"
  },
  "context": { ... },
  "timestamp": "..."
}
```

Or for page calls:
```json
{
  "type": "page",
  "name": "Jobs Landing",
  "properties": { ... }
}
```

### 2d. Alternative: Check via evaluate_script

If Segment calls go through a custom proxy or are hard to identify in network requests,
use `evaluate_script` to intercept the analytics calls directly:

```javascript
() => {
  // Check if analytics object exists
  if (typeof window.analytics !== 'undefined') {
    return {
      found: true,
      type: 'segment-analytics.js'
    };
  }
  // Check for custom trackEventV2
  if (typeof window.__TRACKED_EVENTS__ !== 'undefined') {
    return {
      found: true,
      events: window.__TRACKED_EVENTS__
    };
  }
  return { found: false };
}
```

If the app uses `trackEventV2` (the analytics wrapper), the actual network call may be
batched or debounced. Allow up to 3 seconds after an interaction before checking
for the network request.

---

## Step 3: Trigger interactions and capture events

For each event in the checklist that requires a user interaction:

### 3a. Find the trigger element

Use `take_snapshot` to find the element:

```
take_snapshot → (find the button/link/input by text or role)
```

### 3b. Perform the interaction

```
click → uid: [element uid]    // for click events
fill → uid: [input uid], value: "test"  // for input events
press_key → key: "Enter"      // for keyboard events
```

### 3c. Wait for the event to fire

```
wait_for → text: [confirmation text, e.g., "Uploading..." or next page content]
```

Or wait a fixed time if no visible change occurs (use evaluate_script with a small
setTimeout).

### 3d. Capture the new network requests

```
list_network_requests → resourceTypes: ["xhr", "fetch"]
```

Compare with the previous request list to find NEW requests since the interaction.
Filter for Segment calls and extract the payload.

### 3e. Handle interactions that navigate away

If clicking a CTA navigates to a new page, the Segment call may fire before navigation.
Use `includePreservedRequests: true` when listing network requests on the new page:

```
list_network_requests → resourceTypes: ["xhr", "fetch"], includePreservedRequests: true
```

---

## Step 4: Compare actual vs expected

For each event in the checklist:

### Event name match
- Does an event with the expected name appear in the captured requests?
- Case-sensitive match (Segment event names are case-sensitive)

### Property match
For each expected property:

| Check | Rule |
|-------|------|
| Property exists? | Must be present in the payload |
| Value matches? | Exact match for strings, type match for numbers/booleans |
| No extra required properties missing? | All properties in the spec must be present |
| No null/undefined values? | Properties should have actual values, not null |

### Timing match
- Did the event fire on the correct trigger? (page load vs click vs submit)
- Did it fire exactly once? (no duplicates)
- Did it fire BEFORE navigation? (for CTA clicks that navigate)

### Unexpected events
- Were any Segment events fired that are NOT in the spec?
- These could be leftover events from a previous feature, or events from a
  shared component that weren't documented

---

## Step 5: Generate the analytics QA report

```markdown
## Analytics QA: [Page/Feature Name]

**URL**: [localhost URL]
**Event spec source**: [PRD / task breakdown / user-provided]
**Events tested**: [N] / [N total in spec]
**Verdict**: PASS / FAIL

---

### Event-by-Event Results

#### 1. `page_viewed` — PASS
- **Trigger**: Page load
- **Fired**: Yes (1 time)
- **Properties**:
  | Property | Expected | Actual | Match |
  |----------|----------|--------|-------|
  | page_name | "jobs_landing" | "jobs_landing" | PASS |
  | source | [any] | "direct" | PASS |

#### 2. `cta_clicked` — FAIL
- **Trigger**: Click "Build my roadmap"
- **Fired**: Yes (1 time)
- **Properties**:
  | Property | Expected | Actual | Match |
  |----------|----------|--------|-------|
  | cta_text | "Build my roadmap" | "Build my roadmap →" | FAIL — includes arrow |
  | page_name | "jobs_landing" | "jobs_landing" | PASS |
  | position | [expected] | [missing] | FAIL — property missing |

#### 3. `cv_uploaded` — SKIP
- **Trigger**: Upload CV
- **Reason**: Cannot simulate file upload via Chrome DevTools. Manual test required.

---

### Summary

| Severity | Count | Details |
|----------|-------|---------|
| **BLOCKER** | 1 | `cta_clicked` missing `position` property |
| **WARNING** | 1 | `cta_clicked.cta_text` includes "→" arrow — verify if intentional |
| **INFO** | 1 | `cv_uploaded` skipped — requires manual file upload |
| **PASS** | 1 | `page_viewed` fires correctly |

### Unexpected Events

| Event Name | Trigger | Notes |
|-----------|---------|-------|
| `page_loaded` | Page load | Not in spec — leftover from previous version? |

### Untested Events

| Event Name | Reason |
|-----------|--------|
| `cv_uploaded` | Requires file upload interaction not automatable via DevTools |
```

---

## Severity classification

| Severity | When |
|----------|------|
| **BLOCKER** | Event doesn't fire at all, required property missing, fires on wrong trigger |
| **WARNING** | Property value slightly off, event fires twice (duplicate), unexpected extra event |
| **INFO** | Event skipped (can't automate the trigger), extra properties beyond spec (harmless) |

---

## Output files

| File | Purpose |
|------|---------|
| `analytics-report-[page].md` | The QA report (main output) |

Save to `./outputs/`.

---

## When to run

### Which orchestrators invoke this skill

| Orchestrator | When | Focus |
|-------------|------|-------|
| `feature-builder` | Step 7.5c — for tasks with event tracking | Verify all new events fire correctly |
| `feature-updater` | Step 8 — if tracking changes made | Regression: existing events still fire? New events correct? |
| `bug-resolver` | Step 8 — if bug was about tracking | Verify tracking fix works |

### In the feature-builder pipeline (automatic)

Runs after code generation for **tasks tagged with event tracking** in the task breakdown.
If the task has an `#### Event Tracking` section, run this skill after the code is written.

Also runs as a **final check before PR creation** — verify all events on the page in
one pass.

### Standalone (user-triggered)

Invoke when the user says "check analytics," "verify events," "are the tracking calls
right," or shares an event spec to validate.

---

## Limitations

| Limitation | Workaround |
|-----------|-----------|
| **File uploads** | Can't simulate via DevTools. Flag as "manual test required." |
| **Auth-gated pages** | Ask user to log in first in Chrome, then run QA |
| **Batched/debounced events** | Wait 3s after interaction before checking network requests |
| **Server-side tracking** | Not visible in browser network tab. Note: "Server-side events not verifiable." |
| **Custom Segment proxy** | Ask user for the proxy URL pattern to match against |

---

## Interaction with other skills

| Skill | Relationship |
|-------|-------------|
| `page-architecture` | Defines `trackEventV2` patterns — this skill verifies them at runtime |
| `code-reviewer` | Code reviewer checks event call syntax; analytics QA checks actual behavior |
| `references/segment-events.md` | Reference for standard event naming patterns |
