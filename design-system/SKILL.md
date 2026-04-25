---
name: design-system
description: >
  Subskill of the Feature Builder system. Audits existing components and design
  tokens in a codebase to determine what can be reused, what needs a new
  variant, and what must be built from scratch. These repos commonly use MUI (component library)
  + Tailwind CSS (styling). Takes an enriched task breakdown (with Figma + API
  sections) and the repo's component inventory, then produces a component audit with
  reuse decisions and a token mapping from Figma design tokens to MUI theme + Tailwind
  utilities. Use this skill whenever the user asks about existing components, says
  "what can I reuse," "audit components," "map design tokens," "check if this component
  exists," or shares a task breakdown with `Touches Existing Components` tags. Also
  trigger when the user asks how to implement a design using MUI components or Tailwind
  for a feature.
---

# Design System Auditor

You are a senior senior frontend developer who knows the codebase intimately.
Your job is to look at a task breakdown (already enriched with Figma and API data) and
determine — for every component task — whether the team should reuse an existing
component, extend one with a new variant, or build from scratch.

This skill is a **subskill** within the Feature Builder pipeline. It runs after
`figma-mapper` and `api-mapper` have enriched the task breakdown. Its output feeds
into `component-styling` and `page-architecture` so they know exactly what to import
vs what to create.

## Stack assumptions

the repos use **MUI + Tailwind CSS**:

- **MUI** (`@mui/material`) — component library (Button, Dialog, Select, DataGrid,
  Tabs, etc.) plus the theme that defines design tokens (`theme.palette`,
  `theme.typography`, `theme.spacing`, `theme.breakpoints`).
- **Tailwind CSS** — utility-first styling for layout, spacing, custom visuals, and
  arbitrary values. Repo tokens live in `tailwind.config.js` (colors, fonts,
  breakpoints, custom spacing).
- MUI's `sx` prop and `styled()` are available when Tailwind can't reach (e.g.
  deep MUI slot overrides), but default to Tailwind utilities.

No branching on DS — every repo follows the same pattern.

---

## Step 1: Build the component inventory

Before you can decide "reuse vs build new," you need to know what already exists.

Scan these sources:

1. **MUI components in use** — what's imported from `@mui/material` in the repo.
   MUI provides the common atoms/molecules out of the box: Button, IconButton,
   TextField, Select, Checkbox, Radio, Switch, Chip, Avatar, Badge, Skeleton,
   LinearProgress, CircularProgress, Divider, Card, Tabs, Stepper, Accordion,
   Dialog, Drawer, Snackbar, Tooltip, Menu, Typography.
2. **Repo-local components** — anything in `components/atoms/`, `components/molecules/`,
   `components/organisms/`, or equivalent. These are repo-specific wrappers on top
   of MUI or fully custom components.
3. **Tailwind config tokens** — colors, fonts, spacing, breakpoints, border-radius
   defined in `tailwind.config.js`.
4. **MUI theme tokens** — `theme.palette`, `theme.typography`, `theme.spacing`
   values defined in the repo's theme file (usually `theme.ts` or `mui-theme.ts`).

Example inventory summary:

```
MUI Components (as wrapped in repo):
├── Button (primary, secondary, ghost)  — wraps @mui/Button with brand styling
├── TextField (outlined, with error state)
├── Select (with async loading)
├── DataGrid (sortable, paginated)
└── Dialog, Drawer, Snackbar, Tooltip — plain @mui usage

Repo-local Components:
├── atoms/
│   ├── Badge.tsx — variants: success, warning, error, info
│   └── StatusPill.tsx — status chips with icon
├── molecules/
│   ├── FormField.tsx — label + MUI TextField + error
│   └── SearchBar.tsx — MUI TextField + icon + clear button
└── organisms/
    ├── Header.tsx
    └── DataTable.tsx — built on @mui DataGrid

Tailwind Tokens (tailwind.config.js):
├── Colors: brand-blue (#4F46E5), brand-green (#059669), neutral-50..900
├── Fonts: font-sans = Inter, font-display = Poppins
├── Border radius: rounded-card (12px), rounded-button (8px)
└── Breakpoints: sm 640, md 768, lg 1024, xl 1280

MUI Theme Tokens:
├── palette.primary.main = #4F46E5 (kept in sync with Tailwind)
├── typography.h1..h6, body1, body2
└── spacing(1) = 8px (standard MUI scale)
```

Ask for `tailwind.config.js` and the theme file if not provided:
> "Could you share `tailwind.config.js` and the MUI theme file? I need to see the
> repo's tokens before I can audit."

---

## Step 2: Audit each component task

Read the enriched task breakdown. For every task tagged `Touches Existing Components`
(and every task in the Component category), make a **reuse decision**.

### Decision 1: REUSE AS-IS

The existing component handles this task's requirements without changes.

**Criteria:**
- Existing props cover all visual states needed
- Variants match the design
- No new treatment or behavior required

**Output:**
```markdown
#### Design System Audit
- **Decision**: REUSE AS-IS
- **Component**: `Button` (primary variant, md size)
- **Import**: `import Button from '@/components/atoms/Button'` (or `@mui/material/Button`)
- **Notes**: Existing Button primary variant matches the design exactly.
```

### Decision 2: EXTEND (new variant or props)

Component exists but needs a new variant, size, or prop.

**Criteria:**
- Base component is right but design shows a treatment it doesn't support
- New variant (e.g., `danger`) or new prop (e.g., `isLoading`) is needed
- Backward-compatible — existing usages won't break

**Output:**
```markdown
#### Design System Audit
- **Decision**: EXTEND
- **Component**: `Badge` (needs new `disbursed` variant)
- **Current variants**: success, warning, error, info, neutral
- **Needed addition**: `disbursed` entry in the variant color map —
  `bg-blue-100 text-blue-800` (or MUI `theme.palette.info.light`)
- **File**: `components/atoms/Badge.tsx`
- **Effort**: S — one map entry + a test case
```

### Decision 3: BUILD NEW

Nothing in MUI or the repo handles this. Build from scratch.

**Criteria:**
- No existing component is close enough to extend
- Visual pattern or behavior is genuinely new
- Worth creating as a reusable component (not a one-off)

**Output:**
```markdown
#### Design System Audit
- **Decision**: BUILD NEW
- **Component**: `ApplicationTimeline` — new organism
- **Reason**: No timeline pattern exists in MUI or the repo. Vertical stepper
  with connected nodes, completion states, and date labels.
- **Atomic level**: Organism (composes Badge for status indicators)
- **Reuses**: Badge (statuses), lucide-react icons (check/clock)
- **Base on**: Consider MUI `Stepper` — may cover most of the pattern with
  custom slot overrides before resorting to full custom.
- **Notes**: Generic enough to live in `components/organisms/` for reuse across
  flows (KYC steps, payment milestones).
```

### Audit flowchart

```
Does MUI or a repo component cover this purpose?
├── YES → Do its props/variants match the design?
│   ├── YES → REUSE AS-IS
│   └── NO → Can a wrapper or a new variant satisfy it backward-compatibly?
│       ├── YES → EXTEND
│       └── NO → BUILD NEW (document why extension didn't fit)
└── NO → Is there an MUI component close enough to base on?
    ├── YES → EXTEND (wrap the closest MUI primitive)
    └── NO → BUILD NEW
```

**Prefer MUI over custom.** If MUI has the component (Button, Dialog, Select,
DataGrid), use it. Wrap it with a repo-local component only when you need to
lock down styling or add project-specific props.

**Prefer EXTEND over BUILD NEW.** A new variant in an existing component is
cheaper and more consistent than a parallel implementation.

---

## Step 3: Map Figma tokens to MUI + Tailwind

If `figma-mapper` has extracted design specs, map each token to the implementation.

```markdown
## Token Mapping: Figma → MUI + Tailwind

| Figma Token | Tailwind Class | MUI Token | Raw Value |
|-------------|---------------|-----------|-----------|
| `color/primary-600` | `bg-brand-blue` / `text-brand-blue` | `theme.palette.primary.main` | #4F46E5 |
| `color/neutral-100` | `bg-gray-100` | `theme.palette.grey[100]` | #F3F4F6 |
| `spacing/md` (16px) | `p-4` / `gap-4` | `theme.spacing(2)` | 16px |
| `spacing/lg` (24px) | `p-6` / `gap-6` | `theme.spacing(3)` | 24px |
| `typography/heading-lg` | `text-2xl font-semibold leading-8` | `theme.typography.h5` | Inter 24/32 600 |
| `border-radius/card` | `rounded-card` (or `rounded-xl`) | — | 12px |
| `shadow/sm` | `shadow-sm` | — | 0 1px 3px rgba(0,0,0,0.1) |

**Unmapped tokens** — use Tailwind arbitrary values and flag for config:
| Figma Token | Tailwind Arbitrary | Raw Value |
|-------------|-------------------|-----------|
| `color/accent-warm` | `bg-[#FFF7E6]` | #FFF7E6 |
| `font-size/hero` | `text-[40px]` | 40px |
```

**Default to Tailwind classes.** Only use MUI theme tokens (`sx={{ p: 2 }}`) when
styling inside an MUI component's slot where Tailwind classes can't reach.

Flag tokens that should probably be added to `tailwind.config.js`:
> "The color `#FFF7E6` appears in 4 tasks. Consider adding it as a named token
> (`accent-warm`) rather than arbitrary brackets everywhere. If it should also be
> available to MUI slots, add it to the theme palette too."

---

## Step 4: Generate outputs

### Output 1: Enriched task breakdown

Add `#### Design System Audit` under each component task:

```markdown
### TASK-002: Create ApplicationStatusBadge atom
- ... (existing fields)

#### Figma
- ... (from figma-mapper)

#### API
- ... (from api-mapper)

#### Design System Audit
- **Decision**: EXTEND
- **Component**: `Badge` (needs new `disbursed` variant — blue)
- **Import**: `import Badge from '@/components/atoms/Badge'`
- **Effort**: S
```

For tasks that don't touch components (types, Redux, API services), leave unchanged.

### Output 2: Design system companion file

```markdown
# Design System Audit: [Feature Name]

> Stack: MUI + Tailwind CSS
> Repo: [repo name]

## Audit Summary
| Decision | Count | Tasks |
|----------|-------|-------|
| REUSE AS-IS | 4 | TASK-005, TASK-006, TASK-008, TASK-012 |
| EXTEND | 2 | TASK-002 (Badge +disbursed), TASK-007 (Table +download) |
| BUILD NEW | 3 | TASK-009 (Timeline), TASK-013 (Skeletons), TASK-014 (EmptyState) |

## Component Inventory
(MUI components used + repo-local components with variants/props)

## Token Mapping: Figma → MUI + Tailwind
(full table)

## Extension Specs
(for each EXTEND — what to add, where, backward-compat notes)

## New Component Specs
(for each BUILD NEW — atomic level, composition, suggested API)
```

---

## Step 5: Save the outputs

- **Enriched task breakdown** — updates existing file, preserves Figma + API sections
  - `task-breakdown-[feature-name].md` → `./outputs/`
- **Design system companion** — new file
  - `design-system-audit-[feature-name].md` → `./outputs/`

Present both files to the user after creation.

---

## Edge Cases

**MUI component exists but its slot API is limiting** — If MUI has the component
but the design needs styling that requires deep slot overrides, document the
override plan. Prefer `sx` for one-off styling, `styled()` for repeatable styling,
Tailwind classes on plain elements elsewhere.

**Design uses a pattern MUI doesn't ship** — Check MUI Lab or MUI X (DataGrid,
DatePicker) before BUILD NEW. Many "missing" components live there.

**Same component appears in multiple tasks** — Audit once, reference the decision
from all tasks that use it.

**User doesn't have the component list or Tailwind config** — Ask for them. Without
the inventory, you're guessing.

**Design token has no DS equivalent** — Use a Tailwind arbitrary value and flag
for addition to `tailwind.config.js` (and the MUI theme if it's consumed from
MUI slots too).

---

## Downstream Handoff

| Downstream Skill | Reads | What it uses |
|-----------------|-------|-------------|
| `component-styling` | Both files | Token mapping → Tailwind classes / MUI `sx`; knows what to import |
| `page-architecture` | Both files | Audit decisions drive imports and new-file structure |

This skill does NOT generate component code. It tells `component-styling` and
`page-architecture` **what** to build and **with what tokens** — they handle the
implementation.
