## Component Internal Structure

A component should read like a story — imports, types, helpers, hook, render. Not a
dump of inline functions, conditional chains, and tangled state.

### Anatomy of a clean component

```
1. Imports
2. Types / Interfaces
3. Constants & helper functions (pure, no hooks)
4. Sub-components (small, colocated)
5. Custom hook (if component has non-trivial logic)
6. Main component (mostly JSX, minimal logic)
7. Export
```

### Extract logic into custom hooks

If a component has state management, derived values, or side effects, pull them into
a custom hook. The component itself should be almost pure render.

```tsx
// ❌ Messy — logic tangled into the component
const MocktestCard: React.FC<Props> = ({ test }) => {
  const [isExpanded, setIsExpanded] = useState(false);
  const { status, score, maxScore, bandScore, scoreType } = test;
  const isComplete = status === TestStatus.COMPLETED;

  const getScoreColor = (score?: number, total?: number) => { /* 10 lines */ };
  const getBandColor = (bandScore?: string) => { /* 15 lines */ };
  const getButton = (status: TestStatus) => { /* 30 lines of conditionals */ };
  const getTag = (status: TestStatus, scoreType: ScoreType) => { /* 20 lines */ };

  return ( /* JSX using all the above inline */ );
};

// ✅ Clean — logic extracted, component is just render
const MocktestCard: React.FC<Props> = ({ test, onAction }) => {
  const { buttonConfig, tagConfig, isComplete } = useMocktestCard(test);

  return (
    <CardContainer>
      <CardHeader icon={test.iconLink} isComplete={isComplete} title={test.heading} />
      <CardFooter
        status={test.status}
        tag={tagConfig && <ScoreTag {...tagConfig} />}
        button={<ActionButton {...buttonConfig} onClick={() => onAction(test)} />}
        questionCount={test.totalQuestions}
        duration={test.duration}
      />
    </CardContainer>
  );
};
```

### The custom hook pattern

```tsx
// hooks/useMocktestCard.ts
const useMocktestCard = (test: TestsDto) => {
  const { status, score, maxScore, bandScore, scoreType } = test;

  const isComplete = status === TestStatus.COMPLETED;

  const scoreColor = useMemo(() => {
    if (score == null || maxScore == null) return 'danger';
    const pct = (score / maxScore) * 100;
    if (pct <= 50) return 'danger';
    if (pct < 80) return 'warning';
    return 'success';
  }, [score, maxScore]);

  const buttonConfig = useMemo(() =>
    getButtonConfig(status, /* other params */),
    [status]
  );

  const tagConfig = useMemo(() =>
    getTagConfig(status, scoreType, score, maxScore, bandScore),
    [status, scoreType, score, maxScore, bandScore]
  );

  return { isComplete, scoreColor, buttonConfig, tagConfig };
};
```

### Extract pure helper functions out of the component

Functions that don't use hooks or component state should live outside the component
— either at the top of the file or in a `utils/` file if reused elsewhere.

```tsx
// ✅ Pure functions — defined outside the component
const getScoreColor = (score: number, total: number): TagColor => {
  const pct = (score / total) * 100;
  if (pct <= 50) return 'danger';
  if (pct < 80) return 'warning';
  return 'success';
};

const formatDuration = (minutes: number): string => {
  if (minutes < 60) return `${minutes} min`;
  return `${Math.floor(minutes / 60)}h ${minutes % 60}m`;
};

// Component uses them — no definitions cluttering the render
const ScoreTag: React.FC<Props> = ({ score, maxScore }) => {
  const color = getScoreColor(score, maxScore);
  return <Tags variant="outline" color={color} size="large">...</Tags>;
};
```

### Extract sub-components (colocated or separate files)

When a section of JSX is self-contained (has its own props, represents a visual unit),
extract it as a sub-component. Keep it in the same file if it's only used there,
or move to its own file if reused.

```tsx
// Sub-component — same file (only used by MocktestCard)
const CardHeader: React.FC<{
  icon: string;
  isComplete: boolean;
  title: string;
}> = ({ icon, isComplete, title }) => (
  <Box display="flex" flexDirection="column" gap="s20" pb="s8">
    <Box display="flex" justifyContent="space-between">
      <Image src={icon} height={24} width={24} alt="heading" />
      {isComplete && <Tags variant="outline" color="neutral" size="small">Completed</Tags>}
    </Box>
    <Typography color="neutralHeading" fontWeight={600} variant="h20" mobileVariant="h16">
      {title}
    </Typography>
  </Box>
);

// Main component composes sub-components
const MocktestCard: React.FC<Props> = ({ test, onAction }) => (
  <Box borderRadius="r12" border="1px solid" borderColor="neutralDefault" bg="neutralWhite" p="s16">
    <CardHeader icon={test.iconLink} title={test.heading} isComplete={test.isComplete} />
    {/* ... */}
  </Box>
);
```

### Avoid render functions — use sub-components instead

```tsx
// ❌ Render functions inside a component
const MyComponent = () => {
  const renderHeader = () => <div>...</div>;
  const renderBody = () => <div>...</div>;
  const renderFooter = () => <div>...</div>;

  return (
    <div>
      {renderHeader()}
      {renderBody()}
      {renderFooter()}
    </div>
  );
};

// ✅ Sub-components (proper React components with their own props)
const MyComponent = () => (
  <div>
    <Header title={title} />
    <Body items={items} onAction={handleAction} />
    <Footer links={links} />
  </div>
);
```

Why: render functions re-create on every render, can't be memoized, don't show up
in React DevTools, and hide the data flow. Sub-components are cheaper, debuggable,
and self-documenting.

### Conditional rendering — keep it clean

```tsx
// ❌ Deeply nested ternaries
{status === 'loading' ? <Spinner /> : status === 'error' ? <Error /> : items.length === 0 ? <Empty /> : <List items={items} />}

// ✅ Early returns or mapping
if (isLoading) return <Skeleton />;
if (error) return <ErrorState message={error} onRetry={onRetry} />;
if (items.length === 0) return <EmptyState />;
return <List items={items} />;

// ✅ Or a status config map for button/tag variants
const STATUS_BUTTON_MAP: Record<TestStatus, ButtonConfig> = {
  [TestStatus.COMPLETED]: { variant: 'outlined', color: 'neutral', label: 'View Feedback' },
  [TestStatus.UNLOCKED]: { variant: 'contained', color: 'primary', label: 'Start Test' },
  [TestStatus.LOCKED]: { variant: 'contained', color: 'primaryLight', label: 'Unlock Now' },
};
```

### File length guidelines

| Component level | Clean max | Extract if exceeding |
|----------------|-----------|---------------------|
| Atom | 80 lines | Rarely needs extraction |
| Molecule | 150 lines | Extract helpers, sub-components |
| Organism | 250 lines | Extract into hook + sub-components |
| Page | 120 lines | Should be thin — just wiring |

---

## Redux Integration Pattern

### Saga pattern (the most common pattern in this stack)

Many of these repos use Redux with Saga for async flows. The pattern has 4 parts:
constants, actions, saga, and reducer/slice.

**Constants:**
```tsx
// constants/application-constants.ts
const ApplicationConstants = {
  FETCH_APPLICATIONS: 'FETCH_APPLICATIONS',
  FETCH_APPLICATIONS_SUCCESS: 'FETCH_APPLICATIONS_SUCCESS',
  FETCH_APPLICATIONS_ERROR: 'FETCH_APPLICATIONS_ERROR',
};
export default ApplicationConstants;
```

**Actions:**
```tsx
// actions/application-actions.ts
export const applicationActions = {
  fetchApplications: (params?: ApplicationListParams) => ({
    type: ApplicationConstants.FETCH_APPLICATIONS,
    payload: params,
  }),
  fetchApplicationsSuccess: (data: ApplicationListResponse) => ({
    type: ApplicationConstants.FETCH_APPLICATIONS_SUCCESS,
    payload: data,
  }),
  fetchApplicationsError: (error: string) => ({
    type: ApplicationConstants.FETCH_APPLICATIONS_ERROR,
    payload: error,
  }),
};
```

**Saga:**
```tsx
// sagas/application-saga.ts
import { call, put, takeLatest } from 'redux-saga/effects';
import { applicationActions } from '../actions/application-actions';
import { applicationApi } from '../apis/application-apis';
import ApplicationConstants from '../constants/application-constants';

function* fetchApplications(action: ReturnType<typeof applicationActions.fetchApplications>): Generator<any, any, any> {
  try {
    const res = yield call(applicationApi.getApplications, action.payload);
    if (res.data.success) {
      yield put(applicationActions.fetchApplicationsSuccess(res.data.data));
    } else {
      yield put(applicationActions.fetchApplicationsError(res.data.message));
    }
  } catch (e: any) {
    console.error(e);
    yield put(applicationActions.fetchApplicationsError(e.message));
  }
}

function* applicationSaga() {
  yield takeLatest(
    ApplicationConstants.FETCH_APPLICATIONS,
    fetchApplications,
  );
}

export default applicationSaga;
```

**Reducer (Redux Toolkit slice):**
```tsx
// store/slices/applicationSlice.ts
import { createSlice } from '@reduxjs/toolkit';
import ApplicationConstants from '../constants/application-constants';

const applicationSlice = createSlice({
  name: 'applications',
  initialState: {
    items: [] as LoanApplication[],
    isLoading: false,
    error: null as string | null,
    activeFilter: 'ALL' as ApplicationStatus | 'ALL',
    totalCount: 0,
  },
  reducers: {
    setFilter: (state, action) => {
      state.activeFilter = action.payload;
    },
  },
  extraReducers: (builder) => {
    builder
      .addMatcher(
        (action) => action.type === ApplicationConstants.FETCH_APPLICATIONS,
        (state) => { state.isLoading = true; state.error = null; },
      )
      .addMatcher(
        (action) => action.type === ApplicationConstants.FETCH_APPLICATIONS_SUCCESS,
        (state, action) => {
          state.isLoading = false;
          state.items = action.payload.items;
          state.totalCount = action.payload.totalCount;
        },
      )
      .addMatcher(
        (action) => action.type === ApplicationConstants.FETCH_APPLICATIONS_ERROR,
        (state, action) => {
          state.isLoading = false;
          state.error = action.payload;
        },
      );
  },
});

// Selectors
export const selectApplications = (state: RootState) => state.applications.items;
export const selectIsLoading = (state: RootState) => state.applications.isLoading;
export const selectError = (state: RootState) => state.applications.error;

export default applicationSlice.reducer;
```

### Saga patterns cheatsheet

| Pattern | When to use |
|---------|------------|
| `takeLatest` | Default — cancels previous if a new dispatch comes in (fetching, filtering) |
| `takeEvery` | When every dispatch matters (logging, non-idempotent actions) |
| `call(fn, args)` | Calling async functions (API calls) |
| `put(action)` | Dispatching actions from inside a saga |
| `select(selector)` | Reading Redux state inside a saga |

### Service file pattern

Uses the proxy pattern from `api-mapper`:

```tsx
// services/applicationService.ts
import api from 'service/api';

const PROXY_ROUTE = '/api/backendProxy'; // From api-mapper

export const getApplications = (params?: ApplicationListParams) =>
  api.get(PROXY_ROUTE, { params: { path: 'lead/applications/list', ...params } });

export const getApplicationDetail = (id: string) =>
  api.get(PROXY_ROUTE, { params: { path: `lead/applications/${id}` } });
```

### RTK Query pattern (growing adoption)

Use RTK Query for straightforward data fetching that doesn't need complex saga flows.
It provides caching, auto-refetch, and loading/error states out of the box.

```tsx
// store/api/applicationApi.ts
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

const PROXY_ROUTE = '/api/backendProxy';

export const applicationApi = createApi({
  reducerPath: 'applicationApi',
  baseQuery: fetchBaseQuery({ baseUrl: '' }),
  tagTypes: ['Applications', 'ApplicationDetail'],
  endpoints: (builder) => ({
    // GET — query
    getApplications: builder.query<PaginatedResponse<LoanApplication>, ApplicationListParams>({
      query: (params) => ({
        url: PROXY_ROUTE,
        params: { path: 'lead/applications/list', ...params },
      }),
      transformResponse: (response: ApiSuccessResponse<PaginatedResponse<LoanApplication>>) =>
        response.data,
      providesTags: ['Applications'],
    }),

    // GET by ID — query
    getApplicationDetail: builder.query<LoanApplication, string>({
      query: (id) => ({
        url: PROXY_ROUTE,
        params: { path: `lead/applications/${id}` },
      }),
      transformResponse: (response: ApiSuccessResponse<LoanApplication>) => response.data,
      providesTags: (_result, _error, id) => [{ type: 'ApplicationDetail', id }],
    }),

    // POST — mutation
    createApplication: builder.mutation<LoanApplication, CreateApplicationPayload>({
      query: (payload) => ({
        url: PROXY_ROUTE,
        method: 'POST',
        params: { path: 'lead/applications/create' },
        body: payload,
      }),
      transformResponse: (response: ApiSuccessResponse<LoanApplication>) => response.data,
      invalidatesTags: ['Applications'], // auto-refetches the list after creation
    }),
  }),
});

export const {
  useGetApplicationsQuery,
  useGetApplicationDetailQuery,
  useCreateApplicationMutation,
} = applicationApi;
```

**Register the API in the store:**
```tsx
// store/index.ts
import { configureStore } from '@reduxjs/toolkit';
import { applicationApi } from './api/applicationApi';

export const store = configureStore({
  reducer: {
    [applicationApi.reducerPath]: applicationApi.reducer,
    // ... other slices
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(applicationApi.middleware),
});
```

**Usage in a page:**
```tsx
// pages/dashboard/applications/index.tsx
const ApplicationsPage: React.FC = () => {
  const [filters, setFilters] = useState<ApplicationListParams>({ page: 1 });
  const { data, isLoading, error, refetch } = useGetApplicationsQuery(filters);

  // No useEffect needed — RTK Query fetches automatically when params change
  return (
    <ApplicationTable
      applications={data?.items ?? []}
      isLoading={isLoading}
      error={error ? 'Failed to load' : null}
      onFilterChange={(status) => setFilters({ ...filters, status, page: 1 })}
      onPageChange={(page) => setFilters({ ...filters, page })}
      onRetry={refetch}
    />
  );
};
```

**When to use RTK Query vs Redux + Saga:**

| Use RTK Query when... | Use Redux + Saga when... |
|----------------------|-------------------------|
| Simple fetch + display (no complex side effects) | Multi-step async flows (fetch → transform → dispatch → fetch again) |
| Data is only used by one page/component | Data is shared across many pages via Redux store |
| You want built-in caching + auto-refetch | You need granular control over when/how data refreshes |
| CRUD operations with automatic cache invalidation | Complex error handling flows (retries, fallbacks, rollbacks) |

---
## Form Architecture

### React Final Form pattern

A common choice for complex forms is React Final Form for complex forms:

```tsx
// pages/kyc/personal-info.tsx
import { Form, Field } from 'react-final-form';

const PersonalInfoPage: React.FC = () => {
  const handleSubmit = async (values: PersonalInfoFormValues) => {
    await dispatch(submitPersonalInfo(values));
  };

  return (
    <Form
      onSubmit={handleSubmit}
      validate={validatePersonalInfo}
      render={({ handleSubmit, submitting, pristine }) => (
        <form onSubmit={handleSubmit}>
          {/* Use MUI TextField / Select / Autocomplete with Tailwind className for styling */}
          {/* In Tailwind repos, use Field + custom FormField molecule */}
          <Button type="submit" disabled={submitting || pristine}>
            Continue
          </Button>
        </form>
      )}
    />
  );
};
```

### Form rules

1. **Form state lives in React Final Form** — not in Redux, not in `useState`
2. **Validation functions are pure** — defined in a separate file or inline
3. **Submit handler dispatches a Redux action** — the form doesn't call APIs directly (saga handles it)
4. **Form UI components are molecules** — they wrap atoms with labels and error display

---