# Project memory

## Product intent & audience

- Single-file learning management dashboard ("CodeCraftHub: Your Learning Management Platform") for CRUD-managing courses via a backend REST API.
- Consumers: learners/admins using the dashboard in a browser against a local dev backend (`http://localhost:5000/api/courses`).

## Brand personality & voice

- Professional, clean, tool-like tone; UI copy is friendly and user-facing (e.g., "Couldn't load courses", "Adding…", "Saving…").

## Visual design & UX direction

- Purple/amber theme: `#8B5CF6` primary, `#F59E0B` success, `#EF4444` delete/danger.
- Add Course form at top; course list below. Table on desktop, card layout on mobile (responsive).
- Edit via pre-filled modal; delete via confirmation prompt; inline field validation with friendly messages.
- Loading states: spinner for list fetch, disabled buttons with "Adding…"/"Saving…" labels for mutations.
- Toast-style success/error messages for all operations; error panel with "Try Again" button when API is unreachable.
- Status shown as color-coded badges; dates formatted for display (target_date as YYYY-MM-DD input, created_at as formatted date).
- Constraints: no frameworks, no CSS libraries, no database — one self-contained HTML file, vanilla JS.

## Decisions, constraints & rationale

- API contract fixed: GET / POST `/api/courses`, PUT/DELETE `/api/courses/{id}`; POST sends name, description, target_date, status; PUT sends partial fields.
- Course fields: id and created_at are read-only (backend-generated); name, description, target_date, status required; status limited to "Not Started", "In Progress", "Completed".
- Required-field validation runs client-side before submission; all API calls handle loading and error states.
- No persistence in the frontend itself — backend is the sole data store (no database used by the app).

## Open questions & assumptions

- Assumes backend is running and CORS allows requests from the preview origin; live API behavior unverified.
- API key/auth not configured yet; if required later, keep credentials out of the client file and use secure storage — ask about authentication requirements before adding any.
- Backend response shape (e.g., wrapped vs. raw arrays, error payload format) not confirmed; error handling is generic.