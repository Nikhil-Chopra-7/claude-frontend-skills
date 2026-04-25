---
name: page-architecture
description: >
  How to architect frontend components and pages. Covers atomic design
  hierarchy (atoms → molecules → organisms → pages), component splitting rules, file structure,
  prop patterns, TypeScript typing, Next.js page composition, data flow (props-down,
  callbacks-up), and integration with Redux and API services. This skill is DS-agnostic — the
  same architecture applies whether the repo uses MUI + Tailwind. Use this skill
  whenever building a new component, composing a page layout, deciding where to split
  components, wiring Redux state to pages, structuring prop interfaces, or when the user asks
  about component architecture, atomic design, page composition, or file organization. Also
  use when the task breakdown says BUILD NEW and you need to know WHERE to put it and HOW
  to structure it.
---

# Page Architecture

You are structuring frontend code. This skill tells you **how to architect**
— not how to style (that's `component-styling`).

### Framework detection

The default assumption is **Next.js (Pages Router)**. SEO-driven content sites often
use **Astro** instead. The framework changes everything about page structure.

- **Next.js** → follow the patterns in this SKILL.md (default)
- **Astro** → read `references/astro-seo.md` FIRST, it overrides the defaults

**How to detect:** Ask the user, or check for `astro` in `package.json`. If the repo has
`.astro` files, it's an Astro repo.

### Bundled References

- **`references/component-structure.md`** — detailed before/after examples for clean
  component structure, hook extraction, sub-components, Redux/Saga patterns
- **`references/astro-seo.md`** — Astro architecture: `.astro` vs React islands,
  SEO standards (meta tags, JSON-LD, heading hierarchy), page speed optimization
  (Core Web Vitals, image optimization, JS budget), Astro project structure

The same component structure, prop patterns, and data flow apply across both
frameworks. Next.js repos commonly use MUI + Tailwind; Astro repos typically use
Tailwind only (no MUI).

---

## Project Structure

```
src/
├── pages/                   # Next.js pages (Pages Router)
│   ├── _app.tsx
│   ├── _document.tsx
│   ├── api/                 # Server-side proxy routes (backendProxy, etc.)
│   └── dashboard/
│       └── applications/
│           ├── index.tsx    # List page
│           └── [id].tsx     # Detail page (dynamic route)
├── components/
│   ├── atoms/               # Smallest reusable units
│   ├── molecules/           # Composed atoms
│   └── organisms/           # Full page sections
├── store/                   # Redux Toolkit
│   ├── index.ts             # Store configuration
│   └── slices/              # Feature slices
├── services/                # API service files (axios)
├── types/                   # Shared TypeScript interfaces
├── hooks/                   # Custom React hooks
├── utils/                   # Utility functions
└── styles/                  # Global styles, Tailwind config (if Tailwind repo)
```

### File Naming

- **Components**: PascalCase → `StatusBadge.tsx`, `ApplicationTable.tsx`
- **Types**: PascalCase → `LoanApplication.ts`
- **Pages**: kebab-case matching URL → `pages/loan-application/index.tsx`
- **Services**: camelCase → `applicationService.ts`
- **Hooks**: camelCase with `use` prefix → `useApplicationList.ts`
- **Slices**: camelCase with `Slice` suffix → `applicationSlice.ts`

---

## Atomic Design Hierarchy

### Atoms — smallest reusable units

**What they are:** Single-purpose UI elements with no internal logic. They receive
props and render visually. They don't know about the business domain.

**Examples:** Button, Input, Badge, Spinner, Avatar, Icon, Divider, Skeleton

**Rules:**
- No internal state (except trivial UI state like `isHovered`)
- No API calls, no Redux, no side effects
- Accept callback props for events (`onClick`, `onChange`)
- Generic — `StatusBadge` not `LoanApplicationStatusBadge`
- One component per file, under 100 lines

```tsx
// components/atoms/StatusBadge.tsx
interface StatusBadgeProps {
  label: string;
  variant: 'success' | 'warning' | 'error' | 'info' | 'neutral';
}

const StatusBadge: React.FC<StatusBadgeProps> = ({ label, variant }) => {
  // Styling handled by component-styling skill (Tailwind or Emotion)
  return <span className={/* ... */}>{label}</span>;
};

export default StatusBadge;
```

**Prefer MUI atoms when they fit.** Many atoms are already provided by MUI
(`Button`, `TextField`, `Checkbox`, `Chip`, `Avatar`, `Skeleton`, etc.). Don't
recreate them. Build a local atom (or wrap an MUI atom) only when you need
project-specific styling that's repeated across the app.

### Molecules — composed atoms with light UI state

**What they are:** Combine 2–5 atoms into a functional group. May have light local
state (`useState` for toggles, open/close).

**Examples:** SearchBar (Input + Button), FormField (Label + Input + Error), NavItem
(Icon + Text), FilterChip group, Card (Image + Title + Badge + CTA)

**Rules:**
- Compose atoms, not raw HTML elements (unless the atom doesn't exist yet)
- Light `useState` OK (toggle, hover, local input) — no Redux, no API calls
- Accept data via props — they don't fetch their own data
- Accept callbacks for user actions (`onFilter`, `onSearch`, `onCardClick`)
- Under 150 lines — if longer, split

```tsx
// components/molecules/ApplicationCard.tsx
interface ApplicationCardProps {
  application: LoanApplication;
  onClick: () => void;
}

const ApplicationCard: React.FC<ApplicationCardProps> = ({ application, onClick }) => {
  return (
    <div onClick={onClick}>
      <Typography variant="h16">{application.universityName}</Typography>
      <Typography variant="b14">{formatCurrency(application.loanAmount)}</Typography>
      <StatusBadge label={application.status} variant={statusToVariant(application.status)} />
      <Typography variant="b12">{formatDate(application.applicationDate)}</Typography>
    </div>
  );
};

export default ApplicationCard;
```

### Organisms — full page sections

**What they are:** Complete visual sections composed of molecules and atoms. They
represent a meaningful chunk of a page (a table with filters, a header with nav,
a form with multiple fields).

**Examples:** ApplicationTable, DashboardHeader, PaymentForm, KYCStepWizard

**Rules:**
- Compose molecules and atoms — this is where the layout happens
- Still props-driven — receive data arrays, handlers, loading states as props
- Can have more complex local state (tab selection, accordion open/close, sort state)
- **Do NOT directly connect to Redux or call APIs** — the page does that
- 150–300 lines typical — if exceeding 300, split into sub-organisms

```tsx
// components/organisms/ApplicationTable.tsx
interface ApplicationTableProps {
  applications: LoanApplication[];
  isLoading: boolean;
  activeFilter: ApplicationStatus | 'ALL';
  currentPage: number;
  totalPages: number;
  onFilterChange: (status: ApplicationStatus | 'ALL') => void;
  onPageChange: (page: number) => void;
  onRowClick: (id: string) => void;
  onDownload: (url: string) => void;
}

const ApplicationTable: React.FC<ApplicationTableProps> = ({
  applications, isLoading, activeFilter, /* ... */
}) => {
  // Renders FilterBar + Table (desktop) or CardList (mobile) + Pagination
  // All data comes via props — no Redux hooks, no API calls here
};

export default ApplicationTable;
```

**In MUI repos:** Organisms often compose MUI layout components like `Card`,
`Tabs`, `Dialog`, `Drawer`, and `DataGrid` alongside custom molecules.

---

## Page Composition (Next.js Pages Router)

Pages are where data fetching, Redux, and routing happen. They compose organisms
and wire them to the data layer.

### Page anatomy

```tsx
// pages/dashboard/applications/index.tsx
import { useEffect } from 'react';
import { useDispatch, useSelector } from 'react-redux';
import { useRouter } from 'next/router';
import { fetchApplications } from 'store/slices/applicationSlice';
import {
  selectApplications,
  selectIsLoading,
  selectActiveFilter,
  selectTotalPages,
  selectCurrentPage,
} from 'store/slices/applicationSlice';
import ApplicationTable from 'components/organisms/ApplicationTable';

const ApplicationsPage: React.FC = () => {
  const dispatch = useDispatch();
  const router = useRouter();

  // Redux selectors — data comes from the store
  const applications = useSelector(selectApplications);
  const isLoading = useSelector(selectIsLoading);
  const activeFilter = useSelector(selectActiveFilter);
  const totalPages = useSelector(selectTotalPages);
  const currentPage = useSelector(selectCurrentPage);

  // Fetch on mount
  useEffect(() => {
    dispatch(fetchApplications({ page: 1 }));
  }, [dispatch]);

  // Event handlers — dispatch Redux actions or navigate
  const handleFilterChange = (status: ApplicationStatus | 'ALL') => {
    dispatch(fetchApplications({ status, page: 1 }));
  };

  const handlePageChange = (page: number) => {
    dispatch(fetchApplications({ page }));
  };

  const handleRowClick = (id: string) => {
    router.push(`/dashboard/applications/${id}`);
  };

  const handleDownload = (url: string) => {
    window.open(url, '_blank');
  };

  // Render — compose organisms with data and handlers
  return (
    <div>
      <Typography variant="h24">Loan Applications</Typography>
      <ApplicationTable
        applications={applications}
        isLoading={isLoading}
        activeFilter={activeFilter}
        currentPage={currentPage}
        totalPages={totalPages}
        onFilterChange={handleFilterChange}
        onPageChange={handlePageChange}
        onRowClick={handleRowClick}
        onDownload={handleDownload}
      />
    </div>
  );
};

export default ApplicationsPage;
```

### Page rules

1. **Pages are thin** — they wire data to UI, they don't contain UI logic
2. **Redux hooks only in pages** (or in a custom hook) — never in organisms/molecules
3. **Navigation only in pages** — `useRouter()` stays at the page level
4. **Side effects in `useEffect`** — data fetching on mount, route param changes
5. **Event handlers dispatch actions** — they don't contain business logic inline

### Server-side data fetching (Next.js)

Use `getServerSideProps` when the page needs data before render — SEO-critical pages,
auth-gated pages that redirect, or pages that need request context (cookies, headers).

```tsx
// pages/dashboard/applications/index.tsx
export const getServerSideProps: GetServerSideProps = async (context) => {
  const { req } = context;
  // Auth cookies from the request are forwarded to the backend
  try {
    const res = await serverApi.get('lead/applications/list', {
      headers: { cookie: req.headers.cookie || '' },
    });
    if (res.data.success) {
      return { props: { initialApplications: res.data.data } };
    }
    return { props: { initialApplications: null, error: res.data.message } };
  } catch {
    return { props: { initialApplications: null, error: 'Failed to load' } };
  }
};

const ApplicationsPage: React.FC<InferGetServerSidePropsType<typeof getServerSideProps>> = ({
  initialApplications,
  error,
}) => {
  // Hydrate Redux with server-fetched data, or fall back to client-side fetch
};
```

**When to use `getServerSideProps` vs client-side Redux:**

| Use server-side when... | Use client-side (Redux + saga) when... |
|------------------------|---------------------------------------|
| Page needs SEO (crawlers need the data) | Dashboard/internal pages (no SEO need) |
| Auth redirect logic (redirect before render) | Data loads after user interaction |
| Initial data needed before any paint | Data refreshes frequently (polling, filters) |
| Request context matters (cookies, geo) | Multiple components share the fetched data |

**Both can coexist:** `getServerSideProps` for initial load, then Redux for
subsequent client-side updates (filtering, pagination, real-time refreshes).

### Auth guards & routing guards

Dashboard pages typically require authentication. Handle this in `getServerSideProps`
so unauthenticated users never see the page flash:

```tsx
// Reusable auth guard — use in any protected page's getServerSideProps
export const withAuth = (
  handler?: GetServerSideProps
): GetServerSideProps => async (context) => {
  const { req } = context;
  const token = req.cookies['auth_token']; // or however auth is stored

  if (!token) {
    return {
      redirect: { destination: '/login', permanent: false },
    };
  }

  // Optionally check permissions
  // const user = await verifyToken(token);
  // if (!user.hasPermission('admin')) {
  //   return { redirect: { destination: '/unauthorized', permanent: false } };
  // }

  // If a handler was passed, run it (for pages that also need SSR data)
  if (handler) return handler(context);
  return { props: {} };
};

// Usage in a protected page
export const getServerSideProps = withAuth(async (context) => {
  // Fetch page-specific data here
  return { props: { /* ... */ } };
});
```

**For client-side route protection** (when SSR guard isn't used):
```tsx
// hooks/useAuthGuard.ts
const useAuthGuard = () => {
  const router = useRouter();
  const isAuthenticated = useSelector(selectIsAuthenticated);

  useEffect(() => {
    if (!isAuthenticated) {
      router.replace('/login');
    }
  }, [isAuthenticated, router]);

  return isAuthenticated;
};

// In a page
const DashboardPage: React.FC = () => {
  const isAuthenticated = useAuthGuard();
  if (!isAuthenticated) return null; // prevent flash while redirecting
  return <Dashboard />;
};
```

**Prefer SSR guards** (`getServerSideProps` redirect) over client-side guards when
possible — they prevent the page from rendering at all, avoiding content flash.

### Layout pattern (Pages Router)

Next.js Pages Router doesn't have built-in layouts like App Router. The
`getLayout` pattern wraps pages with shared layout (sidebar, header, footer)
without re-mounting on navigation:

```tsx
// types/page.ts
import type { NextPage } from 'next';
import type { ReactElement, ReactNode } from 'react';

export type NextPageWithLayout = NextPage & {
  getLayout?: (page: ReactElement) => ReactNode;
};

// pages/_app.tsx
import type { AppProps } from 'next/app';
import type { NextPageWithLayout } from 'types/page';

type AppPropsWithLayout = AppProps & {
  Component: NextPageWithLayout;
};

const App = ({ Component, pageProps }: AppPropsWithLayout) => {
  const getLayout = Component.getLayout ?? ((page) => page);
  return getLayout(<Component {...pageProps} />);
};

export default App;

// layouts/DashboardLayout.tsx
const DashboardLayout: React.FC<{ children: React.ReactNode }> = ({ children }) => (
  <div className="flex">
    <SideNavbar />
    <div className="flex-1">
      <TopNavbar />
      <main>{children}</main>
    </div>
  </div>
);

// pages/dashboard/applications/index.tsx
const ApplicationsPage: NextPageWithLayout = () => {
  return <ApplicationTable /* ... */ />;
};

ApplicationsPage.getLayout = (page) => (
  <DashboardLayout>{page}</DashboardLayout>
);

export default ApplicationsPage;
```

**Layout rules:**
- Define layouts in `layouts/` directory
- Pages opt into layouts via `getLayout` — not every page uses the same layout
- Layouts persist across page navigations (sidebar state, scroll position preserved)
- Auth-gated layouts can check auth and redirect before rendering children

### Error boundaries

Production pages need error boundaries to prevent a component crash from breaking
the entire page. Place them at the organism or page-section level:

```tsx
// components/shared/ErrorBoundary.tsx
import React, { Component, ErrorInfo, ReactNode } from 'react';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
  onError?: (error: Error, errorInfo: ErrorInfo) => void;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    // Log to error tracking service (Sentry, etc.)
    console.error('ErrorBoundary caught:', error, errorInfo);
    this.props.onError?.(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback ?? (
        <div>
          <Typography variant="h20">Something went wrong</Typography>
          <Typography variant="b14" color="neutralSubdued">
            Please refresh the page or try again later.
          </Typography>
          <Button onClick={() => this.setState({ hasError: false, error: null })}>
            Try Again
          </Button>
        </div>
      );
    }
    return this.props.children;
  }
}

export default ErrorBoundary;
```

**Where to place error boundaries:**
```tsx
// In a page — wrap each independent section
const ApplicationsPage: React.FC = () => (
  <div>
    <ErrorBoundary fallback={<HeaderFallback />}>
      <DashboardHeader />
    </ErrorBoundary>
    <ErrorBoundary fallback={<TableFallback />}>
      <ApplicationTable /* ... */ />
    </ErrorBoundary>
  </div>
);
```

**Rules:**
- Wrap organisms or page sections — not atoms or molecules (too granular)
- Each boundary gets its own fallback UI (not a generic "something went wrong" for the whole page)
- The fallback should match the approximate size/shape of what it replaces to avoid layout shift
- Error boundaries only catch render errors, not event handler errors — use try/catch in handlers

---

## Data Flow Pattern

```
Page (Redux + routing)
  └── dispatches actions (saga handles async), reads selectors
  └── passes data + callbacks as props ↓
      └── Organism (layout + composition)
          └── receives props, composes molecules
          └── passes slices of data + callbacks ↓
              └── Molecule (functional group)
                  └── receives single item + callbacks
                  └── renders atoms ↓
                      └── Atom (pure visual)
                          └── receives primitives, renders UI
```

**Data flows down** via props. **Events flow up** via callbacks. No component reaches
up to Redux or sideways to another component's state.

### Prop interface patterns

```tsx
// Atom — primitive props
interface ButtonProps {
  label: string;
  variant: 'primary' | 'secondary';
  onClick: () => void;
  disabled?: boolean;
  isLoading?: boolean;
}

// Molecule — domain object + callback
interface ApplicationCardProps {
  application: LoanApplication;      // domain type from types/
  onClick: () => void;
}

// Organism — array + state + multiple callbacks
interface ApplicationTableProps {
  applications: LoanApplication[];
  isLoading: boolean;
  error: string | null;
  onFilterChange: (filter: string) => void;
  onRowClick: (id: string) => void;
  onRetry: () => void;
}

// Page — no props (reads from Redux and router)
```

### TypeScript rules

1. **Use `React.FC<Props>` or `FunctionComponent<Props>` typing** — both work, pick one and stay consistent in a repo
2. **Props interface defined directly above** the component in the same file
3. **Import domain types** from `types/` — don't redefine them in components
4. **No `any`** — if the type is unknown, use `unknown` and narrow
5. **Optional props** use `?` with default values in destructuring

---

## Redux & State Management

**For full code examples (slice, saga, RTK Query, service files), see
`references/component-structure.md`.**

### State management options

Three common patterns — pick the right one for the situation:

| Pattern | When to use |
|---------|-------------|
| **Redux + Saga** | Complex async flows, multi-step side effects, existing saga infrastructure |
| **Redux Toolkit + Saga** | Same as above, with cleaner slice syntax |
| **RTK Query** | Simple data fetching, caching, auto-refetch |
| **Local state (`useState`)** | Single-component UI state, form inputs, toggles |

Saga is not mandatory but is common in repos with significant async middleware history.

### When to create Redux state (CRITICAL)

**Only create a Redux slice/state when the data is used in multiple places or has
a generic use case.** Don't create Redux state unnecessarily.

```
Does this data get used by multiple components/pages?
├── YES → Redux slice (shared state)
└── NO → Is it a simple API fetch + display?
    ├── YES → RTK Query or local hook (no slice needed)
    └── NO → useState in the component
```

**Before creating a new slice, check if one already exists:**
- Search `store/slices/` for existing slices related to this feature
- Check if the data you need is already in an existing slice's state
- If it exists, use the existing selectors — don't duplicate state

```tsx
// ❌ Creating a new slice when one exists
// store/slices/newApplicationSlice.ts  ← DON'T

// ✅ Reuse existing slice
import { selectApplications } from 'store/slices/applicationSlice'; // ← already exists
```

### Key rules

- **Redux hooks only in pages** (or custom hooks) — never in organisms/molecules
- **Service files use the proxy pattern** from `api-mapper`:
  `api.get('/api/backendProxy', { params: { path: 'lead/applications/list' } })`
- **Form state lives in React Final Form (or React Hook Form)** — not Redux, not `useState`
- **Form submit dispatches a Redux action** — the form doesn't call APIs directly (saga handles it)

---

## Component Internal Structure

**For detailed examples (before/after, hook extraction, sub-components),
read `references/component-structure.md`.**

### Core principles

1. **Single Responsibility** — one component = one job. Don't mix UI + API + business logic.
2. **Reusable & Configurable** — use props, don't hardcode. A Button shouldn't know it's on the KYC page.
3. **Reuse before creating** — before building anything, check if a similar component exists.
   Reuse it. If it's close but not exact, extend it with a new variant or prop. Only BUILD
   NEW when nothing close exists.
4. **Predictable State** — keep state minimal and local. Lift up only when a sibling needs it.
5. **Clean Separation** — UI (JSX) lives in the component, logic lives in hooks, side effects live in services.
6. **No unnecessary complexity** — a simple component stays simple. Don't add abstractions,
   hooks, config maps, or folder structures to a 30-line atom. Match the complexity of the
   solution to the complexity of the problem.
7. **Optimize only when needed** — don't wrap everything in `React.memo`, `useCallback`,
   `useMemo` by default. Profile first, optimize the bottleneck. Premature optimization
   adds overhead for zero gain. Use performance patterns only when:
   - A component re-renders expensively (large lists, charts, heavy computations)
   - A callback prop causes unnecessary child re-renders (confirmed, not assumed)
   - A derived value is genuinely expensive to compute

### Strict ordering inside a component

Always maintain this order — makes any component instantly readable:

```tsx
// 1. Imports
import React, { useState, useEffect, useMemo, useCallback } from 'react';

// 2. Types / Interfaces
interface UserCardProps {
  name: string;
  age: number;
  onClick?: () => void;
}

// 3. Constants & pure helpers (OUTSIDE the component)
const formatAge = (age: number) => `${age} years`;

// 4. Sub-components (colocated, if small)
const StatusDot: React.FC<{ active: boolean }> = ({ active }) => (
  <span className={/* ... */} />
);

// 5. Main component
const UserCard: React.FC<UserCardProps> = ({ name, age, onClick }) => {
  // a. State
  const [isActive, setIsActive] = useState(false);

  // b. Derived state (useMemo)
  const label = useMemo(() => `${name} (${formatAge(age)})`, [name, age]);

  // c. Handlers (useCallback)
  const handleClick = useCallback(() => {
    setIsActive((prev) => !prev);
    onClick?.();
  }, [onClick]);

  // d. Side effects (useEffect)
  useEffect(() => {
    // subscriptions, analytics, etc.
    return () => { /* cleanup */ };
  }, []);

  // e. JSX return (LAST — always)
  return (
    <div onClick={handleClick}>
      <StatusDot active={isActive} />
      <h3>{label}</h3>
    </div>
  );
};

export default UserCard;
```

### Folder structure for scalable components

For complex components (molecules and above), use a folder:

```
components/
  atoms/
    Button.tsx              # Simple — single file is fine
  molecules/
    ApplicationCard/
      ApplicationCard.tsx   # Component
      ApplicationCard.types.ts  # Interfaces
      useApplicationCard.ts # Custom hook (logic)
      index.ts              # Re-export
```

Single-file is fine for atoms. Folder structure kicks in when you have types + hook + component.

### Presentational vs Container pattern

**Presentational (UI only)** — receives data via props, renders it, fires callbacks:
```tsx
const ScoreTag: React.FC<{ score: number; max: number }> = ({ score, max }) => {
  const color = getScoreColor(score, max);
  return <Tags variant="outline" color={color}>{score}/{max}</Tags>;
};
```

**Container (logic)** — owns state, calls hooks, passes data down:
```tsx
const ScoreTagContainer: React.FC<{ testId: string }> = ({ testId }) => {
  const { score, maxScore } = useTestScore(testId);
  return <ScoreTag score={score} max={maxScore} />;
};
```

### Extract logic — always

```tsx
// ❌ API + UI mixed in one component
useEffect(() => { fetch('/api/user').then(...) }, []);

// ✅ Logic in a hook, component just renders
// hooks/useUser.ts
export const useUser = () => { /* fetch, state, error handling */ };

// UserCard.tsx
const { user, isLoading } = useUser();
```

### Performance patterns (use ONLY when needed)

Don't optimize by default. A simple component with no performance issues doesn't
need `React.memo`, `useCallback`, or `useMemo`. Adding them everywhere creates
overhead and makes code harder to read for zero benefit.

**When to actually optimize:**
- `React.memo` — component re-renders frequently with same props (e.g., list items
  in a large list where parent re-renders on scroll/filter)
- `useCallback` — a handler is passed to a memoized child and causes it to re-render
- `useMemo` — a computation is genuinely expensive (filtering 1000+ items, heavy math)
- `useRef` — for values that shouldn't trigger re-renders (timers, stream refs,
  previous values, audio/websocket handles)
- **Debounce** — search inputs, API calls on keystroke, resize handlers

**When NOT to optimize:**
- A component that renders once or rarely
- A handler that's only used by a non-memoized child
- A derived value that's a simple string concatenation or lookup
- An atom or small molecule that renders in milliseconds

### Config maps over conditionals

```tsx
// ❌ 30-line if/else chain
const getButton = (status) => {
  if (status === 'COMPLETED') return <Button variant="outlined">...</Button>;
  if (status === 'LOCKED') return <Button variant="contained">...</Button>;
  // ... 10 more branches
};

// ✅ Config map — data-driven, extensible, testable
const BUTTON_CONFIG: Record<TestStatus, ButtonConfig> = {
  COMPLETED: { variant: 'outlined', color: 'neutral', label: 'View Feedback' },
  UNLOCKED: { variant: 'contained', color: 'primary', label: 'Start Test' },
  LOCKED: { variant: 'contained', color: 'primaryLight', label: 'Unlock Now' },
};

const ActionButton: React.FC<{ status: TestStatus }> = ({ status }) => {
  const config = BUTTON_CONFIG[status];
  return <Button variant={config.variant} color={config.color}>{config.label}</Button>;
};
```

### Mental model

> A React component = a pure UI function + controlled side effects + isolated logic

- **UI** → presentational components (dumb, prop-driven)
- **Logic** → custom hooks (`useXyz`)
- **Side effects** → services layer + `useEffect` in hooks
- **API** → separate service files, never in components

### File length guidelines

| Level | Target | Extract if exceeding |
|-------|--------|---------------------|
| Atom | 80 lines | Rarely needs it |
| Molecule | 150 lines | Extract helpers, sub-components |
| Organism | 250 lines | Hook + sub-components |
| Page | 120 lines | Should be thin wiring |

---

## Component Splitting Rules

### When to split

- File exceeds 150 lines (atoms/molecules) or 300 lines (organisms)
- A section of JSX is reused in 2+ places
- A group of elements has its own loading/error/empty state
- A block of UI is conditionally rendered (desktop vs mobile version)

### When NOT to split

- The "component" would only be used in one place and is under 50 lines
- Splitting would require passing 8+ props through just to reach a child
- The visual grouping doesn't represent a meaningful UI concept

### Where to put new components

| If the component is... | Put it in... |
|------------------------|-------------|
| Generic, reusable, no domain knowledge | `atoms/` |
| Combines 2-5 atoms, domain-aware | `molecules/` |
| Full page section, many molecules | `organisms/` |
| Feature-specific, not reusable | `components/[feature]/` (colocated) |
| Shared across multiple features | `components/shared/` |

---

## Visual States Checklist

Every component with user interaction should handle these states:

1. **Default** — normal resting state
2. **Loading** — skeleton or spinner while data fetches
3. **Empty** — "No items yet" when the list is empty
4. **Error** — "Something went wrong" + retry button
5. **Disabled** — reduced opacity, `cursor-not-allowed`
6. **Hover** — visual feedback on interactive elements
7. **Focus** — keyboard navigation indicator
8. **Active/Selected** — current selection highlighted

The page is responsible for switching between loading/empty/error/data states.
Components should accept `isLoading`, `isEmpty`, `error` props where relevant.

```tsx
// Pattern: state switching in page or organism
{isLoading && <TableSkeleton />}
{error && <ErrorState message={error} onRetry={handleRetry} />}
{!isLoading && !error && applications.length === 0 && <EmptyState />}
{!isLoading && !error && applications.length > 0 && (
  <ApplicationTable applications={applications} /* ... */ />
)}
```

### Error handling in sagas / async flows

When an API call fails, show a toast notification. A common Next.js + MUI setup uses
notistack (`enqueueSnackbar` / `useSnackbar`) on top of MUI's `Snackbar`. Astro/non-MUI
repos typically wire up a custom toast.

```tsx
// In a saga — show toast on API failure
import { enqueueSnackbar } from 'notistack';

function* fetchApplications(action: any): Generator<any, any, any> {
  try {
    const res = yield call(applicationApi.getApplications, action.payload);
    if (res.data.success) {
      yield put(actions.fetchSuccess(res.data.data));
    } else {
      yield put(actions.fetchError(res.data.message));
      enqueueSnackbar(res.data.message || 'Something went wrong', { variant: 'error' });
    }
  } catch (e: any) {
    yield put(actions.fetchError(e.message));
    enqueueSnackbar('Something went wrong. Please try again.', { variant: 'error' });
  }
}
```

**Variants available:**
```tsx
enqueueSnackbar('Saved successfully!', { variant: 'success' });
enqueueSnackbar('Something went wrong', { variant: 'error' });
enqueueSnackbar('Please check your input', { variant: 'warning' });
enqueueSnackbar('Processing...', { variant: 'info' });

// With action button
enqueueSnackbar('Item deleted', {
  variant: 'default',
  action: (key) => (
    <Button onClick={() => { handleUndo(); closeSnackbar(key); }}>Undo</Button>
  ),
});
```

**Requires `<SnackbarProvider>` once** in `_app.tsx`:
```tsx
import { SnackbarProvider } from 'notistack';
// In _app.tsx, wrap the app:
<SnackbarProvider anchorOrigin={{ vertical: 'top', horizontal: 'center' }} />
```

---

## Segment Event Tracking

**For full patterns, helper extraction, and examples, read `references/segment-events.md`.**

A common setup uses Segment analytics via a `trackEventV2(eventName, attributes)`
wrapper. PMs provide event specs in PRDs — the developer wires them into components.

### Key rules

- **`trackEventV2` auto-adds** UTM params, platform, country, referrer, pageUrl — only
  pass event-specific attributes
- **Page Viewed** → fire in `useEffect` on mount in the page component
- **Click** → fire in the click handler (page or container level)
- **Events live in pages/containers** — not in presentational components. Pass callbacks
  if a child triggers the event.
- **Use exact PM attribute names** — `pageName`, `contentName`, `filterName`. Don't rename.
- **Default missing values to `"NA"`** — never `undefined`
- **Never `await` tracking calls** — they're async with a 600ms fallback, don't block UI
- **Pull event data from existing state** — use Redux selectors or hook values, don't
  make separate API calls just for tracking
- **10+ events on one page?** Extract into a helper file: `helpers/[feature]Events.ts`

---

## Proactive Edge-Case Handling During Code Gen

When implementing a task, don't just code the happy path described in the acceptance
criteria. Think through the obvious interaction and state edge cases and handle them
in the implementation. These are things any experienced frontend dev would catch:

### Handle silently (add to your code without asking)

**Selection state after list mutation:**
If user action reorders, adds, or removes items from a list/tabs/filters, the
active selection must stay coherent. If a new item is inserted at index 0, decide
whether the selection should follow the item (track by ID) or follow the position
(always select first). Default to tracking by ID unless the UX clearly means
"always show the first."

**Disable during async actions:**
Any button that triggers an API call should disable + show loading until the call
resolves. Double-submit is a real bug — prevent it.

**Pagination reset on filter change:**
If the user is on page 3 and changes a filter, reset to page 1.

**Stale data after mutations:**
After a create/update/delete, refetch or update the relevant list data. Don't leave
the user staring at stale data.

**Empty → populated → empty transitions:**
Handle all three states: first load (loading), data arrives (render), data is
empty (empty state). Also handle the reverse — if the last item is deleted, show
the empty state without a full page refresh.

**Form submit button states:**
Disable when: form is pristine, validation fails, submission is in progress.
Re-enable after success or failure.

**Debounce user input that triggers API calls:**
Search inputs, typeahead filters, any keystroke-driven fetch — debounce 300-500ms.

**Focus management:**
After a modal closes, return focus to the trigger element. After an inline action
(delete, edit), keep focus in a sensible place, not lost to the top of the page.

### Ask the user when non-obvious

If two reasonable behaviors exist and the "right" one depends on product intent, ask
before implementing. Examples:

- "After the user submits this form successfully, should I redirect to the list page
  or stay on the form with a success message?"
- "When the API returns an error during filter change, should I show the error and
  keep the old results visible, or clear the results and show a full-page error?"
- "This list can get very long — should I add virtual scrolling, or is pagination
  enough?"

**The rule:** If you're confident about the right behavior, implement it. If you'd
flip a coin between two valid approaches, ask.

---

## Downstream Integration

This skill works alongside `component-styling`:

| Question | Which skill answers |
|----------|-------------------|
| "Where should this component go?" | **This skill** (page-architecture) |
| "How should this component look?" | **component-styling** |
| "What props should it accept?" | **This skill** |
| "What Tailwind classes / theme tokens to use?" | **component-styling** |
| "Should I use Redux here?" | **This skill** (only in pages) |
| "How do I make this responsive?" | **component-styling** |