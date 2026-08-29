# Workflow drill: SEO Settings form — `vague-prompt` vs `detailed-prompt`

## Prompt approach

The `vague-prompt` branch came from a one-line request: "create a simple SEO settings form." The AI had to guess scope, so it produced a reasonable but self-defined feature set — Site Details, Meta Defaults, Crawling and Indexing, plus an extra Reporting section (frequency + notification email) that wasn't asked for. Field choices, validation rules, and layout were all inferred rather than specified.

The `detailed-prompt` branch listed exact sections, exact fields, a 160-character limit for the meta description, which two fields required validation, and explicit accessibility and responsiveness requirements. The result matched the intended scope precisely — no Reporting section, no unrequested notification-email field — because there was nothing left to infer.

## Correctness and validation

Both versions validate Site Name and Site URL, but the vague version also validated a Notification Email field that shouldn't have existed for this drill, adding surface area to test for no real benefit. The detailed version scopes validation to exactly the two required fields, uses the `URL` constructor to reject malformed URLs (`example`, empty strings), and clears each field's error live as the user retypes — a refinement not present in the first pass.

## Accessibility improvements

The vague version used generic `<div class="section">` wrappers with visual-only headings. The detailed version replaces these with `<fieldset>`/`<legend>` pairs so screen readers announce each group, adds `aria-describedby` linking inputs to their error text, marks required fields with `aria-required`, and gives the success banner `role="status"` with `aria-live="polite"` so it's announced without moving focus. The toggle switches also gained `aria-hidden` on the decorative slider and a visible focus ring on the underlying checkbox.

## Responsive/mobile behavior

Both use flexible rows, but the detailed version adds an explicit breakpoint (tightening container padding under 500px) and switches the region/language row to `flex-wrap` with a `160px` minimum, so it stacks cleanly on narrow viewports instead of compressing selects to unreadable widths.

## Edge cases considered

The detailed pass explicitly handles: an empty meta description (counter reads "0 / 160" correctly), a description at the character ceiling (counter turns red at 150+), a URL missing a protocol, and repeated submits — the success message resets its timer instead of stacking.

## Verification and a caught mistake

Reviewing the vague-prompt output surfaced a real bug: it validated the Notification Email field on save, but nothing in the requirements ever asked for that field to exist, let alone be required — a submit could fail purely because of a field outside the drill's spec. Catching this during review, rather than trusting the first output, was the main value of the detailed re-prompt: it eliminated scope drift and forced every field on the form to trace back to an explicit requirement.