# Quick Reference Card — Code Gen

Compact cheat sheet for code generation. Use this during Step 5 instead of
re-reading full skill files. For edge cases or unfamiliar patterns, read the
full skill.

---

## MUI + Tailwind (Next.js) / Tailwind-only (Astro)

### Common patterns
```tsx
// Responsive stack → row
<div className="flex flex-col md:flex-row gap-4 md:gap-8">

// Section wrapper
<section className="px-4 md:px-20 py-8 md:py-16">

// Card
<div className="bg-white rounded-xl border border-gray-200 p-4 shadow-sm">

// Text
<h2 className="text-2xl md:text-[32px] font-bold text-gray-900">
<p className="text-sm text-gray-500">

// Show/hide
<div className="block md:hidden">Mobile</div>
<div className="hidden md:block">Desktop</div>

// Image (Next.js)
<Image src="/images/placeholder.svg" alt="..." width={400} height={300} />
```

---

## Component Structure (both modes)

```tsx
// 1. Imports
// 2. Types/Interface
interface Props { ... }
// 3. Constants/helpers (outside component)
const formatAmount = (n: number) => `₹${n.toLocaleString('en-IN')}`;
// 4. Sub-components (if small, colocated)
const CardHeader: React.FC<{...}> = (...) => (...);
// 5. Main component
const MyComponent: React.FC<Props> = ({ ...props }) => {
  // a. State (useState)
  // b. Derived (useMemo) — only if expensive
  // c. Handlers (useCallback) — only if passed to memoized child
  // d. Effects (useEffect)
  // e. JSX return (LAST)
};
export default MyComponent;
```

### Atomic rules
| Level | Redux? | State? | Max lines | Props accept |
|-------|--------|--------|-----------|-------------|
| Atom | Never | Trivial only | 80 | Primitives |
| Molecule | Never | Light useState | 150 | Domain objects |
| Organism | Never | Complex local | 250 | Arrays + callbacks |
| Page | Yes | useSelector | 120 | None (reads Redux) |

---

## Redux / API

### Service call (proxy pattern)
```tsx
api.get('/api/backendProxy', { params: { path: 'lead/applications/list', page: 1 } });
```

### API response envelope
```tsx
// Success: { success: true, data: T, message: null, requestId: string }
// Failure: { success: false, data: null, message: string, requestId: string }
```

### Saga check
```tsx
if (res.data.success) {
  yield put(actions.fetchSuccess(res.data.data));
} else {
  yield put(actions.fetchError(res.data.message));
  enqueueSnackbar(res.data.message || 'Something went wrong', { variant: 'error' });
}
```

---

## Common Patterns

### Visual states (page/organism level)
```tsx
if (isLoading) return <Skeleton />;
if (error) return <ErrorState message={error} onRetry={onRetry} />;
if (items.length === 0) return <EmptyState />;
return <List items={items} />;
```

### Segment tracking
```tsx
import { trackEventV2 } from 'utils/segmentEvents';
// Page Viewed — useEffect on mount
useEffect(() => { trackEventV2("Page Viewed", { pageName: "..." }) }, []);
// Click — in handler, never await
trackEventV2("Click", { pageName: "...", contentName: "..." });
// Missing values default to "NA", never undefined
```

### Form (React Final Form + MUI)
```tsx
<Field name="email" validate={composeValidators(required, email)}>
  {({ input, meta }) => (
    <TextField
      {...input}
      label="Email"
      error={meta.touched && !!meta.error}
      helperText={meta.touched && meta.error}
      className="w-full"
    />
  )}
</Field>
```

### SVGs from Figma → placeholder Image
```tsx
<Image src="/images/placeholder-illustration.svg" alt="..." width={W} height={H} />
// [PLACEHOLDER] — user will add real asset
```

---

## Z-Index Scale
| Layer | z-index |
|-------|---------|
| Base | 0 |
| Sticky | 10 |
| Dropdown | 20 |
| Fixed nav | 30 |
| Drawer | 40 |
| Modal backdrop | 50 |
| Modal content | 51 |
| Toast | 60 |
| Tooltip | 70 |

## Animation Defaults
- Fast (micro): `150ms`
- Normal (hover): `200ms ease-in-out`
- Slow (panels): `300ms ease-out`
- Exit: `ease-in`
