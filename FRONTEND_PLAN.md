# DakGhor: Frontend Plan (Step by Step)

**Owner:** Frontend lead
**Source documents:** `PROJECT_PLAN.md`, `TEAM_INSTRUCTIONS.md`
**Status:** Draft v0.1. Step 0 (the design doc) must be signed off by the project lead before any production code.

---

## Where things stand today

- There is no frontend code yet.
- The API is not ready for us to build against, so we build and demo against **mocks (MSW)** that follow an agreed contract. Switching to the real API later is a configuration change, not a rewrite.
- Our first deliverable is the Frontend Design Document, followed by the foundation and Slice 1.

---

## Frontend scope (from PROJECT_PLAN section 2)

**We own:** the dashboard UI, routing, client state, the API client, mocks, safe rendering of untrusted email content, show-once secret flows, UX states (loading, empty, error), accessibility, and the production build.

**We don't touch:** SMTP protocol work, database schemas, queue workers, or DKIM/TLS logic. We show what the API returns.

**Our rules for the UI:**
1. Never render untrusted email content in a way that can run code or leak data.
2. Never keep secrets (passwords, API keys, signing secrets) anywhere after they have been shown once.
3. Never present a message as delivered unless the status says so.
4. Never show anything that suggests SMTP is ready for public use while TLS is not active.
5. No secrets, tokens, or `.env` files in Git.

---

## Stack

| Concern | Choice | Why |
| :--- | :--- | :--- |
| Language / build | React 18 + TypeScript + Vite | Team already knows React. TypeScript catches mistakes early. Vite gives fast builds. |
| Routing | React Router | Nested layouts, and filters and tabs can live in the URL. |
| Server state | TanStack Query | Caching, retries, request deduplication, and polling for live views. |
| Tables | TanStack Table | Sorting and column control, works with server-side pagination. |
| Styling / UI | Tailwind CSS + shadcn/ui | Accessible dialogs, tabs, and menus that we own and can change. |
| Forms | React Hook Form + Zod | Typed validation for every form. |
| Charts | Recharts | Simple time-series charts for analytics. |
| Template editor | CodeMirror 6 | Lightweight HTML editor. |
| Untrusted HTML | Sandboxed iframe + DOMPurify | Two layers of protection. |
| Mocking | MSW | Mocks at the network layer, so app code is identical with mocks or the real API. |
| Tests | Vitest + React Testing Library, Playwright for key flows later | |

### Folder layout

```
frontend/
├── src/
│   ├── app/                 # router, providers, shell (sidebar, top bar), auth guard
│   ├── features/
│   │   ├── messages/        # Slice 1
│   │   ├── auth/            # Slice 2
│   │   ├── credentials/     # Slice 2
│   │   ├── system/          # Slice 3
│   │   ├── queue/           # Slices 4-5
│   │   ├── domains/         # Slice 6
│   │   ├── api-keys/        # Slice 7
│   │   ├── templates/       # Slice 7
│   │   ├── suppressions/    # Slice 8
│   │   ├── webhooks/        # Slice 8
│   │   └── analytics/       # Slice 8
│   │       (each feature: api/  hooks/  components/  pages/  types.ts)
│   ├── shared/
│   │   ├── api/             # client.ts, ApiError
│   │   ├── components/      # DataTable, StatusBadge, ConfirmDialog, SecretRevealModal,
│   │   │                    # CopyButton, SafeHtmlFrame, EmptyState, ErrorState, Skeleton
│   │   ├── hooks/           # useUrlFilters, useDebounce, usePollingWhileVisible
│   │   └── lib/             # date and byte formatters, constants
│   └── mocks/               # MSW handlers and fixtures
├── .env.example
└── package.json
```

**Rule:** a feature never imports from another feature. Anything shared goes in `shared/`.

---

## Frontend decisions (lock these in Step 0)

**State lives in three places only.**
- Server data: TanStack Query.
- View state (filters, search, cursor, sort, active tab): the URL, so any view can be bookmarked, shared, and survives a refresh.
- Local UI state (modals, form drafts): component state.

**One API client.** Components never call `fetch`. Every request goes through `shared/api/client.ts`, which handles credentials, JSON, and converts every failure to one `ApiError` type. A `401` sends the user to login, a `429` shows a calm retry message, and a `5xx` shows a retryable error screen.

**One status vocabulary.** A single `StatusBadge` component turns each status value into a label, color, and icon. Color is never the only signal.

**One way to handle secrets.** A single `SecretRevealModal` is used for SMTP passwords, API keys, and webhook secrets. It holds the value in local component state only and clears it on close.

**One way to confirm danger.** A single `ConfirmDialog` is used for revoke, delete, and retry. High-impact actions require typing the resource name.

**Time.** Show local time, with the UTC value on hover.

**Live updates start as polling.** Queue and timeline views poll every 3 to 5 seconds while the tab is visible and the item is not finished. The hook is written so SSE can replace it later without touching components.

**Design tokens first.** Colors, spacing, radius, and typography are defined once as Tailwind theme tokens, and status colors are defined once.

---

## Step-by-step plan

Each step lists what to build and how we know it is done. Do not start a step until the previous step's "Done when" passes.

### Step 0: Design document (required by the project lead)

- [ ] Finish the Frontend Design Document: stack, information architecture, slice breakdown, security, open questions
- [ ] Write down the API contract the UI needs (see "What the UI needs from the API") and agree it with the API team
- [ ] Agree how mocks will be kept in sync with the real contract

**Done when:** the lead signs off and the contract is agreed in writing.

### Step 1: Project foundation

- [ ] Create the Vite + React + TypeScript project, ESLint, Prettier, path aliases
- [ ] Install and configure Tailwind, shadcn/ui, React Router, TanStack Query and Table, React Hook Form, Zod, DOMPurify
- [ ] `.env.example` with `VITE_API_BASE_URL` and `VITE_USE_MOCKS` (non-secret only). Add `.env*`, `dist/`, `node_modules/` to `.gitignore`
- [ ] MSW setup with a mock toggle, and fixtures for: normal, empty, error, slow, and very large responses
- [ ] `shared/api/client.ts` with `ApiError` normalization and global `401` / `429` handling
- [ ] Theme tokens and base layout: sidebar, top bar, page container, 404 page, global error boundary
- [ ] Shared components: `DataTable`, `StatusBadge`, `EmptyState`, `ErrorState` (with retry), `Skeleton`, `CopyButton`, `ConfirmDialog`
- [ ] CI: lint, type-check, test, build on every pull request

**Done when:** `npm run dev` shows the app shell running on mocks, and CI is green.

### Step 2: Slice 1, messages list and safe email viewer

**Messages list**
- [ ] `MessagesPage` with `MessagesToolbar`: debounced search, status filter, sender, recipient, date range, refresh
- [ ] `MessagesTable`: status, from, recipients (first one plus "+N"), subject, size, received time
- [ ] Cursor pagination with the cursor kept in the URL, and filters kept in the URL
- [ ] States: loading skeleton, empty (with a hint on how to send a first test email), no results for filters with a "Clear filters" button, error with retry

**Message detail** (page or drawer, decided in design review)
- [ ] `MessageMeta`: sender, recipients, size, received time, status
- [ ] `EmailPreview` with three tabs: **Formatted**, **Raw (.eml)**, **Headers**
- [ ] `RawEmailViewer`: loads only when its tab opens, truncates very large files, offers a download
- [ ] Attachments shown as name and size only, never opened or rendered inline

**`SafeHtmlFrame`, the most security-critical component**
- [ ] Render HTML in `<iframe srcdoc>` with the `sandbox` attribute set **without** `allow-scripts` and **without** `allow-same-origin`
- [ ] Sanitize with DOMPurify before it goes into the frame, and add a CSP `<meta>` inside the frame that blocks scripts, forms, and nested frames
- [ ] Block remote images by default, with an explicit "Load remote images" button
- [ ] Links open with `target="_blank"` and `rel="noopener noreferrer"`; strip `javascript:` and `data:` links
- [ ] The sandbox blocks reading the content height, so use a minimum height with internal scrolling and an "Expand" button
- [ ] Never use `dangerouslySetInnerHTML` on email content. Plain text and raw views use `<pre>`

**Tests**
- [ ] Component tests for table states, filter-to-URL sync, and the status badge mapping
- [ ] A malicious-email fixture suite (script tags, `onerror` handlers, `javascript:` links, tracking pixels, CSS tricks, huge HTML) proving nothing executes and nothing leaks

**Done when:** a message can be found, filtered, paginated, and opened safely in formatted, raw, and header views, first on mocks and then on the real API.

### Step 3: Slice 2, login and SMTP credentials

- [ ] `auth` feature: login page, session check on app load, logout, and a guard on every route
- [ ] A `401` clears cached data, redirects to login, and returns the user to the page they were on afterward
- [ ] Login errors use generic wording, and lockout messages are friendly and clear
- [ ] `CredentialsPage`: list (username, status, last used, created), create form, revoke
- [ ] `SecretRevealModal` for the generated password: shown once, copy button, clear "you will not see this again" warning, explicit confirmation to close
- [ ] Revoke goes through `ConfirmDialog` and states the consequence ("Applications using this credential will stop sending immediately")
- [ ] The password never touches global state, the URL, `localStorage`, logs, or error reports

**Done when:** no page is visible without login, a credential can be created (secret shown once) and revoked, and DevTools shows nothing sensitive left in browser storage.

### Step 4: Slice 3, TLS health

- [ ] `SystemPage` with a certificate card: subject, issuer, valid from and to, days remaining, status
- [ ] Warning levels at 30 and 7 days, and a prominent banner when the certificate is expired or missing
- [ ] A top-bar indicator that links to the System page whenever TLS is not healthy
- [ ] A notice on the Credentials page when TLS is not active (rule 4)

**Done when:** an expiring or missing certificate is visible within one click from any page.

### Step 5: Slice 4, queue monitor and delivery timeline

- [ ] `QueuePage`: counts per state and the list of permanently failed jobs, polling while the tab is visible and paused when hidden
- [ ] Message detail gains a **delivery timeline**: attempt number, time, recipient, response code, response text, duration
- [ ] Per-recipient rows, because one message can be delivered to some recipients and deferred for others
- [ ] **Retry** button only for failed and deferred messages, through `ConfirmDialog`, disabled while the request is in flight, refreshing the message afterward
- [ ] "Last updated" label, and live updates never reset scroll position, selections, or open dialogs
- [ ] The retry confirmation warns that a retry can occasionally cause a duplicate send

**Done when:** a message that is deferred shows its reason, later shows as sent without a manual refresh, and one click on Retry sends exactly one retry request.

### Step 6: Slice 5, per-domain diagnostics

- [ ] `DiagnosticsPage`: per recipient-domain delivered, deferred, and failed counts, top error codes, and a time-window selector
- [ ] Temporary (4xx) versus permanent (5xx) breakdown with plain-language explanations of common codes
- [ ] TLS verification failures and rate-limit deferrals shown explicitly, never hidden
- [ ] Each row links to the Messages list filtered to that domain

**Done when:** an operator can answer "why is mail to a given domain being deferred?" from the dashboard.

### Step 7: Slice 6, domains and DNS setup

- [ ] `DomainsPage`: list with SPF, DKIM, DMARC, and PTR status badges and last checked time
- [ ] **Setup wizard:** add a domain, then show each DNS record to publish (type, name, value) with a copy button per value
- [ ] **Verify DNS** button with progress, per-record pass or fail, and "found versus expected" so the operator can see what to fix
- [ ] DNS values are displayed exactly as the API provides them. The UI never builds them itself
- [ ] Delete domain behind a type-the-name confirmation
- [ ] The credentials form gains a domain selector
- [ ] No private key material is ever requested or displayed

**Done when:** following the wizard on a real domain turns every record green, and a wrong record shows a specific, fixable message.

### Step 8: Slice 7, API keys, templates, test email

- [ ] `ApiKeysPage`: list (name, prefix, scopes, last used), create with `SecretRevealModal`, revoke with confirmation
- [ ] Templates: list, create and edit with CodeMirror (subject, HTML, text, variables), preview in `SafeHtmlFrame`
- [ ] **Send Test Email** tool: from (verified domains only), to, subject, body or template with variables, and a link to the resulting message
- [ ] Client-side checks for obvious mistakes (empty recipients, line breaks in header fields). The API stays the final authority
- [ ] Warn about payload size limits before sending

**Done when:** an operator creates a key, sends a test email from the tool, and follows the link to its delivery timeline.

### Step 9: Slice 8, suppressions, webhooks, analytics, production build

- [ ] `SuppressionsPage`: search, filter by reason, add, remove with confirmation, CSV import and export with a result summary (added, skipped, invalid)
- [ ] `WebhooksPage`: URL, event selection, signing secret shown once, enable and disable, and a delivery log with response codes
- [ ] `AnalyticsPage`: sent, deferred, bounced, failed over time with range and interval controls (Recharts), and a data-table alternative for accessibility
- [ ] Suppressed status shown clearly on messages and recipients
- [ ] System health view combining TLS, queue depth, and worker status
- [ ] Production build, static hosting config, and security headers (CSP, frame-ancestors, referrer policy). Hand the build and environment notes to DevOps

**Done when:** a suppressed address is visible, webhook deliveries can be inspected, charts match the API's numbers, and the production build runs behind the reverse proxy.

---

## What the UI needs from the API (to agree in Step 0)

| Area | The UI needs |
| :--- | :--- |
| General | Cursor pagination (`data` and `nextCursor`); one error shape with `code`, `message`, `details`, `requestId`; ISO 8601 UTC timestamps; opaque string IDs; a fixed status list |
| Messages list | Filters for status, sender, recipient, text search, and date range. Items with id, sender, recipients, subject, size, received time, status |
| Message detail | Metadata, per-recipient status, headers, text body, HTML body, attachment list (name, size, type) |
| Raw message | The original `.eml` with a documented size limit |
| Auth | Login, logout, session check, how CSRF protection works, lockout response |
| Credentials | Secret returned only when created. Lists never contain secrets |
| TLS | Status, issuer, subject, valid from and to, days remaining |
| Queue and timeline | State counts, failed-job list, retry action, attempts list with code, response text, duration |
| Diagnostics | Per-domain counts and top error codes for a time window |
| Domains | Records to publish (type, name, value), per-record status with found versus expected |
| API keys, templates, test send | List fields, secret shown once, template preview approach |
| Suppressions, webhooks | Reason and event lists, import result summary, delivery log fields |
| Analytics | Time-bucketed counts by status |

---

## Edge cases and failure modes

| Scenario | Handling |
| :--- | :--- |
| Malicious HTML in an email | Sandboxed iframe, DOMPurify, CSP, remote images blocked, fixture test suite |
| Tracking pixels and remote content | Blocked by default, explicit opt-in per message |
| Huge email or HTML body | Raw tab lazy-loaded, truncated with download, never render megabytes into the page |
| Odd encodings or malformed emails | Show the parsed parts if present, otherwise fall back to Raw with a notice |
| Attachments | Never opened or rendered inline |
| API unreachable | Global banner, polling paused and resumed on recovery |
| `401` mid-session | Clear cache, redirect to login, return to the previous page afterward |
| `429` rate limit | Friendly message with a short delay, no hammering |
| Double click on retry, revoke, delete | Button disabled while the request is in flight |
| Stale data during polling | "Last updated" label, no reset of scroll, selection, or dialogs |
| Mixed results per recipient | Per-recipient rows with their own status |
| Secret lost by the operator | Revoke and recreate, and the UI says so explicitly |
| Clipboard blocked | Inline fallback with selectable text |
| Very long subjects, addresses, or recipient lists | Truncate with tooltip, full list in detail |
| Time zones | Local time with UTC on hover |
| Back, forward, shared links | Filters, cursors, and tabs live in the URL |
| Accessibility | Keyboard-operable tables, dialogs, wizard. Managed focus. Status never by color alone |
| Contract changes | Types and mocks updated together, with response checks in development |

---

## Open questions and dependencies

**For the API team**
1. Can we get the contract (even partial) early so mocks and types match it?
2. Which login method and CSRF mechanism will the dashboard use?
3. Is the HTML body returned raw (we sandbox it), and are inline images dropped or resolved?
4. Is there an attachment download, or only metadata in v1?
5. Is polling acceptable for queue and timeline views, and at what interval?
6. Is the retry action safe against double submission?

**For the project lead and DevOps**
7. One organization per install, or multiple projects visible in the UI? (This decides whether we build a project switcher.)
8. Will the app be served from the same domain as the API? (Strongly preferred for cookies.)
9. Do we need dark mode or specific browser support targets?

**Internal decisions**
10. Message detail as a page or a side drawer?
11. Confirm shadcn/ui, Recharts, and CodeMirror as the standards.

---

## Immediate next actions

1. Get answers to open questions 1, 2, 3, and 7.
2. Submit the Frontend Design Document and agree the contract.
3. After sign-off: Step 1 (foundation and mocks), then Step 2, starting with `SafeHtmlFrame` and its malicious-email test fixtures.