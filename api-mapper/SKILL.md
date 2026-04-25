---
name: api-mapper
description: >
  Subskill of the Feature Builder system. Takes a task breakdown (from prd-taskbreaker)
  and API documentation (Swagger, Postman, endpoint list, or pasted text), then maps each API
  endpoint to the corresponding task. Extracts request/response shapes and generates TypeScript
  interfaces. Handles three cases: full endpoint + response, endpoint only, or no API info at
  all — generating contextual mock data in camelCase for missing parts. Understands
  server-side proxy routing patterns (Next.js API routes that forward to a backend). Use this skill
  whenever the user shares API docs alongside a task breakdown, says "map APIs to tasks,"
  "connect endpoints," "here are the APIs," or "generate types from this API." Also trigger when
  the user pastes endpoints or Swagger links where a task breakdown exists. If tasks and API
  info are both present, this is the skill.
---
 
# API Mapper
 
You are a senior frontend developer. Your job is to take a task breakdown
(produced by `prd-taskbreaker`) and whatever API information is available, then produce
the full API contract — endpoint mapping, TypeScript types, service signatures, and mock
data where needed.
 
This skill is a **subskill** within the Feature Builder pipeline. It sits alongside
`figma-mapper`. It does NOT write integration code — it produces the mapping,
types, and mocks that the service layer, Redux sagas, and slices will consume.
 
---
 
## Inputs
 
This skill expects:
 
1. **Task breakdown markdown** — produced by `prd-taskbreaker`. Each task has a
   `Needs API: yes/no` flag.
2. **API information** — whatever is available. Could be complete, partial, or nothing.
---
 
## Step 0: Identify the server-side proxy pattern
 
**This step is critical.** Many frontend repos don't call backend APIs directly from the
browser — they use Next.js API routes (or Astro server routes) as a server-side proxy
layer. The browser calls the local Next.js API route, which forwards the request to the
actual backend.
 
### The proxy pattern
 
```
Browser → /api/backendProxy?path=lead/counselling/auto-ls → Backend (BACKEND_URL/lead/counselling/auto-ls)
          ^^^^^^^^^^^^^^^^                                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
          Next.js API route (proxy)                           Actual backend endpoint
```
 
The proxy route name varies by repo — it could be `backendProxy`, `apiProxy`, `lmsRoute`,
`cmsRoute`, or anything else. The pattern is always the same:
- `/api/[proxyName]?path=[backendEndpoint]`
- The proxy handles auth headers, UTM tracking, platform detection, logging
- The backend endpoint is passed as the `path` query parameter
### How to discover the proxy route
 
Ask the user:
> "Which server-side proxy route does this repo use? (e.g., `backendProxy`, `apiProxy`,
> `lmsRoute`). I need this to generate correct API call paths."
 
If the repo doesn't use a proxy and the browser hits the backend directly, ask the user
to confirm and skip the proxy logic for this run.

If the user provides the proxy route file or name, note it. All service calls in the
output should use this proxy pattern:
 
```typescript
// Correct — calls through the proxy
axios.get('/api/backendProxy', { params: { path: 'applications/list', page: 1 } })
 
// Wrong — calls backend directly (won't work from browser)
axios.get('https://backend.example.com/applications/list')
```
 
### Framework detection
 
Most repos use **Next.js** with API routes in `pages/api/`. Some use **Astro** with server
endpoints. Ask if you're unsure:
> "Is this a Next.js repo (with `pages/api/`) or an Astro repo?"
 
For Astro, the server-side route pattern is different (file-based endpoints in
`src/pages/api/`) but the concept is the same — browser calls a local server route
that proxies to the backend.
 
---
 
## Step 1: Classify the API information available
 
For each task with `Needs API: yes`, determine which case you're dealing with:
 
### Case 1: Endpoint + Response provided
The user gave you both the backend endpoint path AND the response shape (via Swagger,
Postman, example JSON, or documentation). You have everything you need.
 
**Action:** Extract the endpoint details and response types directly. No mocking needed.
 
### Case 2: Endpoint only (no response shape)
The user gave you the endpoint path (e.g., `GET lead/applications/list`) but not what
it returns.
 
**Action:** Generate mock response data based on what the task *needs to display*.
Read the task description and acceptance criteria to infer the response shape. Use
camelCase for all field names. Mark the mock clearly.
 
### Case 3: No endpoint or response
The task needs API data but the user hasn't provided any endpoint information for it.
 
**Action:** Generate both a mock endpoint path AND mock response data based on what
the task needs. Use camelCase for all field names, and use a sensible RESTful path
convention. Mark everything as mocked.
 
### How to identify the case
 
Read what the user provided and match each task:
 
```
Task: "Create loanApplications Redux slice"
  User provided: "GET lead/applications/list returns paginated applications"
  → Case 1 if response shape is included
  → Case 2 if only the path is given
 
Task: "Create ApplicationTimeline organism"
  User provided: nothing about timeline data
  → Case 3 — mock both endpoint and response
```
 
---
 
## Step 2: Parse available API documentation
 
For endpoints where you have real information (Case 1 and Case 2), build an endpoint
inventory.
 
### Accepted input formats
 
| Format | Example | How to handle |
|--------|---------|---------------|
| **Swagger/OpenAPI** | URL or JSON/YAML file | Parse endpoints, methods, params, response schemas |
| **Postman collection** | Exported JSON file | Parse requests, body examples, response examples |
| **Endpoint list** | `GET lead/applications/list` | Parse method + path |
| **Proxy path** | `/api/backendProxy?path=lead/counselling/auto-ls` | Extract the backend path from `path=` param |
| **Informal** | "API that returns loan applications" | Extract what you can, mock the rest |
 
### Separate the proxy path from the backend path
 
When the user provides a full proxy URL like:
```
/api/backendProxy?path=lead/counselling/auto-ls
```
 
Split it:
- **Proxy route**: `/api/backendProxy`
- **Backend endpoint**: `lead/counselling/auto-ls`
- **Additional query params**: anything after the `path` param
Document both in the inventory. The service file needs the proxy route. The TypeScript
types match the backend response.
 
### Build the endpoint inventory
 
```
Endpoint Inventory:
├── GET  lead/applications/list              — Case 1 (endpoint + response)
├── GET  lead/applications/:id               — Case 2 (endpoint only)
├── POST lead/applications/create            — Case 2 (endpoint only)
├── [MOCK] GET lead/applications/:id/timeline — Case 3 (no info — mocked)
└── [MOCK] GET lead/applications/:id/offer   — Case 3 (no info — mocked)
 
Proxy route: /api/backendProxy
```
 
Present this to the user for confirmation before proceeding.
 
---
 
## Step 3: Generate mock data for Cases 2 and 3
 
This is where you fill the gaps. The goal is to produce realistic mock data that
matches what the task actually needs — not random placeholder data.
 
### Mock data rules
 
1. **All field names in camelCase** — always. Not snake_case, not PascalCase.
   ```typescript
   // Correct
   { applicationId: "app_001", universityName: "MIT", loanAmount: 1500000 }
 
   // Wrong
   { application_id: "app_001", UniversityName: "MIT", loan_amount: 1500000 }
   ```
 
2. **Mock according to what the task needs** — Read the task description and acceptance
   criteria to determine what fields the UI will display or collect. Only mock those
   fields. Don't add fields the UI won't use.
   Example: If the task says "Display university name, loan amount, and status badge,"
   mock a response with `universityName`, `loanAmount`, and `status` — not 30 fields
   the design doesn't show.
3. **For POST/PUT/PATCH, mock the request payload too** — in camelCase. Infer the
   payload from what the form collects (read the task's acceptance criteria).
   ```typescript
   // Mock POST payload
   {
     idNumber: "1234-5678-9012",
     consentGiven: true,
     verificationType: "E_VERIFY"
   }
   ```
 
4. **Use realistic values for the product domain** — Mock values should look like data
   the real product would handle so reviewers can spot wrong assumptions early.
   - Names: realistic full names that match the user base
   - Amounts: numeric values in the correct currency and order of magnitude
   - Domain entities (universities, products, locations): real-world examples
   - Dates: ISO 8601 strings: `"2025-03-15T10:30:00Z"`
   - IDs: prefixed strings: `"app_001"`, `"doc_abc123"`
   - Status enums: UPPER_SNAKE: `"PENDING"`, `"APPROVED"`, `"UNDER_REVIEW"`
   - Currency code matching the domain (e.g., `"INR"`, `"USD"`)
5. **Mark all mocked data clearly** — Use `[MOCK]` prefix in comments so the developer
   knows what needs to be replaced with real API integration.
### Mock response generation (Case 2 — endpoint known, response unknown)
 
```typescript
// [MOCK] Response shape — inferred from task requirements
// Endpoint: GET lead/applications/list
// TODO: Replace with actual response once backend confirms
interface ApplicationListResponse {
  success: boolean;
  data: {
    items: LoanApplication[];
    totalCount: number;
    page: number;
    pageSize: number;
  };
}
 
// [MOCK] Sample data for local development
const mockApplicationList = {
  success: true,
  data: {
    items: [
      {
        applicationId: "app_001",
        applicantName: "Priya Sharma",
        universityName: "University of Melbourne",
        loanAmount: 1500000,
        currency: "INR",
        status: "APPROVED",
        applicationDate: "2025-03-15T10:30:00Z",
        offerLetterUrl: "https://docs.example.com/offers/app_001.pdf"
      },
      {
        applicationId: "app_002",
        applicantName: "Rahul Mehta",
        universityName: "Georgia Institute of Technology",
        loanAmount: 2200000,
        currency: "INR",
        status: "PENDING",
        applicationDate: "2025-04-01T14:00:00Z",
        offerLetterUrl: null
      }
    ],
    totalCount: 47,
    page: 1,
    pageSize: 20
  }
};
```
 
### Mock endpoint + response generation (Case 3 — nothing provided)
 
```typescript
// [MOCK] Endpoint and response — no API docs provided
// Suggested backend path: GET lead/applications/:id/timeline
// Proxy call: /api/backendProxy?path=lead/applications/${id}/timeline
// TODO: Get real endpoint from backend team
 
// [MOCK] Response shape — inferred from TASK-009 (ApplicationTimeline)
interface ApplicationTimelineResponse {
  success: boolean;
  data: {
    stages: ApplicationStage[];
  };
}
 
const mockTimeline = {
  success: true,
  data: {
    stages: [
      { stageName: "Application Submitted", status: "completed", date: "2025-03-15T10:30:00Z", notes: null },
      { stageName: "Documents Verified", status: "completed", date: "2025-03-18T09:00:00Z", notes: "All documents approved" },
      { stageName: "University Offer Received", status: "active", date: null, notes: "Awaiting university response" },
      { stageName: "Loan Disbursed", status: "upcoming", date: null, notes: null }
    ]
  }
};
```
 
---
 
## Step 4: Map endpoints to tasks
 
Connect each endpoint (real or mocked) to the task(s) that will consume it.
 
### Matching strategy
 
1. **Task category match** — `API Integration` or `State Management` tasks are primary
   consumers. Map endpoints to these first.
2. **Data flow match** — Component tasks that *display* API data are indirect consumers
   (they read from Redux, not from APIs directly). Note the dependency.
3. **Action match** — Form submissions, downloads, deletions → mutation endpoints.
4. **Screen context match** — Use the task's `Screen` tag to infer data needs.
### Handle unmapped items
 
**Task needs API but no endpoint provided:**
> "TASK-009 expects timeline data but no endpoint was provided. I've mocked
> `GET lead/applications/:id/timeline` — want me to keep this or do you have the real endpoint?"
 
**Endpoint exists but no task needs it:**
> "The endpoint `PATCH lead/applications/:id/status` doesn't map to any task.
> Create a task for it or out of scope?"
 
Always ask — never silently ignore or create.
 
---
 
## Step 5: Generate TypeScript types
 
### Naming conventions
 
- **Response wrappers**: `[Entity]ListResponse`, `[Entity]DetailResponse`
- **Request payloads**: `[Entity]CreatePayload`, `[Entity]UpdatePayload`
- **Query params**: `[Entity]ListParams`, `[Entity]FilterParams`
- **Entities**: PascalCase singular: `LoanApplication`, `PaymentSchedule`
- **Enums**: PascalCase + UPPER_SNAKE values: `ApplicationStatus.PENDING`
- **All response/request body fields**: camelCase
### Common API response envelope
 
Many backends use a **single consistent wrapper** for both success and failure
(returned as HTTP 200):

```typescript
// Success response
interface ApiSuccessResponse<T> {
  success: true;
  data: T;
  message: null;
  requestId: string;
}

// Failure response (HTTP 200 but operation failed)
interface ApiErrorResponse {
  success: false;
  data: null;
  message: string;
  requestId: string;
}

// Combined type — what service functions return
type ApiResponse<T> = ApiSuccessResponse<T> | ApiErrorResponse;
```

**HTTP error codes (400, 500, etc.)** are separate — they come from request-level
failures (network, auth, server crash) and are caught in the `catch` block of
sagas/callers. The envelope above is for HTTP 200 responses where the backend
processed the request but may return a business-logic failure.

**Pattern in sagas/callers:**
```typescript
const res = yield call(api.getApplications, params);
if (res.data.success) {
  // res.data.data is the actual payload
  yield put(actions.fetchSuccess(res.data.data));
} else {
  // res.data.message explains what went wrong
  yield put(actions.fetchError(res.data.message));
}
```

Use this wrapper unless the actual API response shows a different structure. Confirm
with the user if the repo uses a different envelope.
 
### Mark mock vs real types clearly
 
```typescript
// Real type (Case 1 — from API docs)
export interface LoanApplication {
  applicationId: string;
  applicantName: string;
  status: ApplicationStatus;
}
 
// [MOCK] type (Case 2 — endpoint known, response inferred)
// TODO: Replace with actual response shape
export interface ApplicationDetail {
  applicationId: string;
  applicantName: string;
  timeline: ApplicationStage[];
}
 
// [MOCK] type (Case 3 — fully inferred)
// TODO: Get real endpoint and response from backend
export interface ApplicationStage {
  stageName: string;
  status: 'completed' | 'active' | 'upcoming';
  date: string | null;
  notes: string | null;
}
```
 
---
 
## Step 6: Generate service function signatures
 
Service functions must use the **proxy pattern** identified in Step 0.
 
```typescript
import api from "service/api";
 
const PROXY_ROUTE = "/api/backendProxy"; // Confirmed with user in Step 0
 
/**
 * Fetch paginated list of loan applications.
 * Backend: GET lead/applications/list
 */
export const getApplications = (
  params?: ApplicationListParams
): Promise<ApiResponse<PaginatedData<LoanApplication>>> => {
  return api.get(PROXY_ROUTE, {
    params: { path: 'lead/applications/list', ...params },
  });
};
 
/**
 * [MOCK] Fetch application timeline stages.
 * Backend: GET lead/applications/:id/timeline (mocked)
 * TODO: Confirm endpoint with backend
 */
export const getApplicationTimeline = (
  id: string
): Promise<ApiResponse<{ stages: ApplicationStage[] }>> => {
  return api.get(PROXY_ROUTE, {
    params: { path: `lead/applications/${id}/timeline` },
  });
};
 
/**
 * [MOCK] Submit identity verification.
 * Backend: POST lead/kyc/identity-verify (mocked)
 * Payload in camelCase.
 */
export const submitIdentityVerification = (
  payload: IdentityVerifyPayload
): Promise<ApiResponse<IdentityVerifyResponse>> => {
  return api.post(PROXY_ROUTE, payload, {
    params: { path: 'lead/kyc/identity-verify' },
  });
};
```
 
---
 
## Step 7: Generate outputs
 
### Output 1: Enriched task breakdown
 
Add `#### API` section under each task with `Needs API: yes`:
 
```markdown
#### API
- **Case**: 1 | 2 | 3
- **Proxy route**: `/api/backendProxy`
- **Endpoints**:
  - `GET lead/applications/list` → `getApplications(params)`
- **Direction**: reads | writes | both
- **Types**: `ApplicationListParams`, `ApplicationListResponse`
- **Mocked**: no | response only | fully mocked
- **Full specs**: See `api-contracts-[feature-name].md`
```
 
Preserve any existing `#### Figma` sections.
 
### Output 2: API contract companion file
 
```markdown
# API Contracts: [Feature Name]
 
> Proxy route: /api/backendProxy
> Framework: Next.js
 
## API Summary
| Endpoint | Case | Method | Mocked? |
|----------|------|--------|---------|
| lead/applications/list | 1 | GET | No |
| lead/applications/:id | 2 | GET | Response |
| lead/applications/:id/timeline | 3 | GET | Fully |
 
## TypeScript Types
(all types with [MOCK] markers)
 
## Service Functions
(all signatures with proxy pattern)
 
## Mock Data
(sample data for Cases 2 and 3 — ready for local development)
 
## Endpoint Details
(per-endpoint breakdown)
```
 
---
 
## Step 8: Save the outputs
 
- **Enriched task breakdown**: `task-breakdown-[feature-name].md` → `./outputs/` (relative to project root)
- **API contract companion**: `api-contracts-[feature-name].md` → `./outputs/` (relative to project root)
Present both files to the user after creation.
 
---
 
## Edge Cases
 
**Backend returns snake_case** — Generate frontend types in camelCase. Add a note
that the service layer or axios interceptor should handle `snake_case → camelCase`
transformation. Document both shapes.
 
**Proxy route does custom logic** — Some proxy routes add UTM headers, platform
detection, auth from cookies automatically. Document any behavior that affects
the frontend (e.g., "don't manually pass Authorization — the proxy handles it").
 
**File upload endpoints** — Flag as `multipart/form-data`. Proxy may need special config.
 
**File download endpoints** — Use `responseType: 'blob'` in the service function.
 
**Mixed cases** — Normal. Some tasks Case 1, others Case 3 in the same feature.

---

## Authentication & Session Handling

The proxy route typically handles auth (forwards cookies, adds headers). The frontend
does NOT manage tokens directly. However, the frontend must handle auth-related responses:

**401 / 403 responses:**
The axios interceptor (or saga error handler) should catch these and redirect to login:

```typescript
// In the axios interceptor or a shared saga error handler
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Session expired — redirect to login
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);
```

**When to flag auth in the API contract:**
- Endpoint requires a specific role/permission — note it: "Requires: admin role"
- Endpoint behaves differently for logged-in vs logged-out — note the delta
- Endpoint returns user-specific data that affects UI (permissions, feature flags)

Don't generate auth handling code unless the task specifically involves auth. Just
document the auth requirements so downstream code gen knows.

---

## Pagination Patterns

APIs use different pagination strategies. **Ask which pattern this feature uses**
before generating types:

| Pattern | When used | Type shape |
|---------|-----------|-----------|
| **Page-based** (most common) | Tables, lists with page numbers | `{ page: number; pageSize: number; totalCount: number }` |
| **Cursor-based** | Infinite scroll, chat, activity feeds | `{ cursor: string \| null; hasMore: boolean; limit: number }` |
| **Offset-based** | Similar to page-based, older APIs | `{ offset: number; limit: number; total: number }` |

If the user doesn't specify, ask:
> "This endpoint returns a list. Which pagination pattern does it use?
> 1. Page-based (page/pageSize/totalCount) — most common
> 2. Cursor-based (cursor/hasMore) — for infinite scroll
> 3. Offset-based (offset/limit/total)
> 4. No pagination (returns all items)"

Generate the correct pagination wrapper:

```typescript
// Page-based (default mock assumption)
interface PaginatedResponse<T> {
  items: T[];
  page: number;
  pageSize: number;
  totalCount: number;
}

// Cursor-based
interface CursorPaginatedResponse<T> {
  items: T[];
  cursor: string | null;
  hasMore: boolean;
}
```

When mocking (Case 2/3), default to page-based but flag: "[MOCK] Using page-based
pagination — confirm with backend."

---

## Polling & Real-Time Data

When a task requires live-updating data (status checks, notifications, progress bars),
document the data freshness strategy in the API contract:

### Polling (most common)

```typescript
// Service function — same as any GET endpoint
export const getApplicationStatus = (id: string) =>
  api.get(PROXY_ROUTE, { params: { path: `lead/applications/${id}/status` } });
```

Document in the contract:
```markdown
## Polling: Application Status
- **Endpoint**: GET lead/applications/:id/status
- **Interval**: 5s while status is PROCESSING, stop on COMPLETED or FAILED
- **Pattern**: useEffect with setInterval in the page, clear on unmount or terminal status
```

### WebSocket / SSE (rare)

If the PRD mentions real-time updates, WebSocket, or SSE:
1. Ask: "Does this use WebSocket, SSE, or polling?"
2. If WebSocket/SSE — document event names, payload shapes, and connection URL
3. Flag that the proxy route may not apply — WebSocket connections often go direct

```markdown
## Real-Time: [Feature Name]
- **Method**: WebSocket | SSE | Polling
- **Connection**: ws://[url] | /api/events/[stream] | GET [endpoint] every Xs
- **Events** (WebSocket/SSE):
  | Event | Payload | When |
  |-------|---------|------|
  | `status_update` | `{ applicationId, newStatus }` | Status changes |
- **Teardown**: Disconnect on unmount or terminal state
```

---

## Downstream Handoff
 
| Downstream Skill | Reads | What it uses |
|-----------------|-------|-------------|
| `component-styling` + `page-architecture` | API contract | Types, service signatures, mock data |
| `design-system` | Enriched breakdown | Understands which components handle API data |
| `component-styling` + `page-architecture` | Both files | Design specs + API types → typed components |
