# CLAUDE.md — SEO Settings frontend project

Project rules for AI-assisted work on this codebase. Stack: HTML, CSS, and vanilla JavaScript only — no frameworks, no build step, no external libraries. These rules were learned from reviewing the `vague-prompt` vs `detailed-prompt` workflow drill and apply to any future changes Claude makes here.

## 1. Form scope must match the written spec exactly

Do not add fields, sections, or buttons that weren't explicitly requested (e.g. a Reporting section, a notification-email field, extra toggles). Every input on the form must trace back to a line in the requirements.

**Test:** for any new feature request, list the requested fields before writing code, then diff the rendered form's `<input>`/`<select>`/`<textarea>` IDs against that list. Any extra ID fails review.

## 2. Only required fields are validated, and validation must reject real invalid input

Site Name and Site URL are required; no other field blocks submission unless a future spec explicitly says so. URL validation must use the `URL` constructor (or equivalent parsing) — not just a non-empty check — and must accept only `http:`/`https:` protocols.

**Test:** submitting with Site Name empty, or Site URL set to `""`, `"example"`, or `"ftp://example.com"`, must show an inline error and block submission. Submitting with Site Name filled and Site URL `"https://example.com"` must succeed with zero other required fields.

## 3. Every form control has a programmatically associated label

No control may rely on placeholder text or visual proximity alone. Every `<input>`, `<select>`, and `<textarea>` needs a `<label for="...">`, and every field group needs a `<fieldset>`/`<legend>` pair, not a styled `<div>`.

**Test:** for every form control in the page, `document.querySelector('label[for="' + id + '"]')` must return a match. Toggle switches must have their checkbox reachable by keyboard (Tab) with a visible focus indicator.

## 4. Status and error messages must be announced without stealing focus

The save-success message uses `role="status"` with `aria-live="polite"`. Field errors are linked to their input via `aria-describedby`. Neither may use `alert()`, `role="alert"` for non-error confirmations, or move keyboard focus away from the form on success.

**Test:** after a successful save, `document.activeElement` must remain the Save button (or wherever the user last interacted) — not `<body>` and not the status element.

## 5. Layout must not break below 500px width or between 500–768px

Multi-column rows (e.g. Target Region / Target Language) must wrap via `flex-wrap` rather than shrinking inputs below a usable width. No horizontal scrollbar may appear on the page at any viewport from 320px to 1280px.

**Test:** resize the viewport to 320px, 500px, 768px, and 1280px; at each width, confirm no element overflows its container and every input remains at least readable/tappable (roughly 44px touch target height).

## 6. The character counter must stay numerically correct at every boundary

The meta description counter must read `0 / 160` on empty input, update on every keystroke (not just on blur), and visually flag (e.g. color change) at 150+ characters. The `maxlength` attribute must match the stated limit exactly — changing the limit in one place without the other fails review.

**Test:** paste a 160-character string — counter reads `160 / 160`, input is not truncated below what the spec allows. Attempt to type a 161st character — it must be blocked by `maxlength`.