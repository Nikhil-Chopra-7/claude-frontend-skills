# Pipeline Rules & Context Preservation

Rules that govern ALL THREE the orchestrators. Each orchestrator references this
file — read it at the start of any build, update, or bug fix.

- `feature-builder` → new features (full pipeline)
- `feature-updater` → changes to existing features
- `bug-resolver` → runtime bug diagnosis + fix

---

## State Files

Each orchestrator has its own state file. The same rules apply to all three:
**create at Step 0, update at end of every step, re-read before every step.**

| Orchestrator | State file | When to create |
|-------------|-----------|---------------|
| `feature-builder` | `./outputs/pipeline-state-[feature].md` | Always |
| `feature-updater` | `./outputs/update-state-[feature]-[change].md` | For 4+ file changes (skip for small changes) |
| `bug-resolver` | `./outputs/bug-state-[id].md` | For non-trivial bugs (skip for obvious one-liners) |

The state file is your **grounding anchor** — it prevents hallucination across long
conversations. Trust the file over your memory.

---

## Hand-off Protocol Between Orchestrators

When one orchestrator discovers it should hand off to another (e.g., bug-resolver
finds the fix requires a multi-file refactor → hand to updater), follow this protocol:

### 1. Save current state

Before handing off, ensure the current state file is fully up-to-date with everything
discovered so far (diagnosis, evidence, partial fixes, decisions).

### 2. Create a hand-off note in the state file

Append to the current state file:

```markdown
## Hand-off to [target orchestrator]
- **Reason**: [why this orchestrator can't finish the job]
- **Context to carry over**: [key findings, decisions, constraints]
- **State file**: [path to this state file]
- **Files already changed**: [list, if any]
- **What the target orchestrator should do**: [specific next steps]
```

### 3. The receiving orchestrator reads the hand-off

The receiving orchestrator MUST:
1. Read the handing-off orchestrator's state file FIRST
2. Create its OWN state file (don't reuse the other's)
3. Copy relevant context (diagnosis, decisions, affected files) into its state file
4. Reference the original state file: `"Continued from: bug-state-login-crash.md"`

### 4. Common hand-off scenarios

| From | To | Trigger | What transfers |
|------|-----|---------|---------------|
| bug-resolver → updater | Fix requires 6+ file refactor | Diagnosis, root cause, affected files, evidence |
| bug-resolver → builder | Bug reveals missing feature | Diagnosis, what's missing, why |
| updater → bug-resolver | Pre-existing runtime bug found | Affected page URL, symptoms, existing code map |
| updater → builder | Change scope grew into new feature | Impact analysis, existing code map, change request |

---

## Builder State File (`./outputs/pipeline-state-[feature].md`)

At Step 0, create this file. At the end of every step, update it. Before starting
any step, **re-read it first** — this is your grounding anchor.

### Template

```markdown
# Pipeline State: [Feature Name]
> Last updated: Step [N] — [timestamp or step name]

## Environment
- **Repo**: [repo name]
- **Framework**: Next.js Pages Router | Astro.js
- **Design System**: MUI + Tailwind (Next.js) | Tailwind only (Astro)
- **Proxy Route**: backendProxy | lmsRoute | [other]
- **State Management**: Redux + Saga | RTK Query | both

## Current Progress
- [x] Step 0: Environment detected
- [x] Step 1: Task breakdown (14 tasks, S:5 M:6 L:3)
- [x] Step 2: Figma mapping (8 dweb, 8 mweb frames mapped)
- [ ] Step 3: API mapping
- [ ] Step 4: DS audit
- [ ] Step 5: Code generation
- [ ] Step 6: Code review
- [ ] Step 7: Testing

## Key Decisions (append-only — never delete, only add)
- Step 1: Split "Application List" into two tasks — table + filters (user confirmed)
- Step 2: Frame "Tooltip Variant" ignored — user said out of scope
- Step 3: GET lead/applications/list uses page-based pagination (user confirmed)
- Step 4: Badge → REUSE AS-IS, Timeline → BUILD NEW (DS candidate: yes)

## Task Registry (quick reference — IDs + names + status)
| ID | Name | Priority | DS Decision | Status | Design QA | Responsive QA |
|----|------|----------|-------------|--------|-----------|---------------|
| TASK-001 | Type definitions | P0 | — | generated | — | — |
| TASK-002 | ApplicationStatusBadge atom | P0 | REUSE | generated | PASS | — |
| TASK-003 | Redux slice | P0 | — | pending | — | — |
| TASK-004 | ApplicationCard molecule | P1 | BUILD NEW | pending | — | — |

## Runtime QA Results
- Performance: [pending] (LCP, CLS, INP, Lighthouse scores)
- Responsive: [pending] (viewports tested, blocker count)
- Analytics: [pending] (events verified / total, missing events)
- API Contracts: [pending] (endpoints matched / total, mismatches)

## Active Token Map (from DS audit — tokens actually used in this feature)
| Figma / Design | Code Token |
|---------------|-----------|
| #5452E4 | `bg="brandDefault"` or `bg-brand-blue` |
| 16px spacing | `gap="s16"` or `gap-4` |
| Inter 14px/20px | `<Typography variant="b14">` or `text-sm` |

## API Endpoints (from api-contracts — quick lookup)
| Endpoint | Method | Service Function | Mocked? |
|----------|--------|-----------------|---------|
| lead/applications/list | GET | getApplications | No |
| lead/applications/:id/timeline | GET | getApplicationTimeline | Fully |

## File Manifest (generated files so far)
- `src/types/application.ts` — TASK-001
- `src/components/atoms/StatusBadge.tsx` — TASK-002 (REUSE, wraps MUI Chip)
- `src/store/slices/applicationSlice.ts` — TASK-003

## Corrections Log (user corrections — avoid repeating these mistakes)
- "Don't use Tags for status — use Badge" (Step 5, TASK-002)
- "The proxy route is lmsRoute, not backendProxy" (Step 0, user corrected)
```

### Update rules — MUST update at the end of every step

| After Step | Read first? | What to UPDATE |
|------------|------------|----------------|
| **Step 0** | No (create) | **Create** file. Fill Environment, all steps `[ ]` |
| **Step 1** | Yes | Mark `[x]`. **Add** Task Registry (all tasks, status `pending`). Key Decisions if adjusted |
| **Step 2** | Yes | Mark `[x]`. Key Decisions for ignored frames. **Update** Task Registry if tasks added |
| **Step 3** | Yes | Mark `[x]`. **Add** API Endpoints table. Key Decision for pagination pattern |
| **Step 4** | Yes | Mark `[x]`. **Update** Task Registry DS Decision column. **Add** Active Token Map |
| **Step 5** (per task) | Yes | **Update** task status to `generated`. **Add** to File Manifest |
| **Step 5.5** (design QA) | Yes | **Update** Task Registry Design QA column: `PASS` or `FAIL (N blockers)` |
| **Step 5.5c** (responsive QA) | Yes | **Update** Task Registry Responsive QA column |
| **Step 6** | Yes | **Update** task status to `reviewed`. Key Decision for blockers fixed |
| **Step 7** | Yes | **Update** task status to `tested`. Key Decision for bugs found |
| **Step 7.5** (runtime QA) | Yes | **Update** Runtime QA Results section with scores/verdicts per skill |
| **User correction** | Yes | **Add** to Corrections Log. **Update** any affected section |

---

## Preventing Hallucination and Context Loss

### Rule 1: Artifacts on disk are the source of truth — not conversation memory

Before starting any step, **re-read the relevant artifact files** from `./outputs/`:
- Before Step 2: re-read `task-breakdown-*.md`
- Before Step 3: re-read the enriched breakdown (may have changed in Step 2)
- Before Step 4: re-read the enriched breakdown again
- Before Step 5: re-read ALL artifact files (breakdown, design-specs, api-contracts, ds-audit)
- Before generating code for TASK-XXX: re-read that specific task's section
- Before Step 5.5 (design QA): re-read `design-specs-*.md` for expected values
- Before Step 5.5c (responsive QA): re-read the pipeline state for breakpoint info
- Before Step 7.5a (perf audit): re-read pipeline state for environment info
- Before Step 7.5c (analytics QA): re-read the PRD/task breakdown for event specs
- Before Step 7.5d (API contract QA): re-read `api-contracts-*.md` for expected types

**Never rely on what you "remember" from earlier in the conversation.**

### Rule 2: Verify names and references before using them

Before writing code that references a specific:
- **Task ID** → verify it exists in the current breakdown file
- **Component name** → verify the DS audit decision for it
- **API endpoint** → verify it exists in `api-contracts-*.md`
- **Design token** → verify it exists in `tailwind.config.js`, the MUI theme, or the design spec
- **File path** → verify the file exists in the repo (or is being created in this task)

### Rule 3: Summarize context at step boundaries

At the start of each new step, write a brief context summary:

> "Starting Step 3 (API mapping). Working on feature: [name]. Task breakdown has
> [N] tasks, [M] tagged Needs API. Figma mapping completed [N] frames. Environment:
> Next.js, MUI + Tailwind, backendProxy proxy."

### Rule 4: When in doubt, re-read — don't guess

Re-reading a file takes seconds. Fixing a hallucinated component takes minutes
and erodes trust. Always prefer the file over your memory.

### Rule 5: Watch for drift signals

Stop and re-anchor if you notice:
- Uncertainty about a task ID, component name, or token
- You're generating code but can't recall the exact props interface
- The user corrects something — drift has already started

When drift is detected, re-read `pipeline-state-[feature].md` + relevant artifacts.

### Rule 6: QA skills must never fabricate "expected" values

QA skills compare **expected** (from design/specs) vs **actual** (from live page).
The "actual" side comes from Chrome DevTools at runtime — it's safe. The danger is
the "expected" side. Rules for each QA skill:

| QA Skill | "Expected" source | MUST re-read before comparing |
|----------|-------------------|-------------------------------|
| `design-qa` | Figma specs | `design-specs-*.md` OR call Figma MCP `get_design_context` fresh |
| `responsive-qa` | No "expected" (checks DOM health) | Safe — no expected values to hallucinate |
| `analytics-qa` | Event spec from PRD | Re-read PRD section or `task-breakdown-*.md` event tracking sections |
| `api-contract-qa` | TypeScript contracts | Re-read `api-contracts-*.md` — extract exact field names and types |
| `perf-audit` | Threshold constants | Hardcoded in skill (LCP < 2.5s, etc.) — safe, no file dependency |

**The rule:** If a QA skill reports "Figma says font-size: 28px" or "Contract expects
matchCount: number" — that value MUST come from a file read or MCP call performed in
this step. Never from conversation memory. If you can't cite the source file + line,
you're hallucinating.

**Cross-check pattern for QA reports:**
```
1. Re-read the artifact file (design-specs, api-contracts, PRD event spec)
2. Extract the exact expected values (copy-paste, don't paraphrase)
3. Run Chrome DevTools to get actual values
4. Compare the two — both values must be traceable
5. In the report, cite the source: "Expected: 28px (from design-specs-jobs.md, TASK-006 section)"
```

### Rule 7: QA reports cite their sources

Every "expected" value in a QA report must include a source citation:

```markdown
## BAD (hallucination risk)
| Element | Expected | Actual | Match |
|---------|----------|--------|-------|
| H1 font-size | 28px | 28px | PASS |

## GOOD (traceable)
| Element | Expected (source) | Actual (Chrome DevTools) | Match |
|---------|-------------------|-------------------------|-------|
| H1 font-size | 28px (design-specs-jobs.md → TASK-006 → dweb) | 28px (computed) | PASS |
```

This makes hallucination visible — if the source column is vague ("from Figma" without
a specific nodeId or file reference), the value is suspect.

---

## Handling Partial / Incremental Workflows

The user won't always provide everything at once. Handle gracefully:

| User says... | Action |
|-------------|--------|
| "Here's a PRD" (no Figma, no API) | Step 1. Ask for Figma/API. If none, Step 3 (mock), 4, 5 |
| "Here's a PRD and Figma link" (no API) | Steps 1, 2, 3 (mock API), 4, 5 |
| "We already have a task breakdown, here's the Figma" | Skip Step 1. Start at Step 2 |
| "Just map these API endpoints to my tasks" | Skip to Step 3 |
| "What should I build next?" | Read breakdown, find next unimplemented task by dependency order |
| "The PRD changed" | Re-run Step 1. Ask if Figma/API mappings need updating |

---

## Asking Questions vs Proceeding

**Always ask when:**
- PRD type is B2 (update with missing context)
- Figma frames can't be classified as dweb/mweb
- API endpoint is undocumented and a task depends on it
- DS audit finds a component that's close but not exact (EXTEND decision)
- Anything is ambiguous — ask specifically, not vaguely

**Proceed without asking when:**
- The input is clear and complete
- The task has no ambiguity
- Mock data can be generated from task requirements (Case 2/3 in api-mapper)
- The DS audit is a clear REUSE or clear BUILD NEW

---

## Environment-Specific Behavior

### Next.js repos (MUI + Tailwind)
- `design-system` needs the repo's component inventory, `tailwind.config.js`, and
  the MUI theme file
- `component-styling` defaults to Tailwind classes, MUI `sx` / `styled()` for MUI
  slot overrides
- `page-architecture` uses Next.js patterns
- Forms use React Final Form + MUI `TextField` / `Select` / `Autocomplete`
- Images use `next/image`

### Astro.js repo
- `page-architecture` loads `references/astro-seo.md`
- `component-styling` uses Tailwind-only (no MUI here)
- Prefer `.astro` files, React only when absolutely needed
- SEO standards enforced (meta tags, JSON-LD, Core Web Vitals)
- No MUI, no Redux — different architecture entirely
- Images use Astro's `<Image>` component
