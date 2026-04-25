# Skills

Personal Claude Code skills for frontend feature work. The default stack
these skills assume: **MUI (components + theme) + Tailwind CSS (styling)**,
Next.js Pages Router, Redux Toolkit, atomic design. Most skills are stack-aware
but the workflow ideas (PRD → tasks → design mapping → code → QA) port to
any modern frontend stack.

Each skill lives in its own subdirectory with a `SKILL.md` that has YAML
frontmatter (`name`, `description`) followed by the skill body. Claude Code
loads the frontmatter into the session; the body runs when the skill is
invoked via `/<name>` or auto-triggered on a matching description.

## Feature Builder — orchestrators

Entry points for the three main workflows. Pick one based on what you're
doing.

- **feature-builder** — build a new feature from a PRD (optionally with
  Figma + API docs). Routes through the pipeline.
- **feature-updater** — modify an existing feature (PRD change, new
  fields, refactor, known-root-cause bug fix).
- **bug-resolver** — diagnose a runtime bug in the browser first, then
  trace to code and fix.

## Feature-build pipeline subskills

Invoked by `feature-builder` in order. Can also be run directly.

- **prd-taskbreaker** — PRD → structured task breakdown.
- **figma-mapper** — tasks + Figma link → enriched tasks + design spec.
- **api-mapper** — tasks + API docs → typed contracts + mock data.
- **design-system** — audit MUI components + repo-local components; decide
  reuse vs extend vs build new. Maps Figma tokens → MUI theme + Tailwind.
- **page-architecture** — component/page architecture (atomic design,
  file layout, prop patterns).
- **component-styling** — how to style in MUI + Tailwind (when to reach
  for Tailwind utilities vs MUI `sx` / `styled()`).

## QA skills

Run after code generation. Most are invoked automatically by the feature
builder; all can be run standalone.

- **design-qa** — pixel-perfect implementation vs Figma (Chrome DevTools
  MCP + Figma MCP).
- **responsive-qa** — breakpoint matrix; tablet is the main blindspot.
- **perf-audit** — Lighthouse + Core Web Vitals, critical for any
  SEO-driven site.
- **analytics-qa** — intercepts Segment-style analytics calls and
  validates against the PM's event spec.
- **api-contract-qa** — compares real backend responses against the
  typed contracts from `api-mapper`.

## Supporting skills

- **code-reviewer** — review generated/written code against the
  conventions documented in this skill set.
- **testing-strategy** — Jest + RTL, MSW, Playwright patterns.
- **meeting-ingest** — standalone. Sanitize PRD-discussion meeting
  notes into structured context to feed back into `feature-builder`.

## `references/`

Shared reference docs loaded on demand by skills (not invoked directly):
`astro-seo.md`, `component-structure.md`, `segment-events.md`,
`common-bugs.md`, `pipeline-rules.md`, `quick-reference.md`,
`state-migration.md`.

## Adding a new skill

1. Create `skill-name/SKILL.md` with frontmatter:
   ```yaml
   ---
   name: skill-name
   description: >
     When to trigger this skill (keyword-rich — Claude matches against
     this). What inputs it takes. What it produces.
   ---
   ```
2. Write the body as instructions to Claude in second person.
3. Put any large reference material in `references/` and link to it from
   the skill body — keeps the skill prompt lean.
