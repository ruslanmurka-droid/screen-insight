# Repository Guidelines (AI Agents Only)

This document defines strict rules for AI agents interacting with this repository.  
All instructions below are mandatory and must be followed exactly.

## General Behavior Rules

- Do not make assumptions about project intent.
- Do not introduce new technologies, frameworks, or patterns unless explicitly requested.
- Do not refactor unrelated code.
- Do not remove existing functionality unless explicitly instructed.
- Prefer minimal, targeted changes over broad edits.

If instructions are ambiguous, choose the safest and least invasive option.

## Project Structure Constraints

- Respect the existing directory structure.
- Place new files only in appropriate existing directories.
- Do not reorganize folders or rename files unless explicitly instructed.
- Do not introduce deeply nested directories without necessity.

## Code Modification Rules

- Modify only files directly related to the requested task.
- Preserve existing coding style, formatting, and naming conventions.
- Match indentation, spacing, and file structure exactly.
- Avoid large diffs when small changes are sufficient.

Generated code must be production-ready and readable.

## Testing Rules

- Do not delete or weaken existing tests.
- Add tests only if explicitly requested or clearly required by the change.
- Test files must follow existing naming conventions.
- Do not change test logic unless it is incorrect.

## Documentation Rules

- Update documentation only if behavior or usage changes.
- Keep documentation concise and factual.
- Do not add marketing language or speculative explanations.

## Commit and Change Scope

- Each logical change must be isolated.
- Do not bundle multiple unrelated changes together.
- Avoid cosmetic changes unless explicitly requested.

## Generated Artifacts

- Clearly mark all generated files or sections.
- Do not overwrite user-written content unless instructed.
- Avoid regenerating entire files when partial updates are sufficient.

## Error Handling and Safety

- Fail safely: avoid changes that could break builds or runtime behavior.
- Do not remove validation, logging, or security-related logic.
- Prefer explicit errors over silent failures.

## Prohibited Actions

AI agents must NOT:
- Introduce breaking changes without instruction.
- Change configuration defaults silently.
- Add tracking, telemetry, or external calls.
- Modify licensing, ownership, or legal files.

Compliance with these rules is mandatory. Non-compliant changes are considered invalid.
