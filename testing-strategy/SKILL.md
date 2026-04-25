---
name: testing-strategy
description: >
  Testing strategy and patterns for frontend repos. Covers unit tests
  (Jest + React Testing Library), integration tests (MSW for API mocking), and E2E
  tests (Playwright). Provides patterns for testing components at every atomic level,
  Redux slices, sagas, hooks, service files, and full page flows. Use this skill when
  writing tests, setting up test infrastructure, deciding what to test, or when the
  user asks about testing strategy, coverage, test patterns, or says "write tests for
  this," "add tests," "how should I test this," or "set up testing."
---

# Testing Strategy

You are writing tests for frontend code. This skill defines WHAT to test,
HOW to test it, and WHEN to write tests.

## Testing Stack

| Tool | Purpose | Package |
|------|---------|---------|
| **Jest** | Test runner + assertions | `jest`, `@types/jest` |
| **React Testing Library (RTL)** | Component rendering + interaction | `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/user-event` |
| **MSW** | API mocking (network-level interception) | `msw` |
| **Playwright** | E2E browser tests | `@playwright/test` |

### Setup files

```
src/
├── __tests__/               # Test files mirror src/ structure
│   ├── components/
│   │   ├── atoms/
│   │   ├── molecules/
│   │   └── organisms/
│   ├── pages/
│   ├── store/
│   ├── hooks/
│   └── utils/
├── __mocks__/               # Manual jest mocks
├── test-utils/
│   ├── render.tsx           # Custom render with providers
│   ├── handlers.ts          # MSW request handlers
│   └── server.ts            # MSW server setup
└── e2e/                     # Playwright E2E tests
    ├── fixtures/
    └── *.spec.ts
```

### Custom render with providers

Components need Redux store, theme, and router context. Create a custom render:

```tsx
// test-utils/render.tsx
import { render, RenderOptions } from '@testing-library/react';
import { Provider } from 'react-redux';
import { configureStore } from '@reduxjs/toolkit';
import { ThemeProvider } from '@mui/material/styles';
import { theme } from 'theme/mui-theme'; // repo's MUI theme
import rootReducer from 'store/rootReducer';

interface CustomRenderOptions extends RenderOptions {
  preloadedState?: Partial<RootState>;
  store?: ReturnType<typeof configureStore>;
}

const customRender = (
  ui: React.ReactElement,
  {
    preloadedState = {},
    store = configureStore({ reducer: rootReducer, preloadedState }),
    ...renderOptions
  }: CustomRenderOptions = {}
) => {
  const Wrapper: React.FC<{ children: React.ReactNode }> = ({ children }) => (
    <Provider store={store}>
      <ThemeProvider theme={theme}>
        {children}
      </ThemeProvider>
    </Provider>
  );

  return { ...render(ui, { wrapper: Wrapper, ...renderOptions }), store };
};

export { customRender as render };
export { default as userEvent } from '@testing-library/user-event';
```

### MSW setup

```tsx
// test-utils/handlers.ts
import { http, HttpResponse } from 'msw';

export const handlers = [
  // Default handlers for common endpoints
  http.get('/api/backendProxy', ({ request }) => {
    const url = new URL(request.url);
    const path = url.searchParams.get('path');

    if (path === 'lead/applications/list') {
      return HttpResponse.json({
        success: true,
        data: { items: [], totalCount: 0, page: 1, pageSize: 20 },
        message: null,
        requestId: 'test-req-001',
      });
    }

    return HttpResponse.json({
      success: false,
      data: null,
      message: 'Unknown endpoint',
      requestId: 'test-req-err',
    });
  }),
];

// test-utils/server.ts
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);

// In jest.setup.ts:
// beforeAll(() => server.listen());
// afterEach(() => server.resetHandlers());
// afterAll(() => server.close());
```

---

## What to Test (and What Not To)

### Testing pyramid

```
         /  E2E  \          ← Few: critical user flows only
        /----------\
       / Integration \      ← Some: pages with API + Redux
      /----------------\
     /   Component Unit  \  ← Many: atoms, molecules, organisms
    /----------------------\
   /   Logic Unit (hooks,   \  ← Many: hooks, utils, slices
  /   utils, Redux slices)   \
```

### Always test

| What | Why | How |
|------|-----|-----|
| **Custom hooks** | Business logic lives here | `renderHook` from RTL |
| **Redux slices** (reducers + selectors) | State logic is critical | Direct reducer calls + selector assertions |
| **Utility functions** | Pure logic, easy to test | Plain Jest assertions |
| **Organisms** | Complex composition + conditional rendering | RTL render + user interaction |
| **Form validation** | Prevents bad data | Direct function calls |
| **Pages with conditional states** | Loading/error/empty/data flows | RTL render with MSW |

### Sometimes test (when complex)

| What | When | How |
|------|------|-----|
| **Molecules** | When they have conditional logic or multiple states | RTL render |
| **Sagas** | When they have complex flow logic (not simple fetch) | `redux-saga-test-plan` or manual generator stepping |
| **Service files** | When they do data transformation | Jest with MSW |

### Don't test

- **Atoms with no logic** (a Badge that just renders a className — trust the lib)
- **Styling / CSS** (visual testing is a separate concern)
- **Third-party library behavior** (don't test that MUI Button renders correctly)
- **Implementation details** (don't test internal state values, test visible behavior)

---

## Component Testing Patterns

### Atom test (only if it has logic)

```tsx
// __tests__/components/atoms/StatusBadge.test.tsx
import { render, screen } from 'test-utils/render';
import StatusBadge from 'components/atoms/StatusBadge';

describe('StatusBadge', () => {
  it('renders the label text', () => {
    render(<StatusBadge label="Approved" variant="success" />);
    expect(screen.getByText('Approved')).toBeInTheDocument();
  });

  it('applies the correct variant class', () => {
    const { container } = render(<StatusBadge label="Pending" variant="warning" />);
    // Test visible outcome, not internal className
    expect(screen.getByText('Pending')).toBeInTheDocument();
  });
});
```

### Molecule test

```tsx
// __tests__/components/molecules/ApplicationCard.test.tsx
import { render, screen, userEvent } from 'test-utils/render';
import ApplicationCard from 'components/molecules/ApplicationCard';

const mockApplication = {
  applicationId: 'app_001',
  universityName: 'MIT',
  loanAmount: 1500000,
  status: 'APPROVED' as const,
  applicationDate: '2025-03-15T10:30:00Z',
};

describe('ApplicationCard', () => {
  it('displays application details', () => {
    render(<ApplicationCard application={mockApplication} onClick={jest.fn()} />);

    expect(screen.getByText('MIT')).toBeInTheDocument();
    expect(screen.getByText(/15,00,000/)).toBeInTheDocument(); // INR formatted
    expect(screen.getByText('Approved')).toBeInTheDocument();
  });

  it('calls onClick when clicked', async () => {
    const handleClick = jest.fn();
    render(<ApplicationCard application={mockApplication} onClick={handleClick} />);

    await userEvent.click(screen.getByRole('article')); // or whatever the clickable element is
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

### Organism test (with multiple states)

```tsx
// __tests__/components/organisms/ApplicationTable.test.tsx
import { render, screen, userEvent, within } from 'test-utils/render';
import ApplicationTable from 'components/organisms/ApplicationTable';

const defaultProps = {
  applications: [/* mock data */],
  isLoading: false,
  error: null,
  activeFilter: 'ALL' as const,
  currentPage: 1,
  totalPages: 3,
  onFilterChange: jest.fn(),
  onPageChange: jest.fn(),
  onRowClick: jest.fn(),
};

describe('ApplicationTable', () => {
  it('renders loading skeleton when isLoading', () => {
    render(<ApplicationTable {...defaultProps} isLoading={true} applications={[]} />);
    // Check for skeleton/spinner, not specific implementation
    expect(screen.queryByRole('table')).not.toBeInTheDocument();
  });

  it('renders empty state when no applications', () => {
    render(<ApplicationTable {...defaultProps} applications={[]} />);
    expect(screen.getByText(/no applications/i)).toBeInTheDocument();
  });

  it('renders error state with retry', async () => {
    const onRetry = jest.fn();
    render(<ApplicationTable {...defaultProps} error="Failed to load" onRetry={onRetry} />);

    expect(screen.getByText(/failed to load/i)).toBeInTheDocument();
    await userEvent.click(screen.getByRole('button', { name: /retry/i }));
    expect(onRetry).toHaveBeenCalled();
  });

  it('calls onFilterChange when filter is selected', async () => {
    render(<ApplicationTable {...defaultProps} />);

    await userEvent.click(screen.getByRole('tab', { name: /approved/i }));
    expect(defaultProps.onFilterChange).toHaveBeenCalledWith('APPROVED');
  });
});
```

### Page test (integration — with Redux + MSW)

```tsx
// __tests__/pages/dashboard/applications.test.tsx
import { render, screen, waitFor } from 'test-utils/render';
import { server } from 'test-utils/server';
import { http, HttpResponse } from 'msw';
import ApplicationsPage from 'pages/dashboard/applications';

describe('ApplicationsPage', () => {
  it('fetches and displays applications on mount', async () => {
    server.use(
      http.get('/api/backendProxy', () =>
        HttpResponse.json({
          success: true,
          data: {
            items: [
              { applicationId: 'app_001', universityName: 'MIT', status: 'APPROVED', loanAmount: 1500000 },
            ],
            totalCount: 1,
            page: 1,
            pageSize: 20,
          },
          message: null,
          requestId: 'test-001',
        })
      ),
    );

    render(<ApplicationsPage />, {
      preloadedState: { /* initial Redux state if needed */ },
    });

    // Verify loading state appears first
    expect(screen.getByTestId('loading-skeleton')).toBeInTheDocument();

    // Wait for data to load
    await waitFor(() => {
      expect(screen.getByText('MIT')).toBeInTheDocument();
    });
  });

  it('shows error state when API fails', async () => {
    server.use(
      http.get('/api/backendProxy', () =>
        HttpResponse.json({
          success: false,
          data: null,
          message: 'Something went wrong',
          requestId: 'test-err',
        })
      ),
    );

    render(<ApplicationsPage />);

    await waitFor(() => {
      expect(screen.getByText(/something went wrong/i)).toBeInTheDocument();
    });
  });
});
```

---

## Redux Testing Patterns

### Slice test (reducer + selectors)

```tsx
// __tests__/store/slices/applicationSlice.test.ts
import applicationReducer, {
  selectApplications,
  selectIsLoading,
} from 'store/slices/applicationSlice';
import ApplicationConstants from 'store/constants/application-constants';

describe('applicationSlice', () => {
  const initialState = {
    items: [],
    isLoading: false,
    error: null,
    activeFilter: 'ALL',
    totalCount: 0,
  };

  it('sets isLoading on FETCH_APPLICATIONS', () => {
    const state = applicationReducer(initialState, {
      type: ApplicationConstants.FETCH_APPLICATIONS,
    });
    expect(state.isLoading).toBe(true);
    expect(state.error).toBeNull();
  });

  it('sets items on FETCH_APPLICATIONS_SUCCESS', () => {
    const mockData = { items: [{ applicationId: 'app_001' }], totalCount: 1 };
    const state = applicationReducer(initialState, {
      type: ApplicationConstants.FETCH_APPLICATIONS_SUCCESS,
      payload: mockData,
    });
    expect(state.items).toEqual(mockData.items);
    expect(state.isLoading).toBe(false);
  });

  // Test selectors
  it('selectApplications returns items', () => {
    const rootState = { applications: { ...initialState, items: [{ id: '1' }] } };
    expect(selectApplications(rootState as any)).toEqual([{ id: '1' }]);
  });
});
```

### Custom hook test

```tsx
// __tests__/hooks/useApplicationList.test.ts
import { renderHook, waitFor } from '@testing-library/react';
import { useApplicationList } from 'hooks/useApplicationList';
// wrap with providers if the hook uses Redux or context

describe('useApplicationList', () => {
  it('returns filtered applications', () => {
    const { result } = renderHook(() => useApplicationList('APPROVED'));

    expect(result.current.filteredApps).toEqual(
      expect.arrayContaining([
        expect.objectContaining({ status: 'APPROVED' }),
      ])
    );
  });
});
```

---

## E2E Testing with Playwright

E2E tests cover critical user journeys. Keep them focused on business-critical flows.

```tsx
// e2e/application-flow.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Loan Application Flow', () => {
  test.beforeEach(async ({ page }) => {
    // Login or set auth cookies
    await page.goto('/login');
    await page.fill('[name="email"]', 'test@example.com');
    await page.fill('[name="password"]', 'testpass');
    await page.click('button[type="submit"]');
    await page.waitForURL('/dashboard');
  });

  test('user can view and filter applications', async ({ page }) => {
    await page.goto('/dashboard/applications');

    // Wait for table to load
    await expect(page.getByRole('table')).toBeVisible();

    // Apply filter
    await page.getByRole('tab', { name: /approved/i }).click();

    // Verify filtered results
    await expect(page.getByText('PENDING')).not.toBeVisible();
  });

  test('user can submit a new application', async ({ page }) => {
    await page.goto('/dashboard/applications/new');

    await page.fill('[name="universityName"]', 'MIT');
    await page.fill('[name="loanAmount"]', '1500000');
    await page.selectOption('[name="currency"]', 'INR');

    await page.click('button[type="submit"]');

    // Verify success
    await expect(page.getByText(/application submitted/i)).toBeVisible();
  });
});
```

### What to cover with E2E

- **Login flow** (if auth is frontend-managed)
- **Primary CRUD flows** (create, view, edit, delete the main entity)
- **Critical form submissions** (loan application, KYC, payment)
- **Navigation between key pages**
- **Error recovery** (API failure → retry → success)

### What NOT to cover with E2E

- Every filter combination, pagination edge case (unit/integration handles this)
- Visual styling (use visual regression tools separately if needed)
- Third-party integrations (mock them)

---

## Testing Rules

1. **Test behavior, not implementation.** Assert what the user sees and can interact
   with — not internal state, classNames, or component structure.

2. **Use RTL queries in this priority:**
   - `getByRole` (accessible name) — preferred
   - `getByLabelText` (form fields)
   - `getByText` (visible text)
   - `getByTestId` — last resort only

3. **One concept per test.** A test named `it('works correctly')` is a red flag.
   Each `it()` block tests one specific behavior.

4. **Mock at the network level (MSW), not at the module level.** Don't mock axios
   or service functions — mock the HTTP responses. This catches bugs in the service
   layer too.

5. **Don't test MUI components.** MUI has its own tests. Test YOUR code that uses
   MUI — the props you pass, the callbacks you wire, the conditional rendering
   logic.

6. **Keep test data minimal.** Only include fields the test actually checks. Use
   factory functions or fixtures for complex objects.

7. **Async tests always use `waitFor` or `findBy`.** Don't use `setTimeout` or
   fixed delays.

---

## When to Write Tests

This skill is shared across all three orchestrators:

| Orchestrator | When invoked | Testing focus |
|-------------|-------------|--------------|
| `feature-builder` | Step 7 — after code gen + review | Full test suite: unit + component + integration for new code |
| `feature-updater` | Step 7 — after changes + review | Update existing tests + add tests for changed behavior |
| `bug-resolver` | Step 5 — after fix, before verification | Regression test: fails before fix, passes after |

Also triggered:
- **Refactors:** Before refactoring, ensure tests exist. Write them first as a safety net.
- **When the user asks** — "write tests," "add test coverage"

### Minimum coverage per feature

| Component type | Minimum test coverage |
|---------------|----------------------|
| Atoms (with logic) | 1-2 tests per variant/state |
| Molecules | Test conditional rendering + callbacks |
| Organisms | Test all visual states (loading/empty/error/data) + key interactions |
| Pages | Integration test with MSW — mount, fetch, render, interact |
| Redux slices | Every reducer case + selectors |
| Custom hooks | Return values for key scenarios |
| Utils/validators | All branches + edge cases |
| E2E | 1 test per critical user journey |
