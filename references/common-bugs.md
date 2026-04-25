# Common Bug Patterns

A living reference of bug patterns resolved by `bug-resolver`. Each entry documents
the pattern so future bug investigations can check here first before starting from scratch.

**Updated by:** `bug-resolver` — after fixing a bug, append the pattern here if it's
likely to recur. Don't log one-off bugs caused by typos or copy-paste errors.

**Read by:** `bug-resolver` at Step 2 (diagnosis) — check if the current bug matches
a known pattern before investigating from scratch.

---

## How to use this file

### When diagnosing (Step 2 of bug-resolver)

Before running the full triage tree, scan this file for a matching pattern:
1. Match by **symptom** (what the user sees)
2. Match by **error message** (if a console error exists)
3. If a pattern matches, jump to its **root cause** and **fix location**
4. Verify the match is correct (don't blindly apply — the same symptom can have different causes)

### When to add a new entry

Add a pattern after fixing a bug IF:
- The bug was caused by a **repeatable pattern** (not a one-off typo)
- The same pattern likely exists elsewhere in the codebase
- Future developers would benefit from knowing this pattern

### Entry format

```markdown
### [Pattern Name]
**Added**: [date] | **Repo**: [repo or "all"]
**Symptom**: [what the user sees]
**Error**: [console error if applicable]
**Root cause**: [what's actually wrong in the code]
**Fix**: [how to fix it]
**Grep to find more**: [command to find this pattern elsewhere]
```

---

## Patterns

*(This section starts empty. `bug-resolver` appends entries here after each fix.)*

<!-- APPEND NEW PATTERNS BELOW THIS LINE -->
