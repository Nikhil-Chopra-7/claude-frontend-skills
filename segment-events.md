## Segment Event Tracking

A common setup uses Segment for analytics. PMs provide event specs in PRDs — the developer
wires them into the correct components.

### The tracking function

```tsx
import { trackEventV2 } from 'utils/segmentEvents'; // or similar path

// Usage — fire event with name + attributes object
trackEventV2("Page Viewed", {
  pageName: "University Shortlist Page 1",
  country: selectedCountry,
  course: selectedCourse,
});

trackEventV2("Click", {
  pageName: "University Shortlist Page 1",
  contentName: "Filter Select",
  filterName: activeFilter,
  country: selectedCountry,
});
```

`trackEventV2` auto-adds: UTM params, platform, country, loginCountry, referrer,
pageUrl, autopay tracking props. You only pass the event-specific attributes.

### Where to fire events

| Event type | Fire from | Pattern |
|-----------|-----------|---------|
| **Page Viewed** | Page component (`useEffect` on mount) | `useEffect(() => { trackEventV2("Page Viewed", {...}) }, [])` |
| **Click** | Event handler (callback prop or page handler) | `onClick={() => { trackEventV2("Click", {...}); handleAction(); }}` |
| **Form Submit** | Submit handler (before or after API call) | `trackEventV2("Form Submitted", {...})` inside handler |
| **State Change** | `useEffect` watching the relevant state | `useEffect(() => { trackEventV2(...) }, [state])` |

### Event data from API responses

Some event attributes need API data (e.g., `isMeetingBooked`, `appliedFilters`).
Pull these from Redux selectors or hook return values — don't make separate API calls
just for tracking.

```tsx
// ✅ Use data already available in the component
const ApplicationsPage: React.FC = () => {
  const applications = useSelector(selectApplications);
  const activeFilters = useSelector(selectActiveFilters);

  useEffect(() => {
    trackEventV2("Page Viewed", {
      pageName: "University Shortlist Page 1",
      country: activeFilters.country,
      course: activeFilters.course,
      isMeetingBooked: applications.some(a => a.meetingBooked) ? "Yes" : "No",
    });
  }, []);
};
```

### Reading PM event specs

PMs typically provide events in a table format:

```
Event Name | Trigger Condition | Event Attributes
Page Viewed | When user views the page | pageName, country, course
Click | When user clicks Filter | pageName, contentName: "Filter Select", filterName
```

When reading these specs:
1. Map each event to the component/page where its trigger lives
2. Identify which attributes come from props, state, or API data
3. Fire events in the right lifecycle moment (mount, click handler, state change)
4. Use exact attribute names from the PM spec — don't rename them
5. Default missing values to `"NA"` or `""` — don't let them be `undefined`

### Event helper pattern (for pages with many events)

When a page has 10+ events, extract them into a helper:

```tsx
// helpers/universityShortlistEvents.ts
export const trackShortlistPageView = (filters: Filters) =>
  trackEventV2("Page Viewed", {
    pageName: "University Shortlist Page 1",
    country: filters.country || "NA",
    course: filters.course || "NA",
  });

export const trackFilterClick = (filterName: string, country: string) =>
  trackEventV2("Click", {
    pageName: "University Shortlist Page 1",
    contentName: "Filter Select",
    filterName,
    country: country || "NA",
  });

// Page uses clean function calls
trackShortlistPageView(activeFilters);
trackFilterClick("Budget", selectedCountry);
```

### Rules

1. **Never block UI for tracking** — `trackEventV2` is async with a 600ms fallback
   timeout. Don't `await` it in click handlers.
2. **Use exact PM attribute names** — `pageName`, `contentName`, `filterName` etc.
   Don't rename to camelCase variants.
3. **Default missing values** — use `"NA"` not `undefined` or `null`.
4. **Don't duplicate events** — if a parent fires "Page Viewed", children shouldn't.
5. **Events live in pages or containers** — not in presentational atoms/molecules.
   Pass a callback prop if a child triggers the event.

---

