# Project memory

## Product intent & audience

- "CodeCraftHub" — a learning management dashboard for managing courses via a backend REST API.
- Delivered as a **single standalone `index.html`** (embedded CSS + vanilla JS), deliberately replacing the default Vite/React entry — no frameworks, no UI libraries, no database.
- Backend API (assumed running locally, not part of the frontend deliverable): `http://localhost:5000/api/courses`
  - `GET /api/courses`, `POST /api/courses`, `PUT /api/courses/{id}` (partial updates), `DELETE /api/courses/{id}`
- Course fields: `id` and `created_at` (read-only); user-editable: `name`, `description`, `target_date` (YYYY-MM-DD), `status` ("Not Started" | "In Progress" | "Completed").

## Brand personality & voice

- Professional, clean, learning-platform feel; product name "CodeCraftHub: Your Learning Management Platform" used as the header.
- User-facing messaging is friendly and actionable (e.g., toast telling users to check the backend if unreachable).

## Visual design & UX direction

- Purple/amber palette: `#8B5CF6` primary, `#F59E0B` success, `#EF4444` delete; purple gradient header banner.
- Layout: Add Course form at top, course table below; status shown as colored pills; Edit opens a modal pre-filled with course values; Remove asks for confirmation.
- Feedback patterns: spinners for all async operations (full-screen for delete, button spinner for save, table spinner for load); toast notifications (top-right) for success/error; inline red validation messages for missing/invalid form fields.
- Responsive: table scrolls horizontally on small screens; form stacks to a single column on mobile.
- Accessibility-adjacent habits: visible validation errors, confirmation before destructive actions.

## Decisions, constraints & rationale

- Vanilla JS + basic CSS chosen per explicit requirement (overriding the project's default React/Tailwind stack); one self-contained HTML file.
- All API calls handle loading and error states; required-field validation happens client-side before submission.
- Backend must allow CORS from the app's origin; connection failures surface as "Could not reach the server" toasts.
- No authentication in the current API contract; no secrets should ever be stored in memory.

## Open questions & assumptions

- Assumed backend is already running at localhost:5000 with the documented endpoints and field contract; its CORS configuration is unverified.
- Unknown: desired behavior for concurrent edits, pagination for large course lists, and whether statuses may expand beyond the three defined values.
- Unresolved: whether the app should eventually migrate to the project's React stack or remain a standalone file long-term.