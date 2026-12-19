# AINotePro Recipes — Development Rules

**Role:** Development. Read [AGENTS.md](../AGENTS.md), then the relevant contract and affected resources. For a significant change, also read the active SPEC and [the workflow](../docs/DEVELOPMENT-WORKFLOW.md).

## Authorization and scope

Implement routine maintenance only when the author has explicitly authorized the resource change. Implement a significant change only after the user has explicitly authorized its audited and architecture-reviewed SPEC.

Work within the approved contract. If implementation reveals an unresolved public behavior, migration, compatibility, or consumer change, stop that part and report it. You may choose ordinary file organization, validation steps, and small local implementation details without escalating them.

Do not introduce an automated publication flow, CI gate, external service, database, new private-data path, or plugin/website behavior change unless it is explicitly authorized.

## Website boundary

Do not create, edit, translate, or package recipes or demo decks in the website repository. This repository remains the sole content source. If a change requires website code to read a new contract, stop after documenting the required consumer change and obtain separately scoped authorization in the website project; do not make that website change as part of this repository task.

## Resource work

Preserve approved prompts, bilingual files, stable identity, published paths, and the existing catalogue contract. When adding or changing a deck, verify the package path, byte count, SHA-256, compatibility declaration, bilingual metadata, previews, and linked resources as applicable. Update the relevant human indexes and `resources.json` in the same change.

Before a rename or deletion, check every affected catalogue/index reference and declared website or add-on consumer boundary. Do not remove unrelated user changes.

## Verification and handoff

Run proportionate checks: syntax/schema checks, prompt-fence checks, link/path checks, catalogue consistency, checksum verification, and any targeted parser/build test affected by the change. Do not claim a check was run if it was not. Do not use or introduce GitHub Actions as a substitute for local verification without separate user authorization.

Commit authorized changes with a clear message. Report the branch, fixed commit, files changed, commands/tests actually run, results, limitations, and whether the work remains pending independent audit or user acceptance.
