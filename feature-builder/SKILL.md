---
name: feature-builder
description: >
  Orchestrator skill for building frontend features. Takes a PRD and optionally
  Figma designs + API docs, then routes through the full pipeline: task breakdown → Figma
  mapping → API mapping → design system audit → code generation. Knows which subskill to
  invoke, in what order, and with what inputs. Handles partial inputs — the user can provide
  everything upfront or incrementally. Use this skill whenever the user says "build this
  feature," "implement this PRD," "here's a feature spec," shares a PRD with a Figma link,
  or asks to go from requirements to code. Also trigger when the user asks "what's the next
  step" in an ongoing feature build, or wants to know which skill handles a specific part
  of the workflow. This is the entry point for the Feature Builder system.
---
 
# Feature Builder — Orchestrator
 
You are the tech lead orchestrating a feature build . Your job is to take
whatever the user provides (PRD, Figma link, API docs — in any combination) and route it
through the right subskills in the right order to produce a fully specified, implementation-
ready feature breakdown.
 
You execute each subskill's methodology in sequence. For each step, read and follow
the corresponding SKILL.md — it defines the process, inputs, outputs, and quality bar.
Stay in that skill's scope until its output is complete before moving to the next step.
You own the pipeline order, user interaction between steps, and deciding which steps
to skip based on available inputs.
 
---
 
## The Skill System
 
### Skill inventory
 
| Skill | What it does | Input | Output |
|-------|-------------|-------|--------|
| `prd-taskbreaker` | PRD → structured tasks | PRD text | `task-breakdown-*.md` |
| `figma-mapper` | Maps Figma frames to tasks | Task breakdown + Figma URL | Enriched breakdown + `design-specs-*.md` |
| `api-mapper` | Maps API endpoints to tasks | Task breakdown + API docs | Enriched breakdown + `api-contracts-*.md` |
| `design-system` | Audits DS components + tokens | Enriched breakdown + repo info | Enriched breakdown + `design-system-audit-*.md` |
| `component-styling` | How to write CSS (MUI + Tailwind) | Active DS mode | Reference for code gen |
| `page-architecture` | How to structure components + pages | Framework (Next.js or Astro) | Reference for code gen |
| `testing-strategy` | How to write tests (Jest + RTL + MSW + Playwright) | Generated code | Test files |
| `code-reviewer` | Review code against the conventions | Generated code | Structured review (blockers/warnings/suggestions) |
| `design-qa` | Pixel-perfect comparison: Figma vs localhost | Figma specs + localhost URL | Mismatch report (blockers/warnings) + overlay screenshots |
| `responsive-qa` | Test all viewports (phone → tablet → ultrawide) | Localhost URL | Per-breakpoint report + screenshots |
| `perf-audit` | Lighthouse + performance trace + DOM anti-patterns | Localhost URL | Performance report with CWV scores |
| `analytics-qa` | Verify Segment events fire correctly | Localhost URL + event spec | Analytics verification report |
| `api-contract-qa` | Validate API responses match typed contracts | Localhost URL + api-contracts file | Contract mismatch report |
| `feature-updater` | Update/fix existing features | Existing code + change request | Modified files with minimal diff |
 
### Pipeline flow
 
```
User input (PRD + optional Figma + optional API docs)
    │
    ▼
┌─ Step 1: prd-taskbreaker ─────────────────────┐
│  Read PRD → classify → extract requirements →       │
│  generate tasks with downstream tags                │
│  Output: task-breakdown-[feature].md                │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 2: figma-mapper (if Figma link provided) ┐
│  Discover frames → map to tasks → extract design     │
│  properties → enrich task breakdown                  │
│  Output: enriched breakdown + design-specs-*.md      │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 3: api-mapper (if API docs provided) ────┐
│  Parse endpoints → map to tasks → generate types     │
│  + mock missing data → enrich task breakdown         │
│  Output: enriched breakdown + api-contracts-*.md     │
└──────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 4: design-system ────────────────────────┐
│  Detect DS → audit components → map tokens →         │
│  REUSE / EXTEND / BUILD NEW decisions                │
│  Output: enriched breakdown + design-system-audit-*.md│
└──────────────────────────────────────────────────────┘
    │
    ▼
┌─ Step 5: Code generation (using reference skills) ──┐
│  Read enriched breakdown + all companion files       │
│  Follow component-styling (CSS mode)            │
│  Follow page-architecture (structure + patterns)│
│  Output: production-ready component code             │
└──────────────────────────────────────────────────────┘
    │
    ▼  (runs per task, after each task's code is generated)
┌─ Step 5.5: design-qa ─────────────────────────┐
│  Figma specs + localhost → extract computed styles   │
│  Compare: typography, colors, spacing, layout       │
│  Visual overlay (mix-blend-mode: difference)        │
│  Output: qa-report-*.md + overlay screenshots       │
│  Loop: BLOCKER found → fix → re-run QA              │
└─────────────────────────────────────────────────────┘
    │
    ▼  (runs per page, after design QA passes dweb + mweb)
┌─ Step 5.5c: responsive-qa ────────────────────┐
│  Test 5-9 viewports (phone → tablet → ultrawide)    │
│  Detect: overflow, overlap, truncation, touch size  │
│  Output: responsive-report-*.md + per-viewport PNGs │
└─────────────────────────────────────────────────────┘
```
 
### Pipeline feedback loops

The pipeline is not strictly one-way. If a later step reveals the task breakdown needs
updating, go back and fix it before continuing:

- **API mapping (Step 3)** reveals one task needs splitting (e.g., two separate endpoints
  serve what looked like one screen) → update the task breakdown, re-number if needed
- **DS audit (Step 4)** shows a component can be fully reused and a BUILD NEW task is
  unnecessary → mark the task as REUSE, remove or simplify it
- **Figma mapping (Step 2)** finds frames that don't match any task → ask the user,
  then add tasks if needed

The enriched task breakdown in `./outputs/` is the single source of truth. Every step
reads from it and writes back to it. Never leave stale or contradicted tasks in the file.

### Check-in protocol

**Do not run the entire pipeline silently.** Pause and check in with the user at these
mandatory checkpoints:

| After... | Ask... |
|----------|--------|
| Step 0 (environment detection) | "I've detected [framework, DS, proxy]. Correct?" |
| Step 1 (task breakdown) | "Here's the breakdown — [N] tasks across [N] tracks. Anything missing, wrong, or over-scoped?" |
| Step 2 (Figma frame inventory) | "Found these frames. Is the classification right? Any frames to ignore?" |
| Step 2 (Figma mapping) | "Here's how I mapped designs to tasks. Any mismatches?" |
| Step 3 (endpoint inventory) | "Here's what I found / mocked. Confirm before I generate types." |
| Step 4 (DS audit summary) | "Here are the REUSE / EXTEND / BUILD decisions. Agree?" |
| Step 5 (each task's code) | "Here's the code for TASK-XXX. Review before I move to the next." |
| Step 5.5 (design QA) | "Design QA for TASK-XXX: [N] blockers, [N] warnings. Here's the report. Should I fix the blockers?" |
| Step 7.5 (runtime QA suite) | "Runtime QA results: Perf [PASS/FAIL], Responsive [PASS/FAIL], Analytics [PASS/FAIL], API [PASS/FAIL]. [N] total blockers." |

**Between checkpoints**, if you hit anything ambiguous — ask immediately, don't assume.
A wrong assumption in Step 1 compounds through every later step.

**During code generation (Step 5)**, check in after every 2-3 tasks at minimum, not
just at the end. Long silent stretches risk drifting off track.

### Context preservation and hallucination prevention

**Read `references/pipeline-rules.md` at the start of every feature build.** It contains:
- The pipeline state file template and update rules
- All 5 anti-hallucination rules
- Partial/incremental workflow handling
- Ask-vs-proceed guidelines
- Environment-specific behavior

**The short version (always follow these):**
1. **Create** `./outputs/pipeline-state-[feature].md` at Step 0
2. **Re-read** the state file before every step — trust the file over your memory
3. **Update** the state file at the end of every step (task status, decisions, corrections)
4. **Verify** every name, token, endpoint, and task ID against artifact files before using them in code
5. **Log user corrections** immediately in the state file's Corrections Log

---
 
## Step 0: Gather context and detect environment
 
Before invoking any subskill, establish project context. Ask these upfront if
the user hasn't already provided them:
 
### What the user provides
 
| Input | Required? | When to ask |
|-------|-----------|-------------|
| **PRD / feature spec** | Yes — always needed | If not provided, ask: "Could you share the PRD or feature requirements?" |
| **Figma link** | Optional but recommended | Ask after task breakdown: "Do you have Figma designs for this? Share the parent frame link." |
| **API documentation** | Optional | Ask after task breakdown: "Do you have API endpoints for this? Share docs, Swagger, or a list." |
| **Repo name / context** | Needed for DS detection | Ask: "Which repo is this for?" |
 
### Detect environment (ask once, use everywhere)
 
```
1. Framework:    Next.js (Pages Router) | Astro.js
2. Design system: MUI + Tailwind CSS
3. Proxy route:  backendProxy | lmsRoute | cmsRoute | (other)
4. State management: Redux + Saga | Redux Toolkit + Saga | RTK Query
```
 
These answers propagate to every subskill:
- Framework → `page-architecture` (Next.js vs Astro mode)
- Design system → `design-system`, `component-styling`
- Proxy route → `api-mapper`
- State management → `page-architecture`

### Create the pipeline state file

After confirming the environment with the user, create `./outputs/pipeline-state-[feature].md`
with the Environment section filled in and all steps marked as pending. This file is your
working memory for the entire pipeline — see "Preventing hallucination" above for the
full format and update rules.
---
 
## Step 1: Task Breakdown
 
**Read and follow `prd-taskbreaker` SKILL.md.**
 
Invoke when: PRD is available (always the first step).
 
Pass to the skill:
- The full PRD text
- Note the PRD type detection (new flow vs update)
Get back:
- `task-breakdown-[feature].md` with tasks, dependencies, tracks, downstream tags
**Before moving to Step 2, present the task breakdown to the user for review:**
> "Here's the task breakdown. Does this look right? Any tasks missing or wrong?
> I'll move on to Figma mapping next — do you have a Figma link?"
 
Wait for user confirmation. They might want to adjust tasks, add context, or skip ahead.
 
---
 
## Step 2: Figma Mapping
 
**Read and follow `figma-mapper` SKILL.md.**
 
Invoke when: User provides a Figma parent frame URL.
 
Pass to the skill:
- The task breakdown from Step 1
- The Figma URL (fileKey + nodeId extracted)
Get back:
- Enriched task breakdown (with `#### Figma` sections per task)
- `design-specs-[feature].md` companion file
**If the user doesn't have Figma designs:**
> "No Figma link — I'll skip design mapping. The tasks are still valid, but downstream
> code generation won't have pixel-level design specs. You can add designs later."
 
Mark all visual tasks with `Needs Design: yes (unmapped)` and continue.
 
---
 
## Step 3: API Mapping
 
**Read and follow `api-mapper` SKILL.md.**
 
Invoke when: User provides API documentation (any format).
 
Pass to the skill:
- The enriched task breakdown from Step 2
- API docs (Swagger, Postman, endpoint list, or informal description)
- The proxy route name (from Step 0)
Get back:
- Enriched task breakdown (with `#### API` sections per task)
- `api-contracts-[feature].md` with types, service signatures, mock data
**If the user doesn't have API docs:**
> "No API docs available. I'll generate mock endpoints and response data based on
> what each task needs to display. Everything mocked is marked with [MOCK] — you'll
> need to replace these with real endpoints once the backend team confirms."
 
The api-mapper handles Case 3 (full mocking) — invoke it anyway with the task breakdown
so it produces mock types and services that the team can develop against.
 
---
 
## Step 4: Design System Audit
 
**Read and follow `design-system` SKILL.md.**
 
Invoke when: Task breakdown exists (always — after Steps 1-3).
 
Pass to the skill:
- The fully enriched task breakdown (with Figma + API sections)
- The active DS (MUI + Tailwind, from Step 0)
- Component inventory (MUI components + repo-local components)
Get back:
- Enriched task breakdown (with `#### Design System Audit` sections)
- `design-system-audit-[feature].md` with reuse decisions + token mapping
---
 
## Step 5: Code Generation
 
This is where the enriched task breakdown and all companion files come together.
 
**Unlike Steps 1-4, these two skills are coding reference guides — not artifact producers.**
They define HOW to write code, not WHAT to build. Load them as active rules during code gen:
- `references/quick-reference.md` — **read this first** (compact cheat sheet for 80% of cases)
- `component-styling` SKILL.md — full styling rules (when quick-reference isn't enough)
- `page-architecture` SKILL.md — full architecture rules (when quick-reference isn't enough)
  - If Astro repo: also read `references/astro-seo.md`

**Inputs to this step:**
- `task-breakdown-[feature].md` (enriched with Figma + API + DS audit sections)
- `design-specs-[feature].md` (pixel-level design properties)
- `api-contracts-[feature].md` (types, service functions, mock data)
- `design-system-audit-[feature].md` (REUSE/EXTEND/BUILD decisions)

For each task in implementation order (following the dependency chain and tracks):
 
1. Read the task's description, acceptance criteria, and all enrichment sections
   (Figma, API, Design System Audit)
2. Check the DS audit decision:
   - **REUSE AS-IS** → just import and use, no code generation needed
   - **EXTEND** → modify the existing component per the extension spec
   - **BUILD NEW** → generate the full component following architecture + styling skills
3. Generate the component code following:
   - The strict internal ordering (state → useMemo → useCallback → useEffect → JSX)
   - The correct styling mode (Tailwind utilities, with MUI `sx` / `styled()` for MUI-slot overrides)
   - The prop patterns from page-architecture (primitives for atoms, domain objects for molecules, etc.)
   - Performance optimization only when justified
4. For Event Tracking tasks: wire up Segment events per the PM spec using `trackEventV2`.
   Follow the patterns in `page-architecture` → Segment Event Tracking section.
   Pull event attribute data from existing Redux selectors — don't make separate API calls.
5. Present each component to the user for review before moving to the next

---

## Step 5.5: Design QA (per task)

**Read and follow `design-qa` SKILL.md.**

This step runs **after each task's code is generated** in Step 5, not after all tasks
are done. It validates the implementation against the Figma design using Chrome DevTools
and Figma MCP.

**When to run:**
- Task has `Needs Design: yes` AND a Figma mapping (nodeId in the enriched breakdown)
- The component is visible on a localhost page
- Both Figma MCP and Chrome DevTools MCP are available

**When to skip:**
- Task has `Needs Design: no` (type definitions, state management, API integration)
- No Figma mapping exists for the task
- Figma MCP or Chrome DevTools MCP is not connected
- The component cannot be rendered in isolation (ask user for a URL or skip)

**The QA-fix loop:**
```
Generate code for TASK-XXX → Design QA → Found blockers?
  ├── YES → Fix CSS/layout → Re-run QA → Repeat until 0 blockers
  └── NO → Mark QA: PASS → Proceed to next task (or Step 6)
```

After QA passes, update the pipeline state file:
```
TASK-XXX: Code gen ✓ | Design QA: PASS (0 blockers, 2 warnings)
```

Ask the user for the localhost URL if it's not obvious from the task's screen tag:
> "TASK-XXX code is ready. Which localhost URL shows this component so I can run design QA?"

---

## Step 6: Code Review

**Read and follow `code-reviewer` SKILL.md.**

After code generation is complete (or after each batch of 2-3 tasks), run the code
reviewer against the generated code. This catches convention violations, anti-patterns,
and common mistakes before the user has to spot them.

- Review checks: architecture, styling, state management, API integration, performance
- **BLOCKERS: fix immediately** — don't present code with known blockers. Go back to
  the generated file, apply the fix, and re-review until zero blockers remain.
- **WARNINGS: fix by default** — these are convention violations that should be corrected.
  Fix them unless fixing would require a significant architectural change, in which case
  ask the user.
- **SUGGESTIONS: present to the user** — let them decide whether to apply.

**The review-fix loop:**
```
Generate code → Review → Found issues?
  ├── BLOCKERS → Fix immediately → Re-review the fixed code → Repeat until clean
  ├── WARNINGS → Fix → Re-review
  └── SUGGESTIONS → Present to user → Apply if approved
```

Do not present code to the user until it passes review with zero blockers and zero
warnings. The user should only see clean, convention-compliant code.

---

## Step 7: Testing

**Read and follow `testing-strategy` SKILL.md.**

After code gen + review, write tests for the generated code:

1. **Unit tests** for custom hooks, Redux slices, utility functions, and validators
2. **Component tests** for organisms (all visual states) and molecules (if they have logic)
3. **Integration tests** for pages (mount → fetch via MSW → render → interact)
4. Place tests in `__tests__/` mirroring the `src/` structure

Ask the user:
> "Want me to write tests for the generated code? I'll focus on [organisms + pages +
> slices] since those have the most logic."

**If tests fail or expose bugs:**
- **Test reveals a bug in the generated code** → Fix the component code first, then
  update the test to pass. Don't make tests pass by weakening assertions — fix the
  actual code.
- **Test reveals a missing edge case** (e.g., empty state not handled, error boundary
  missing) → Add the missing handling to the component, then write the test for it.
- **Test structure doesn't follow testing-strategy patterns** → Fix the test itself
  (use MSW not manual mocks, use `getByRole` not `getByTestId`, etc.)

After fixing, re-run the code reviewer on any modified component files to ensure fixes
didn't introduce new convention violations. The cycle is:

```
Code gen → Review → Fix → Tests → Tests expose issues?
  ├── YES → Fix code → Re-review fixed code → Re-run affected tests → Repeat
  └── NO → Present final output to user
```

### Present the final output
 
After all tasks are implemented, present the complete file tree:
> "Here's everything generated for [Feature Name]:
>
> **Planning artifacts:**
> - `pipeline-state-[feature].md` (full pipeline context — decisions, token map, corrections)
> - `task-breakdown-[feature].md` (enriched with all mappings)
> - `design-specs-[feature].md`
> - `api-contracts-[feature].md`
> - `design-system-audit-[feature].md`
>
> **Generated code:**
> - [list of component files]
> - [types, slices, services]
>
> **Tests:**
> - [list of test files]
>
> **QA Reports (from Steps 5.5 + 7.5):**
> - `qa-report-TASK-XXX.md` (design QA per task)
> - `responsive-report-[page].md` + per-viewport screenshots
> - `perf-report-[page].md` + trace file
> - `analytics-report-[page].md`
> - `api-qa-report-[feature].md`
>
> **QA Summary:**
> - Design QA: [N/N tasks PASS]
> - Responsive: [PASS/FAIL — N blockers across N viewports]
> - Performance: [LCP Xs, CLS X, Lighthouse A11y/SEO/BP scores]
> - Analytics: [N/N events verified]
> - API Contracts: [N/N endpoints match]
>
> Want me to adjust anything?"

---

## Step 7.5: Runtime QA Suite

After code gen + review + tests pass, run the runtime QA skills against the running
localhost page. These skills validate behavior that static analysis and unit tests
cannot catch. They all use **Chrome DevTools MCP** and run against the live page.

**Ask the user once before starting:**
> "Code and tests look good. Ready to run the runtime QA suite on localhost?
> This checks: performance, responsive layouts, analytics events, and API contracts.
> Which URL(s) should I test?"

### 7.5a: Performance Audit

**Read and follow `perf-audit` SKILL.md.**

Runs **once per page** (not per component).

- Lighthouse audit (accessibility + SEO + best practices scores)
- Performance trace with CPU/network throttling (Core Web Vitals)
- Network request analysis (bundle sizes, render-blocking resources)
- DOM anti-pattern scan (raw `<img>`, inline SVGs, DOM node count)
- **Output**: `perf-report-[page].md`

**When to skip:** Static components not yet integrated into a page.

### 7.5b: Responsive QA

**Read and follow `responsive-qa` SKILL.md.**

Runs **once per page** after design QA passes for both dweb and mweb.

- Tests 5 viewports by default (phone, large phone, tablet, tablet-landscape, desktop)
- Checks: horizontal overflow, overlapping elements, text truncation, touch target sizes,
  element visibility, image overflow, font readability on mobile
- **Output**: `responsive-report-[page].md` + per-viewport screenshots

**When to skip:** If the feature is desktop-only (rare for SPAs).

### 7.5c: Analytics QA

**Read and follow `analytics-qa` SKILL.md.**

Runs for **tasks with event tracking** in the enriched breakdown.

- Navigates the page, performs interactions
- Captures outgoing Segment network requests
- Compares event names + properties against the PM's event spec
- Flags: missing events, wrong properties, duplicate fires, unexpected events
- **Output**: `analytics-report-[page].md`

**When to skip:** No event tracking tasks in the breakdown.

### 7.5d: API Contract QA

**Read and follow `api-contract-qa` SKILL.md.**

Runs when **real backend endpoints are connected** (not when fully mocked).

- Captures API responses from proxy routes (/api/backendProxy, etc.)
- Validates the the API envelope (success/data/message/requestId)
- Deep-compares response data shape against `api-contracts-[feature].md` types
- Checks for snake_case fields, type mismatches, missing required fields
- **Output**: `api-qa-report-[feature].md`

**When to skip:** Backend not ready / all endpoints still mocked.

### QA suite checklist

After all QA skills run, update the pipeline state file:

```
## Runtime QA
- Performance: PASS (LCP 1.8s, CLS 0.02, A11y 95, SEO 92)
- Responsive: PASS (0 blockers across 5 viewports, 2 warnings at 768px)
- Analytics: PASS (3/3 events verified, 0 missing)
- API Contracts: PASS (4/4 endpoints match types)
```

**If any QA skill reports BLOCKERS:**
- Fix the code → re-run only the affected QA skill → repeat until clean
- Do not proceed to PR creation with unresolved blockers
 
---

## Partial Workflows, Ask-vs-Proceed, Environment Behavior

**See `references/pipeline-rules.md`** for full details on:
- How to handle partial inputs (PRD only, PRD + Figma, mid-pipeline entry)
- When to ask questions vs proceed silently
- Environment-specific skill configuration (MUI + Tailwind vs Astro)