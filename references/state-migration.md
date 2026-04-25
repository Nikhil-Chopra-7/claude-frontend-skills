# State Migration: Redux Saga → RTK Query

Guide for incrementally migrating features from the Redux + Saga pattern to
RTK Query. Migration is done per-feature, not all-at-once. Both patterns can coexist
in the same codebase.

---

## When to Migrate

**Migrate when:**
- Building a new feature that's primarily fetch + display (no complex side effects)
- Refactoring an existing feature that has simple async flows
- The saga is just fetch → success/error dispatch with no intermediate logic

**Don't migrate when:**
- The saga has complex flows (multi-step, conditional dispatches, polling loops, etc.)
- The data is shared across many unrelated pages via Redux
- The feature is stable and not being actively changed — migration adds risk for no gain

---

## Migration Steps (per feature)

### Step 1: Identify the pieces to migrate

Map the current saga pattern to what RTK Query replaces:

```
BEFORE (Redux + Saga)                    AFTER (RTK Query)
├── constants/featureConstants.ts    →   (removed)
├── actions/featureActions.ts        →   (removed)
├── sagas/featureSaga.ts             →   (removed)
├── store/slices/featureSlice.ts     →   (removed — unless slice has non-API state)
├── services/featureService.ts       →   store/api/featureApi.ts (RTK Query API)
└── page uses:                       →   page uses:
    useSelector + useDispatch             useGetFeatureQuery / useFeatureMutation
```

### Step 2: Create the RTK Query API slice

```tsx
// store/api/featureApi.ts
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

const PROXY_ROUTE = '/api/backendProxy';

export const featureApi = createApi({
  reducerPath: 'featureApi',
  baseQuery: fetchBaseQuery({ baseUrl: '' }),
  tagTypes: ['Feature'],
  endpoints: (builder) => ({

    // Replaces: FETCH_FEATURES action + saga + reducer case
    getFeatures: builder.query<Feature[], FeatureListParams>({
      query: (params) => ({
        url: PROXY_ROUTE,
        params: { path: 'lead/features/list', ...params },
      }),
      transformResponse: (response: { success: boolean; data: Feature[] }) =>
        response.data,
      providesTags: ['Feature'],
    }),

    // Replaces: CREATE_FEATURE action + saga + reducer case
    createFeature: builder.mutation<Feature, CreateFeaturePayload>({
      query: (payload) => ({
        url: PROXY_ROUTE,
        method: 'POST',
        params: { path: 'lead/features/create' },
        body: payload,
      }),
      transformResponse: (response: { success: boolean; data: Feature }) =>
        response.data,
      invalidatesTags: ['Feature'], // auto-refetches getFeatures
    }),
  }),
});

export const { useGetFeaturesQuery, useCreateFeatureMutation } = featureApi;
```

### Step 3: Register in the store

```tsx
// store/index.ts
import { featureApi } from './api/featureApi';

export const store = configureStore({
  reducer: {
    [featureApi.reducerPath]: featureApi.reducer,
    // Keep existing saga-based slices — they coexist
    applications: applicationSlice.reducer,
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware()
      .concat(featureApi.middleware)
      .concat(sagaMiddleware), // sagas still run for non-migrated features
});
```

### Step 4: Update the page component

```tsx
// BEFORE — Redux + Saga
const FeaturePage: React.FC = () => {
  const dispatch = useDispatch();
  const features = useSelector(selectFeatures);
  const isLoading = useSelector(selectIsLoading);
  const error = useSelector(selectError);

  useEffect(() => {
    dispatch(fetchFeatures());
  }, [dispatch]);

  // ...
};

// AFTER — RTK Query
const FeaturePage: React.FC = () => {
  const [params, setParams] = useState<FeatureListParams>({});
  const { data: features, isLoading, error, refetch } = useGetFeaturesQuery(params);

  // No useEffect needed — RTK Query fetches automatically
  // No useSelector/useDispatch for this data

  // ...
};
```

### Step 5: Clean up old files

Once the page is migrated and tested:
1. Remove the constants file (if nothing else uses it)
2. Remove the actions file
3. Remove the saga (and unregister from root saga)
4. Remove the slice (or keep if it has non-API state like UI toggles)
5. Remove the service file (RTK Query replaces it)

**Check that no other page imports from these files before deleting.**

---

## Handling Error/Success Toasts

Sagas often show toasts on success/error. In RTK Query, handle this in the component
or via `onQueryStarted`:

```tsx
// Option 1: In the component (simple)
const FeaturePage: React.FC = () => {
  const [createFeature, { isLoading, isSuccess, isError, error }] = useCreateFeatureMutation();

  useEffect(() => {
    if (isSuccess) enqueueSnackbar('Created successfully!', { variant: 'success' });
    if (isError) enqueueSnackbar('Something went wrong', { variant: 'error' });
  }, [isSuccess, isError]);
};

// Option 2: In the API slice (reusable)
createFeature: builder.mutation({
  query: (payload) => ({ /* ... */ }),
  async onQueryStarted(payload, { queryFulfilled }) {
    try {
      await queryFulfilled;
      enqueueSnackbar('Created!', { variant: 'success' });
    } catch {
      enqueueSnackbar('Something went wrong', { variant: 'error' });
    }
  },
}),
```

---

## Keeping Non-API State

If the slice has state that isn't from an API (e.g., `activeFilter`, `selectedTab`,
`isModalOpen`), keep the slice for that state. RTK Query handles the API data,
the slice handles the UI state:

```tsx
// Keep this slice — it owns UI state
const featureUiSlice = createSlice({
  name: 'featureUi',
  initialState: { activeFilter: 'ALL', isModalOpen: false },
  reducers: {
    setFilter: (state, action) => { state.activeFilter = action.payload; },
    toggleModal: (state) => { state.isModalOpen = !state.isModalOpen; },
  },
});

// Page combines both
const FeaturePage: React.FC = () => {
  const activeFilter = useSelector(selectActiveFilter); // from UI slice
  const { data } = useGetFeaturesQuery({ filter: activeFilter }); // from RTK Query
};
```

---

## Coexistence Rules

- **RTK Query and Saga middleware run side by side** — no conflict
- **Don't mix patterns for the same data** — one feature uses Saga OR RTK Query, not both
- **Migrate feature by feature** — never a big-bang migration
- **New features default to RTK Query** unless they need complex saga flows
- **Existing features stay on Saga** unless actively being refactored
