# TF-002 — Explain fence selection in prose

Status: completed
Completed: 2026-12-21
Owner: omp
Dependencies: [TF-001](../completed/TF-001-lifecycle-table.md)

## Outcome and scope

Replace the instruction table with a narrative explanation.

## Acceptance criteria

- [x] Explain all five choices and their limits without a table or list.

## Approach

Use examples to contrast privilege and identity boundaries.

## Handoff

Leave the checklist and chapter inclusion unchanged.

## Verification

Rendered the instruction section with `asciidoctor-pdf` in the Nix shell and checked `pdftotext -layout` output. All five instructions appeared in prose. The main guide still excludes this chapter.
