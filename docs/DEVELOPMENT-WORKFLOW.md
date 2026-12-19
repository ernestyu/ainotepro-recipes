# AINotePro Recipes — Development Workflow

**Purpose:** This is a governance workflow for significant repository changes. It is not a content-quality rubric and does not turn ordinary recipe maintenance into a multi-stage project.

## Website boundary

This repository is the only source of public recipe and demo-deck content. The website is a read-only display consumer: it reads a fixed public repository commit and renders the available content. It is not an authoring, translation, synchronization, or deck-publication channel. Do not solve a repository-content request by changing website files, and do not solve a website-display request by altering resource content unless the user separately authorizes that content change.

## 1. Change classification

Before work begins, classify the request.

- **Routine maintenance:** author-approved additions or edits to recipes, bilingual files, demo decks that already follow the contract, indexes, catalogue entries, checksums, or explanatory documentation. The development role may make the change using the existing contract and then run proportionate checks.
- **Significant change:** a change to a public contract, resource identity/path semantics, schema, catalogue interpretation, website or plugin integration, deck packaging contract, publication mechanism, automated validation, or another durable cross-resource convention. Use the lifecycle below.

If uncertain, treat the change as significant until the user or design-and-audit role has explained why the existing contract fully covers it.

## 2. Evidence and documents

The repository contract is defined by the current source, [resources.json](../resources.json), [the schema](../schemas/resources.schema.v1.json), and [the catalogue contract](resources-catalogue-contract-v1.md). The source code and published files are evidence of current behavior; an old proposal is not.

For each significant change, create one dated, topic-specific file under `docs/` named `YYYY-MM-DD-HHMM-<topic>-SPEC.md`. Its header must state one of:

- `DRAFT / NOT AUTHORIZED`
- `APPROVED / AUTHORIZED`
- `IN DEVELOPMENT`
- `PENDING IMPLEMENTATION AUDIT`
- `ACCEPTED`
- `TERMINATED`

Only the user’s explicit decision may justify `APPROVED / AUTHORIZED` or `ACCEPTED`. Status labels do not themselves grant permission.

A significant SPEC must identify the fixed baseline commit, user-approved goal, non-goals, affected contracts and consumers, observable before/after behavior, compatibility and migration implications, verification, and unresolved user decisions. Keep it short when the scope is small.

## 3. Significant-change lifecycle

1. **Clarify and inspect.** The design-and-audit role checks the fixed repository state and identifies what contract or consumer would change.
2. **Draft.** It prepares the candidate SPEC and, where there is a real choice, explains the smallest practical alternatives and recommendation.
3. **Independent design and architecture checks.** Technical audit checks evidence and internal consistency. The architecture reviewer checks that the candidate stays within user decisions and avoids unnecessary durable mechanisms. Neither check authorizes implementation.
4. **User authorization.** The user explicitly approves the exact implementation scope. The SPEC becomes `APPROVED / AUTHORIZED`.
5. **Development.** Development performs the smallest authorized implementation and runs checks proportionate to the changed contract. It records the fixed implementation commit and moves the SPEC to `PENDING IMPLEMENTATION AUDIT`.
6. **Independent technical audit.** The audit checks the implementation commit, affected resource files, evidence, and tests. Findings must separate confirmed contract defects from suggestions and unverified concerns. Once the authorized contract is met, it may report `TECHNICAL PASS / PENDING ARCHITECTURE REVIEW`.
7. **Development-complete architecture review.** The architecture reviewer performs one final scope and complexity check against the user authorization, SPEC, and audited commit. It does not reopen ordinary implementation choices.
8. **User acceptance.** The user decides whether to accept. The accepted SPEC may be marked `ACCEPTED` and retained as a historical record; a terminated one is marked `TERMINATED`.

## 4. Branches, audit scope, and reporting

One significant Issue uses one active work branch. Start from the latest verified complete baseline. The same branch carries the candidate SPEC, implementation, testing, remediation, and documentation. Do not use a second implementation branch just because design is complete.

Audit reports name the fixed baseline and implementation commit, actual checks performed, remaining limitations, and only actionable findings. A reviewer should not demand a new architecture for routine resource edits or add a new approval layer merely because a theoretical improvement exists.

## 5. Routine-maintenance handoff

For routine maintenance, record the authorization source, changed resources, affected catalogue/index entries, checks run, and commit. Verify the specific contract pieces affected by the change. Do not create a SPEC, Issue, architecture review, or artificial acceptance ceremony.
