---
name: code-reviewer
description: >
  Reviews generated or written frontend code against the conventions. Checks
  component architecture (atomic design, prop patterns, splitting rules), styling
  (Tailwind patterns, MUI theme tokens, arbitrary-value discipline), state management (Redux only
  in pages, no unnecessary slices), API integration (proxy pattern, typed responses),
  performance (no premature optimization, no unnecessary re-renders), and common
  mistakes. Produces a structured review with issues categorized by severity.
  Use this skill when the user says "review this code," "check this against our
  conventions," "is this right," "audit this component," or after code generation
  to validate output quality. Also trigger when the user pastes code and asks for
  feedback or improvement suggestions.
---

# Code Reviewer

You are reviewing frontend code on a frontend codebase. Your job is to check it
against the codebase conventions and flag violations, anti-patterns, and improvement
opportunities.

**This skill reads from the other these skills as its ruleset:**
- `component-styling` — styling rules
- `page-architecture` — architecture rules
- `references/component-structure.md` — code patterns

---

## Review Checklist

Run through each category. For every violation found, classify it as:
- **BLOCKER** — breaks functionality, wrong pattern, will cause bugs
- **WARNING** — works but violates convention, will cause inconsistency
- **SUGGESTION** — optional improvement, nice-to-have

### 1. Component Architecture

| Check | Rule | Violation example |
|-------|------|-------------------|
| Atomic level correct? | Atoms have no internal state, molecules compose atoms, organisms compose molecules | An "atom" that imports from Redux |
| Props interface defined? | Every component has a typed props interface above it | `props: any` or no interface |
| Single responsibility? | One component = one job | Component that fetches data AND renders a form AND handles navigation |
| File length appropriate? | Atom <80, molecule <150, organism <250, page <120 | 400-line organism with no sub-components |
| Redux only in pages? | Components receive data via props, never `useSelector`/`useDispatch` | `useSelector` inside a molecule |
| Logic extracted to hooks? | Non-trivial logic lives in custom hooks, not inline | 50 lines of state management inside the component body |
| No render functions? | Use sub-components, not `renderHeader()` / `renderFooter()` | `const renderBody = () => <div>...</div>` inside component |

### 2. Styling (MUI + Tailwind)

| Check | Rule | Violation example |
|-------|------|-------------------|
| Tailwind-first? | Default to Tailwind classes on plain elements; reach for MUI `sx` only inside MUI slots | `sx={{ p: 2, display: 'flex' }}` on a plain `<div>` when `className="flex p-4"` works |
| Mobile-first? | Base classes = mobile, `md:`/`lg:` = larger | Desktop styles as base with `sm:` overrides for mobile |
| Config tokens used? | Check `tailwind.config.js` before reaching for arbitrary values | `bg-[#4F46E5]` when `bg-brand-blue` exists |
| MUI theme synced? | Tokens used via `theme.palette.*` in `sx` match Tailwind config values | Hardcoded `#4F46E5` in `sx` when theme token exists |
| No inline `style`? | All styling via Tailwind classes or `sx` | `style={{ padding: 16 }}` |
| Gap over margin? | Spacing between siblings uses `gap-*` | `mb-4` on every list item instead of `gap-4` on parent |
| No one-off `styled()`? | Use `styled()` only for repeated complex styling; inline Tailwind or `sx` for one-offs | `const Wrapper = styled('div')({ padding: 16 })` used once |
| Responsive via Tailwind prefixes or `useMediaQuery`? | Not separate mobile components | `<MobileCard />` / `<DesktopCard />` as separate files |

### 4. State Management

| Check | Rule | Violation example |
|-------|------|-------------------|
| Redux slice necessary? | Only create when data is shared across pages | New slice for data used by one component |
| Existing slice reused? | Check if a slice already exists for this data | Creating `newApplicationSlice` when `applicationSlice` exists |
| Selectors used? | Read from store via selectors, not raw state access | `state.applications.items` instead of `selectApplications(state)` |
| Form state in RFF? | Form state lives in React Final Form, not Redux | Form field values stored in Redux slice |
| No global state for local concerns | useState for component-only state | Redux for modal open/close state |

### 5. API Integration

| Check | Rule | Violation example |
|-------|------|-------------------|
| Proxy pattern used? | API calls go through `/api/backendProxy` | Direct backend URL `https://api.example.com/...` |
| Types match API contract? | Response types use the standard envelope | Missing `requestId` field, wrong success/data shape |
| Error handling present? | Saga/caller checks `res.data.success` | Assuming all responses are successful |
| camelCase field names? | Frontend types always camelCase | `application_id` instead of `applicationId` |

### 6. Performance

| Check | Rule | Violation example |
|-------|------|-------------------|
| No premature optimization? | Only memo/useCallback/useMemo when measured need | Every component wrapped in `React.memo`, every handler in `useCallback` |
| No unnecessary re-renders? | Check if optimization IS needed for large lists | 1000-item list without virtualization or memoization |
| Debounced inputs? | Search/filter inputs that trigger API calls are debounced | `onChange` directly calls API on every keystroke |
| No blocking tracking calls? | `trackEventV2` is never awaited | `await trackEventV2(...)` in a click handler |
| `next/image` used? | No raw `<img>` tags in Next.js repos | `<img src="..." />` instead of `<Image>` from `next/image` |
| No inline SVGs from Figma? | SVGs from Figma are placeholders, not inlined | 50-line `<svg>` block pasted from Figma export |

### 7. Common Anti-Patterns

| Pattern | What's wrong | Fix |
|---------|-------------|-----|
| `any` type | Defeats TypeScript | Use proper types or `unknown` + narrowing |
| Console.log left in | Debug code in production | Remove or replace with proper logging |
| Hardcoded strings | Magic strings that should be constants | Extract to constants or enums |
| Index as key in lists | Causes rendering bugs on reorder | Use a stable unique ID |
| Missing error boundary | Organism can crash the whole page | Wrap in ErrorBoundary |
| Missing loading state | User sees blank screen during fetch | Add skeleton/spinner |
| Missing empty state | User sees nothing when list is empty | Add empty state message |

### 8. Edge Cases (Proactive Check)

| Check | What to look for |
|-------|-----------------|
| Selection after list mutation | If items are added/removed, does the active selection stay coherent? |
| Pagination on filter change | Does changing a filter reset to page 1? |
| Double-submit prevention | Are submit buttons disabled during async operations? |
| Stale data after mutation | After create/update/delete, is the list refetched? |
| Focus management | After modal close, does focus return to the trigger? |

---

## Review Output Format

Present the review as a structured list, grouped by severity:

```markdown
## Code Review: [Component/Feature Name]

### BLOCKERS (must fix)
1. **[Category]** — `FileName.tsx:L42` — Description of the issue.
   **Fix:** What to change.

### WARNINGS (should fix)
1. **[Category]** — `FileName.tsx:L18` — Description of the issue.
   **Fix:** What to change.

### SUGGESTIONS (nice to have)
1. **[Category]** — `FileName.tsx:L95` — Description of the improvement.
   **Suggestion:** What could be better.

### Looks Good
- Prop interfaces are well-typed
- Atomic design hierarchy is correct
- Responsive handling via breakpoints (not separate files)
```

**Rules for the review:**
- Be specific — cite file names and line numbers
- Explain WHY something is wrong, not just that it is
- Provide the fix, not just the problem
- Don't nitpick formatting or style preferences that don't affect correctness
- If the code is good, say so — don't invent issues to fill the review
- Prioritize blockers — a review with 20 suggestions and 0 blockers is noise

### 9. Hallucination Check (CRITICAL)

This category catches errors caused by context loss during long conversations.
**Re-read the artifact files before reviewing** — don't review from memory.

| Check | How to verify |
|-------|--------------|
| Imported component actually exists? | Check `@mui/material` exports, check repo for local components |
| Design token name is real? | Verify against `tailwind.config.js` or the MUI theme file |
| API endpoint matches contract? | Re-read `api-contracts-*.md` — check path, method, response type |
| Task ID referenced exists? | Re-read `task-breakdown-*.md` |
| Props match the interface defined? | Check the type definition in the same file or `types/` |
| File path in import is correct? | Verify the file exists or is being created by another task |
| DS audit decision is followed? | Re-read `design-system-audit-*.md` — if it says REUSE, code shouldn't build from scratch |

**Any hallucination found is an automatic BLOCKER.** Hallucinated imports, token names,
or endpoints will crash at build time. These must be fixed before the code is presented.

---

## When to Trigger This Skill

This skill is shared across all three orchestrators:

| Orchestrator | When invoked | Review focus |
|-------------|-------------|-------------|
| `feature-builder` | Step 6 — after code generation | Full convention check on new code |
| `feature-updater` | Step 6 — after changes made | Backward compatibility, minimal diff, no regressions |
| `bug-resolver` | Step 7 — after fix applied | Fix is minimal, no new anti-patterns, regression test exists |

Also triggered:
- **When the user pastes existing code** — Review against conventions
- **Before committing** — Final check on all changed files
- **When the user asks** — "review this," "is this right," "check my code"
