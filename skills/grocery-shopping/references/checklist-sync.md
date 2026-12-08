# Optional checklist updates

Use this workflow only when the user requests changes to a specified checklist. A basket-building request alone does not authorize note edits. The destination can be a supported notes service or a writable file; no notes account is required for shopping-only use.

## Establish the source and destination

1. Use the destination supplied or explicitly selected by the user. Confirm its visible title or file content before editing. If several plausible destinations remain, ask which one to use; do not search unrelated private notes.
2. Read the current checklist immediately before changes. Preserve existing checks, including checks added after an earlier pasted version.
3. Use the basket or receipt the user identifies as final. A newer designated basket replaces earlier assistant selections. If no source is supplied and the request refers to the current basket, inspect that basket.
4. Deduplicate copied product-name repetitions only when they clearly represent one product line with one quantity. Preserve separate genuine lines and their counts or weights.
5. Keep the evidence type explicit: a basket supports “present in the basket,” an order confirmation supports “ordered,” and a receipt supports only what that receipt establishes. Do not infer delivery from an order or purchase from a basket.

## Build and apply a mapping

Track each entry as `entry -> product evidence -> quantity allocated -> current check state -> intended state`. Match product meaning and usable quantity, respecting different forms, other-store annotations, and the user's constraints.

- Combine suitable product quantities to satisfy an entry, but never allocate the same quantity twice to distinct requirements.
- Check only fully covered, currently unchecked entries. Leave partial or ambiguous matches unchanged and report the shortfall or question.
- Treat an explicit either/or entry as one requirement. Keep distinct entries distinct unless the user confirms a duplicate.
- Preserve wording, categories, order, formatting, quantities, sharing settings, and unmatched states. Do not rebuild the note or reset its checks.
- Treat a required item without a checkbox as outstanding for shopping, but retain its formatting during a tick-only edit. Report its coverage without inserting a checkbox or changing its text.
- Prefer an explicit checked-state operation over a toggle when the supported interface offers one. Never toggle an already checked entry.
- After a timeout or uncertain edit, re-read the current state before retrying. Correct only a clearly identified change made by this run.
- Tally matched entries separately from newly checked and already checked entries.

For files, make the smallest targeted changes and inspect the resulting content or diff. For notes services, verify the resulting checked states and the supported save/sync indicator. Do not report a live edit when only a proposed checklist was produced in chat.

## iCloud Notes browser guidance

- Use the user's chosen iCloud note. The public entry point is https://www.icloud.com/notes/ ; this skill contains no preselected note or account.
- Use the host's available browser instructions and supported controls. Reuse an authorized active session only as permitted by the host. If sign-in is required, use its documented manual handoff flow and resume after the user returns.
- Inspect the current page and frame structure. Prefer accessible checkbox controls with observed labels and states.
- If a screenshot shows the checklist while the exposed editor looks empty, the note may be rendered on a canvas. Use supported screenshot and coordinate controls. Do not read private application stores, hidden state, or undocumented endpoints to recover the note.
- Read each target label and check state from a fresh screenshot. Click the checkbox circle, not the text or toolbar. Do not save coordinates in the skill or reuse them across sessions.
- Expect checked entries to move. Inspect immediately after the first check. Batch only a small group whose positions remain demonstrably stable; otherwise inspect after each click. Bottom-to-top order may reduce movement but does not guarantee it.
- Verify each intended change and nearby unmatched entries after every group. Scroll only after verification, then inspect the newly visible section before selecting coordinates.
- If a click has no visible effect or may have hit another row, inspect first. Never retry a toggle blindly.
- After the final change, wait for the interface's observed saved status, such as `Saved` in the current locale. Do not reload unsaved changes. If saving cannot be verified, report that limitation.
- Follow the host's required deliverable marking, handoff, and activity-completion steps when available. Do not assume another agent has a particular browser API.

## Report the result

Link the edited destination when available, state the number newly checked, distinguish already checked entries if relevant, and report the observed save status. Identify remaining shortages or ambiguities when useful. Say whether updates were based on a basket, an order, or a receipt, without implying a later transaction stage.
