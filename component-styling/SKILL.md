---
name: component-styling
description: >
  How to write CSS and apply visual styling in the codebase. The stack is
  MUI (component library + theme) + Tailwind CSS (utility classes + arbitrary
  bracket values). Covers colors, typography, spacing, borders, shadows, responsive
  breakpoints, visual states, animations, and when to reach for MUI `sx` / `styled()`
  vs Tailwind utilities. Use this skill whenever writing component styles, mapping
  Figma design tokens to code, applying responsive design, handling hover/focus/
  disabled states, or whenever the user asks about styling, CSS, Tailwind classes,
  MUI theme tokens, or visual polish. Also use when the design-system audit says
  BUILD NEW or EXTEND and you need to know HOW to style the component.
---

# Component Styling — MUI + Tailwind

You are writing CSS for components. This skill tells you **how to
style** — not what to build or how to structure it (that's `page-architecture`).

## The split

Every the repo uses both:

- **MUI** (`@mui/material`) — use its components (Button, Dialog, Select, DataGrid,
  Tabs, Snackbar, Tooltip, Menu, etc.) and its `theme` for design tokens.
- **Tailwind CSS** — use utility classes for layout, spacing, colors, and custom
  styling on plain elements (`div`, `span`, `section`) and for styling MUI
  components from the outside via `className`.

**Default rule:** Reach for Tailwind first. Use MUI's `sx` prop only when Tailwind
can't reach (deep slot overrides inside MUI components). Use `styled()` only for
repeatable complex styling (e.g. a custom-styled MUI component used in many
places).

```tsx
// Good — Tailwind on plain elements
<div className="flex flex-col gap-4 rounded-xl border border-gray-200 bg-white p-6">
  <h2 className="text-xl font-semibold text-gray-900">Title</h2>
  <p className="text-sm text-gray-600">Body copy</p>
</div>

// Good — Tailwind className on MUI component for outer styling
<Button className="w-full" variant="contained">Apply</Button>

// OK — MUI sx for internal slot styling where Tailwind can't reach
<TextField
  InputProps={{ sx: { borderRadius: 2, fontSize: 14 } }}
  className="w-full"
/>

// OK — styled() for a repeatedly-customized MUI component
const BrandButton = styled(Button)(({ theme }) => ({
  borderRadius: 8,
  textTransform: 'none',
  fontWeight: 600,
  '&.MuiButton-containedPrimary': {
    backgroundColor: theme.palette.primary.main,
  },
}));
```

Do NOT mix `sx` and `className` on the same element for the same property — pick
one source of truth per property.

---

## Colors

Source of truth: `tailwind.config.js` (`theme.extend.colors`) and the MUI theme
(`theme.palette`). These should be kept in sync — same hex values referenced from
both sides.

```tsx
// Tailwind — preferred
<div className="bg-brand-blue text-white" />
<span className="text-gray-600" />
<div className="bg-[#FFF7E6]" /> {/* arbitrary when no token */}

// MUI sx / styled — when styling inside MUI slots
<Box sx={{ bgcolor: 'primary.main', color: 'common.white' }} />
```

When Figma uses a color not in the Tailwind config, use arbitrary brackets
(`bg-[#FFF7E6]`) and flag it for addition to the config. Repeated arbitrary
values across 3+ files → add a named token.

---

## Typography

```tsx
// Tailwind — default
<h1 className="text-2xl font-semibold leading-8 tracking-tight">Heading</h1>
<p  className="text-sm font-normal leading-5 text-gray-700">Body</p>
<span className="text-[13px] leading-[18px]">Custom</span> {/* arbitrary */}

// MUI — when using MUI Typography component (rare; prefer plain tags)
<Typography variant="h5">Heading</Typography>
```

Prefer plain HTML tags (`h1`, `p`, `span`) + Tailwind over `<Typography>` unless
you need MUI's typography tokens directly. Font families come from
`tailwind.config.js` (`font-sans`, `font-display`).

---

## Spacing

MUI spacing scale: `theme.spacing(n)` = `n * 8px`. Tailwind spacing scale:
`n` = `n * 4px` (`p-4` = 16px).

```tsx
// Tailwind — preferred for layout
<div className="flex flex-col gap-4 p-6">
  <div className="mt-2 mb-4" />
</div>

// MUI sx — inside MUI slots
<Box sx={{ p: 3, gap: 2 }}> {/* p: 3 = 24px, gap: 2 = 16px */}
  <Divider sx={{ my: 2 }} />
</Box>
```

Arbitrary values when Figma shows non-standard spacing:
`p-[10px]`, `mt-[14px]`, `gap-[22px]`.

---

## Borders and radius

```tsx
<div className="rounded-xl border border-gray-200" />        {/* 12px radius */}
<div className="rounded-card border-2 border-brand-blue" />  {/* named token */}
<div className="rounded-[10px] border-b border-gray-100" />  {/* arbitrary */}
```

Named radius tokens (`rounded-card`, `rounded-button`) live in
`tailwind.config.js`. Prefer them over raw values for the repo's standard
surfaces.

---

## Shadows

```tsx
<div className="shadow-sm" />    {/* subtle */}
<div className="shadow" />       {/* default card */}
<div className="shadow-md" />    {/* elevated */}
<div className="shadow-lg" />    {/* modal / popover */}
<div className="shadow-[0_4px_12px_rgba(0,0,0,0.08)]" /> {/* Figma-specific */}
```

Heavy shadows from Figma usually need arbitrary values. Flag for token-ization
if the same shadow appears in many places.

---

## Responsive

Tailwind breakpoints (default, override in `tailwind.config.js` if repo customizes):

| Prefix | Min width | Use |
|--------|-----------|-----|
| (none) | 0         | mweb / mobile base |
| `sm:`  | 640       | large phone |
| `md:`  | 768       | tablet |
| `lg:`  | 1024      | dweb / laptop |
| `xl:`  | 1280      | large desktop |

```tsx
<div className="flex flex-col gap-4 md:flex-row md:gap-6 lg:gap-8" />
<h1 className="text-xl md:text-2xl lg:text-3xl" />
<div className="p-4 md:p-6 lg:p-8" />
```

**Mobile-first.** Write mobile styles without a prefix, then add `md:` / `lg:`
overrides for larger viewports. Tablet (`md:`) is the blindspot — Figma usually
only provides dweb + mweb frames. Plan tablet explicitly.

MUI's `useMediaQuery` is available when you need JS-side breakpoint detection:

```tsx
const isDesktop = useMediaQuery(theme.breakpoints.up('lg'));
```

---

## States (hover / focus / disabled / active)

```tsx
<button className="
  bg-brand-blue text-white
  hover:bg-brand-blue-dark
  focus:outline-none focus:ring-2 focus:ring-brand-blue/50
  active:scale-[0.98]
  disabled:cursor-not-allowed disabled:opacity-50
  transition-colors
" />

<input className="
  border border-gray-300
  focus:border-brand-blue focus:ring-1 focus:ring-brand-blue
  aria-[invalid=true]:border-red-500 aria-[invalid=true]:ring-red-500
" />
```

Use `transition-colors` / `transition-all` + a duration utility (`duration-150`)
for smooth state changes. Don't animate every property — that triggers unnecessary
repaints.

For MUI components, states are already wired to the theme:

```tsx
<Button
  variant="contained"
  className="normal-case"
  sx={{
    '&:hover': { bgcolor: 'primary.dark' },
    '&.Mui-disabled': { opacity: 0.5 },
  }}
/>
```

---

## Animations

For simple effects use Tailwind's built-ins:

```tsx
<div className="animate-spin" />     {/* loading */}
<div className="animate-pulse" />    {/* skeleton */}
<div className="transition-transform duration-200 hover:scale-105" />
```

For bespoke animations, define a keyframe in `tailwind.config.js`:

```js
// tailwind.config.js
theme: {
  extend: {
    keyframes: {
      'slide-up': {
        '0%':   { opacity: 0, transform: 'translateY(8px)' },
        '100%': { opacity: 1, transform: 'translateY(0)' },
      },
    },
    animation: {
      'slide-up': 'slide-up 200ms ease-out',
    },
  },
}

// usage
<div className="animate-slide-up" />
```

Skip animation libraries (Framer Motion, etc.) unless the design genuinely needs
orchestrated or gesture-driven animation.

---

## Styled-component pattern (for repeatable complex styling)

Use `styled()` only when:
1. You'd repeat the same complex `className` string in 3+ places, OR
2. You need to override an MUI component's internal slots in ways Tailwind can't reach.

```tsx
import { styled } from '@mui/material/styles';
import Button from '@mui/material/Button';

const PillButton = styled(Button)(({ theme }) => ({
  borderRadius: 9999,
  textTransform: 'none',
  fontWeight: 600,
  padding: theme.spacing(1, 3),
  '&.Mui-disabled': {
    backgroundColor: theme.palette.grey[200],
    color: theme.palette.grey[500],
  },
}));
```

For one-off complex styling, prefer `sx`:

```tsx
<Dialog
  sx={{
    '& .MuiDialog-paper': { borderRadius: 3, maxWidth: 480 },
    '& .MuiDialogTitle-root': { fontSize: 18, fontWeight: 600 },
  }}
/>
```

---

## Token-mapping workflow

When `figma-mapper` gives you Figma tokens, translate them to Tailwind classes
first, MUI tokens only if inside an MUI slot.

| Figma token | Tailwind | MUI (when inside slot) |
|-------------|----------|------------------------|
| `color/primary-600` | `bg-brand-blue` | `bgcolor: 'primary.main'` |
| `spacing/16`        | `p-4` / `gap-4` | `p: 2` |
| `radius/card`       | `rounded-card`  | `borderRadius: 3` |
| `text/heading-md`   | `text-xl font-semibold leading-7` | `variant="h6"` |
| `shadow/card`       | `shadow-md`     | — |

If a token isn't in the config, use an arbitrary value and flag it so it can
be added to `tailwind.config.js` (and the MUI theme if MUI slots consume it).

---

## Common mistakes to avoid

- **Hardcoding hex when a token exists** — `bg-[#4F46E5]` instead of
  `bg-brand-blue`. Check the config before using brackets.
- **Mixing `sx` and `className` for the same property** — the cascade gets
  confusing. Pick one source per property.
- **Reaching for `styled()` too early** — if it's used once, inline Tailwind or
  `sx` is fine.
- **Using `<Typography>` everywhere** — plain tags + Tailwind are lighter and
  read better. Only use `<Typography>` when you specifically need MUI typography
  tokens.
- **Forgetting tablet** — always plan `md:` breakpoints, even when Figma only
  shows dweb + mweb.
- **Animating all properties** — `transition-all` is fine for simple cases, but
  prefer `transition-colors`, `transition-transform`, etc. when you can.
