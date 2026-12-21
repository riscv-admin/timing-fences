# TF-001 — Clarify timing fence selection

Status: completed
Completed: 2026-12-21
Owner: omp
Dependencies: none

## Outcome and scope

Help guide readers choose an instruction from the transition they need to protect.

## Acceptance criteria

- [x] Each of the five instructions has a distinct use case and retains its limits.
- [x] The table renders with labeled columns.

## Approach

Put the transition first and separate the instruction from its conditions.

## Handoff

Keep the lifecycle checklist unchanged.

## Verification

`make build-no-container` passed in the Nix shell. The chapter include is commented out, so the guide build excludes this section. Rendered the selection section separately with `asciidoctor-pdf` and the guide theme; `pdftotext -layout` showed three headers and all five rows on one page.
