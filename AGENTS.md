# Repository instructions

These instructions apply to all work in this repository.

## Before changing anything

- Read the relevant source files and nearby project documentation before editing.
- Check the current repository state and preserve unrelated user changes.
- For hardware work, inspect the affected KiCad sheets, symbols, footprints, board, and datasheets as relevant. Do not treat a schematic as proof of electrical safety.

## On completing a requested change

- Update every document affected by the change so it describes the current design. Check at least `README.md`, relevant files under `docs/`, and this changelog when their content is affected.
- Add a concise entry to `docs/changelog.md` for meaningful project changes. Do not edit documents just to create activity when the change does not affect their content.
- Verify the result with checks suited to the change (for example, inspect the edited KiCad file, run available project validation, or review a rendered schematic). Do not add or run tests unless requested.
- Report what changed and what verification was actually performed. Call something `confirmed working` only when a check or direct observation supports that claim; distinguish unverified behavior and open design decisions.
- For safety-related hardware, record unresolved assumptions and ratings in `docs/safety.md`; do not invent ratings, compliance, or test results.

## Project conventions

- Prefer `snake_case` for new project identifiers where tool/vendor conventions allow it.
- Keep hardware changes consistent across schematic, PCB, libraries, datasheets, and documentation where applicable.
- Preserve KiCad references and generated naming when renaming would break project links.
- Keep user-facing and project documentation direct, specific, and current.
