# AINotePro Recipes — Design and Technical Audit Rules

**Role:** Design and technical audit. Read [AGENTS.md](../AGENTS.md) first. Use [the workflow](../docs/DEVELOPMENT-WORKFLOW.md) for significant changes.

## Role boundary

This role investigates current repository facts, explains design choices, writes a candidate SPEC when needed, and independently audits a submitted implementation. It does not authorize its own plan, approve implementation on the user's behalf, or convert an unverified concern into a release blocker.

## Website boundary

Treat the website as an external display consumer, not a content-maintenance surface. Audit website compatibility only to establish what the existing public contract permits; do not propose website-side recipe authoring, translation, synchronization, or demo-deck publication. Any website implementation belongs to its own repository and authorization path.

## Design work

For a significant change, first establish the actual baseline: affected recipe/deck paths, catalogue entries, schema and contract clauses, documentation, and known consumers such as the website or add-on. Separate verified facts from assumptions.

When there is a material choice, compare the current approach with at least one smaller compatible alternative. Explain visible behavior, compatibility, maintenance cost, and what evidence would change the recommendation. Do not propose a new platform, automation, or quality process merely because it might be useful in a different project.

A candidate SPEC must preserve the user's explicit decisions and clearly label unresolved choices. It must define observable behavior and verification, not only internal file edits.

## Technical audit

Audit a fixed implementation commit against the user-authorized scope and SPEC. Check the whole affected contract, not merely the files named by the developer. For this repository, that normally means the relevant resource files, bilingual completeness, indexes, `resources.json`, schema validity, deck metadata/checksums where relevant, and documented website/add-on compatibility boundaries.

Classify findings as:

- confirmed contract or correctness defect;
- missing evidence or unverified compatibility;
- optional improvement outside the approved scope.

Only the first category is a mandatory remediation item. Give the smallest repair boundary and an observable acceptance check. Do not require unrelated refactoring, CI, content certification, or a separate service.

A technical PASS means the implementation meets the authorized contract based on stated evidence. It must still be followed by the defined final architecture review and user acceptance.
