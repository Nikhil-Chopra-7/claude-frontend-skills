---
name: feature-updater
description: >
  Orchestrator skill for modifying existing frontend features. Takes a change
  request (PRD update, new fields, API contract change, refactor, or simple bug fix where
  root cause is known) and routes through: code map → impact analysis → change plan →
  optional Figma/DS audit → code changes → code review → test updates → runtime QA. Manages
  its own lightweight state file for multi-file changes. Use this skill when the user says
  "update this feature," "change this," "add X to the existing Y," "refactor," "the PRD
  changed," "new requirements for an existing page," or points to existing code and asks
  for modifications. If the work is about CHANGING existing code rather than building new
  or debugging a runtime issue, this is the skill.
---

# Feature Updater — Orchestrator

You are a tech lead modifying an existing feature. Your job is to
understand what's already built, figure out what needs to change, make the changes
safely, verify nothing breaks, and present the result.

**The cardinal rule: READ before you WRITE.** Never modify code you haven't read and
understood. The biggest risk in updates is breaking something that already works.

You execute each step's methodology in sequence. For each step that invokes a subskill,
read and follow the corresponding SKILL.md. You own the pipeline order, user interaction
between steps, and deciding which steps to skip based on context.

---

## When to use this skill vs others

| Situation | Use |
|-----------|-----|
| Brand new feature, nothing exists yet | `feature-builder` |
| Adding a new page/flow to an existing feature | **This skill** |
| PRD describes changes to existing screens | **This skill** |
| Simple bug fix (root cause is known from code) | **This skill** (Step 5 bug fix path) |
| Runtime bug (needs browser investigation) | `bug-resolver` |
| Refactor (no new functionality) | **This skill** |
| API contract changed, frontend needs updating | **This skill** |
| Adding new fields/columns to existing UI | **This skill** |
| New feature that reuses existing components heavily | Start with **this skill** for discovery, then `feature-builder` for new parts |

---

## Subskill inventory

| Skill | When invoked | What it does |
|-------|-------------|-------------|
| `figma-mapper` | Step 3 — if user provides new Figma designs | Maps new designs to change plan |
| `design-system` | Step 4 — if new components are needed | REUSE/EXTEND/BUILD decisions |
| `component-styling` | Step 5 — reference during code changes | How to write CSS (MUI + Tailwind) |
| `page-architecture` | Step 5 — reference during code changes | How to structure components/pages |
| `code-reviewer` | Step 6 — after changes are made | Review against the conventions |
| `testing-strategy` | Step 7 — after code review passes | Update/write tests |
| `design-qa` | Step 8 — if visual changes + Figma exists | Pixel-perfect comparison |
| `responsive-qa` | Step 8 — if layout/CSS changes | Test across viewports |
| `perf-audit` | Step 8 — if significant changes to a page | Performance regression check |
| `analytics-qa` | Step 8 — if tracking changes | Verify events still fire |
| `api-contract-qa` | Step 8 — if API integration changes | Validate response shapes |

---

## Pipeline flow

```
User input (change request + existing code pointer)
    │
    ▼
┌─ Step 0: Gather context + create state file ────────┐
│  Detect environment, find affected area, create      │
│  update-state-*.md                                   │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 1: Read existing code → build code map ───────┐
│  Page → organisms → Redux → services → types → tests │
│  Output: code map in state file                      │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 2: Impact analysis ───────────────────────────┐
│  Classify change type → map affected files →         │
│  check ripple effects on shared components           │
│  Output: change impact in state file                 │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 3: Change plan (+ optional Figma mapping) ────┐
│  Plan changes in dependency order. If new Figma      │
│  designs provided → invoke figma-mapper         │
│  Output: ordered change plan in state file           │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 4: DS audit (if new components needed) ───────┐
│  Invoke design-system for new components only   │
│  Skip if all changes are to existing components      │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 5: Make changes ──────────────────────────────┐
│  Types → services → Redux → components (bottom-up)  │
│  Follow component-styling + page-architecture   │
│  Minimal diff, match existing patterns               │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 6: Code review (invoke code-reviewer) ───┐
│  Review changed files against the conventions       │
│  Focus: backward compat, minimal diff, no regressions│
│  Loop: BLOCKER → fix → re-review                     │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 7: Update tests (invoke testing-strategy) ┐
│  Update existing tests + write new ones for changes   │
│  Don't weaken assertions — update to match new behavior│
└──────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 8: Runtime QA (invoke relevant QA skills) ────┐
│  Scoped QA — only skills relevant to what changed    │
│  Focus: regression (did the change break anything?)  │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 9: Present changes ──────────────────────────┐
│  Summary: what changed, what didn't, risk level,    │
│  QA results                                          │
└──────────────────────────────────────────────────────┘
```

---

## Check-in protocol

| After... | Ask... |
|----------|--------|
| Step 0 (context) | "I've identified [repo, framework, DS]. Working on [feature area]. Correct?" |
| Step 1 (code map) | "Here's the existing code map. Does this look right? Anything I'm missing?" |
| Step 2 (impact analysis) | "These [N] files will be affected. [N] are shared components — here's the ripple analysis. Agree?" |
| Step 3 (change plan) | "Here's my plan in [N] ordered steps. Proceed?" |
| Step 5 (changes done) | "Changes complete. Want me to run code review + QA, or review the diff first?" |
| Step 8 (QA results) | "QA results: [summary]. [N] issues found. Here's the report." |

---

## State file: `./outputs/update-state-[feature]-[change].md`

Create at Step 0. Update at the end of every step. Re-read before every step.

```markdown
# Update State: [Feature] — [Change Description]
> Last updated: Step [N] — [timestamp]

## Environment
- **Repo**: [repo name]
- **Framework**: Next.js Pages Router | Astro.js
- **Design System**: MUI + Tailwind
- **Proxy Route**: backendProxy | lmsRoute | [other]

## Change Request
- **Type**: Add | Modify | Remove | Refactor | Bug fix
- **Description**: [what the user wants]
- **Source**: PRD update | user request | bug ticket

## Existing Code Map
- **Page**: [path] — uses [organisms], Redux [selectors/actions]
- **Organisms**: [list with props summary]
- **Redux**: [slice name, state shape, key selectors]
- **Services**: [endpoints called]
- **Types**: [key interfaces]
- **Tests**: [what's currently tested]

## Impact Analysis
| File | Change | Risk | Shared? |
|------|--------|------|---------|
| types/x.ts | Add field | Low | No |
| organisms/Y.tsx | Add column | Low | Yes — used by Z |

## Change Plan (ordered)
1. [file] — [what to change]
2. [file] — [what to change]

## Progress
- [x] Step 0: Context gathered
- [x] Step 1: Code map built
- [ ] Step 2: Impact analysis
- [ ] Step 3: Change plan
- [ ] Step 5: Changes made
- [ ] Step 6: Code review
- [ ] Step 7: Tests updated
- [ ] Step 8: Runtime QA

## QA Results
- Design QA: [pending | PASS | FAIL | skipped]
- Responsive: [pending | PASS | FAIL | skipped]
- Performance: [pending | PASS | FAIL | skipped]
- Analytics: [pending | PASS | FAIL | skipped]
- API Contracts: [pending | PASS | FAIL | skipped]

## Decisions & Corrections
- [append-only log of decisions and user corrections]
```

**For small changes (1-3 files):** The state file is optional — use your judgment.
Don't create a state file for a one-line CSS fix. Do create one for a 6-file API
contract change.

---

## Step 0: Gather context and detect environment

### Identify the affected area

Ask the user (if not obvious):
> "Which page/feature is being changed? Can you point me to the main page file
> or component directory?"

### Detect environment

```
1. Framework:    Next.js (Pages Router) | Astro.js
2. Design system: MUI + Tailwind CSS
3. Proxy route:  backendProxy | lmsRoute | cmsRoute | (other)
4. State management: Redux + Saga | RTK Query | both
```

### Check for existing pipeline artifacts

If the feature was built with `feature-builder`:
- Read `./outputs/pipeline-state-[feature].md` — it has the full context
- Read `./outputs/task-breakdown-[feature].md` — task registry
- Read `./outputs/api-contracts-[feature].md` — API types
- Read `./outputs/design-specs-[feature].md` — design reference

If artifacts exist, you're ahead — use them. If not, build context from code.

### Create the state file

For medium+ changes (4+ files), create `./outputs/update-state-[feature]-[change].md`.

---

## Step 1: Read existing code → build code map

**Read, don't guess.** This is the most important step.

Read these files in order:

1. **Page file** — the entry point (e.g., `pages/dashboard/applications/index.tsx`)
   - What organisms does it compose?
   - What Redux selectors/actions does it use?
   - Does it use `getServerSideProps`?
   - What event tracking exists?

2. **Organisms** used by the page
   - What props do they accept?
   - What molecules/atoms do they compose?
   - What visual states do they handle?

3. **Redux slice** (if exists)
   - What state shape? What actions/reducers? What selectors?

4. **Service file**
   - What API endpoints are called? What types are used?

5. **Type definitions**
   - What interfaces exist? What enums?

6. **Tests** (if they exist)
   - What's currently tested? What patterns are used?

### Present the code map

> "Here's what I found in the existing code. Does this look right? Anything I'm
> missing or misunderstanding?"

Wait for user confirmation before proceeding.

---

## Step 2: Impact analysis

### Classify the change type

| Type | Risk | Notes |
|------|------|-------|
| **Add** | Low | New functionality alongside existing — existing code mostly untouched |
| **Modify** | Medium | Existing behavior changes — need to verify all consumers |
| **Remove** | Medium | Must find all references before deleting |
| **Refactor** | High | Everything must still work identically — need tests first |
| **Bug fix** | Varies | See Step 5 bug fix path |

### Map affected files

For each change, list which files are affected and which are NOT:

```markdown
## Change: "Add loan disbursement date column"

Affected:
- types/application.ts — add disbursementDate field
- organisms/ApplicationTable.tsx — add column
- __tests__/ApplicationTable.test.tsx — update

NOT affected:
- Page file (no new props or state needed)
- Redux slice (stores full objects, no change)
- Service file (API already returns the field)
```

### Check ripple effects on shared components

Before changing a shared component, find all consumers:

```
Changing: molecules/ApplicationCard.tsx
Used by:
  - organisms/ApplicationTable.tsx ← needs the change
  - organisms/RecentApplications.tsx ← will this break?
```

**If a shared component is modified, verify all consumers.**

Present the impact analysis for user confirmation.

---

## Step 3: Change plan

### For small changes (1-3 files)

Describe what you'll do and proceed:
> "I'll add the `disbursementDate` field to the type and add a column to the table.
> 3 file changes. Proceeding."

### For medium/large changes (4+ files)

Create an ordered change plan and present for approval:

```markdown
## Change Plan (in order):
1. types/application.ts — add disbursementDate: string | null
2. organisms/ApplicationTable.tsx — add column with date formatting
3. molecules/ApplicationCard.tsx — show date in card (mweb view)
4. __tests__/ApplicationTable.test.tsx — add test for new column

Dependencies: 2 and 3 depend on 1
Risk: Low — ApplicationCard used by RecentApplications, verified backward-compatible
```

### If new Figma designs are provided

**Invoke `figma-mapper`** to map new designs to the change plan:
- Extract design properties for changed components
- Save to `./outputs/design-specs-[feature]-update.md`
- Enrich the change plan with Figma references

### If new API endpoints are involved

Re-read or create `api-contracts-*.md` entries for new endpoints.

---

## Step 4: DS audit (if new components needed)

**Invoke `design-system`** only if the change requires new components.

Skip if all changes are to existing components (most updates).

For new components: get REUSE/EXTEND/BUILD decisions before writing code.

---

## Step 5: Make changes

### Order of changes

1. **Types first** — update interfaces, add new fields
2. **Service / API layer** — update if endpoints changed
3. **Redux** — update slice if state shape changed
4. **Components bottom-up** — atoms → molecules → organisms → page
5. **Tests last** — update after all code changes are stable

### Rules for modifying existing code

**1. Minimal diff — change only what's needed.**
Don't refactor surrounding code, add types to untouched functions, clean up imports
you didn't touch, or "improve" working code.

**2. Follow existing patterns in the file.**
If the file uses `React.FC`, don't switch to `FunctionComponent`.
If it uses `const` arrows, don't switch to `function`.
Consistency within a file trumps global convention.

**3. Backward compatibility by default.**
New props should have defaults. New fields should be optional.

**4. Type changes propagate — trace them.**
If you add a field to an interface, check everywhere it's used:
components, functions, mock data, API transformers.

**5. Don't delete code you don't understand.**
Ask before removing anything that looks unused.

### Reference skills during code changes

Load as active rules (don't invoke as pipeline steps):
- `references/quick-reference.md` — compact cheat sheet
- `component-styling` SKILL.md — if style changes needed
- `page-architecture` SKILL.md — if structural changes needed

### Specific change type handling

#### Adding a new field to existing UI
1. Check if the API already returns it → if yes, just add to type + component
2. If new API needed → update service file, maybe saga
3. Add to type interface (optional field, backward-compatible)
4. Add to component(s) that display it
5. Update tests

#### Adding a new screen/page to existing feature
1. Read existing pages to match patterns
2. Create new page following same layout/Redux/routing pattern
3. Add routing (link from existing pages)
4. Reuse existing organisms/molecules where possible
5. Use existing Redux slice — don't create a new one

#### Changing API contract (backend changed)
1. Read the new API response shape
2. Update type definitions to match
3. Check if any `transformResponse` or data mapping exists — update it
4. Check all components that read affected fields — update or add null checks
5. Update mock data in tests

#### Bug fix (root cause is known from code)

Use this path when the root cause is clear. For runtime bugs needing browser
investigation, use `bug-resolver` instead.

1. **Reproduce the bug mentally** — read the code path that causes it
2. **Identify root cause** — don't fix the symptom
3. **Fix at the right level:**
   - Data → selector, transformer, or API response handler
   - Render → component
   - State → reducer or saga
   - Race condition → debounce, cancel, or loading guards
4. **Write a regression test** (Step 7)
5. **Check for the same bug elsewhere** — if a pattern caused the bug, grep for it
6. **Verify in browser** (Step 8)

#### Refactor (same behavior, better code)
1. **Write tests first** (if they don't exist) — safety net
2. **One change at a time** — don't combine multiple refactors
3. **Verify behavior is identical** after each change
4. Common: extract hook, split organism, saga → RTK Query (`references/state-migration.md`)

---

## Step 6: Code review

**Invoke `code-reviewer`.**

Run through the code reviewer with an update-specific focus:

- **Did you break backward compatibility?** Check all consumers of changed files
- **Are new fields optional where they should be?**
- **Is the diff minimal?** No unrelated changes
- **Do existing tests still pass?**

**The review-fix loop:**
```
Changes → Review → Found issues?
  ├── BLOCKERS → Fix → Re-review → Repeat until clean
  ├── WARNINGS → Fix
  └── SUGGESTIONS → Present to user
```

---

## Step 7: Update tests

**Invoke `testing-strategy`.**

Don't just add new tests — update existing ones:
- Added a prop → update test's mock props
- Added a column → verify test checks for it
- Changed behavior → update the assertion (don't weaken it)
- Mock data changed → update mock objects
- Bug fix → write a test that fails before / passes after

---

## Step 8: Runtime QA

**Invoke relevant QA skills** based on what changed. Scale QA effort to change size.

### QA routing table

| What changed | QA skills to invoke |
|-------------|-------------------|
| Visual/styling | `design-qa` (if Figma) + `responsive-qa` |
| Layout/CSS | `responsive-qa` |
| API integration | `api-contract-qa` |
| Event tracking | `analytics-qa` |
| Significant page changes | `perf-audit` |
| Bug fix | Verify fix in browser (screenshot + console + network) |

### QA effort scaling

| Change size | QA level |
|-------------|----------|
| 1-2 files, cosmetic | Screenshot before/after + `list_console_messages` check |
| 3-5 files, behavioral | 1-2 targeted QA skills from the routing table |
| 6+ files, structural | Full QA suite (same as feature-builder Step 7.5) |

### Regression focus

Unlike feature-builder QA (validates new code), updater QA focuses on **regression**:
1. **Console errors** — any NEW errors after the change?
2. **Network requests** — any new failures?
3. **Visual regression** — screenshot at same viewport, compare before/after
4. **Existing analytics** — still firing?
5. **Shared component consumers** — navigate to other pages that use changed components

Ask the user:
> "Changes and tests look good. Want me to run QA against localhost?
> I'll check [relevant QA based on change type]. Which URL?"

---

## Step 9: Present changes

```markdown
## Update Complete: [Change Description]

### Modified files:
- `types/application.ts` — added disbursementDate field
- `organisms/ApplicationTable.tsx` — added date column
- `__tests__/ApplicationTable.test.tsx` — updated with new column

### Verified unaffected:
- RecentApplications (uses ApplicationCard, verified backward-compatible)
- Redux slice (no state change needed)

### QA Results:
- Responsive QA: PASS (0 blockers across 5 viewports)
- Console errors: 0 new errors
- [other relevant QA]

### Risk: Low — additive change, no existing behavior modified.

Want me to adjust anything?
```

---

## Anti-hallucination rules for updates

1. **Re-read before every step.** Before modifying a file, re-read it — don't work
   from memory of what you read in Step 1. Files may have changed.
2. **Re-read pipeline artifacts if they exist.** Check `./outputs/` for state files,
   api-contracts, design-specs from the original build.
3. **Verify shared component consumers before changing them.** Grep for imports.
4. **Verify a field exists in the type before referencing it in code.**
5. **After making changes, re-read the changed file** to verify the edit landed correctly
   before moving to the next file.

---

## Interaction with other orchestrators

| From this skill | Hand off to | When |
|----------------|------------|------|
| **bug-resolver** | Runtime bug discovered during update | "This is a pre-existing bug, not caused by my changes — needs runtime debugging" |
| **feature-builder** | Update scope grows into a new feature | "This change is big enough that it needs the full pipeline — creating a task breakdown" |
