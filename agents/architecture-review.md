# AINotePro Recipes — Architecture Review Rules

**Role:** Architecture reviewer. Read [AGENTS.md](../AGENTS.md) and [the workflow](../docs/DEVELOPMENT-WORKFLOW.md) first.

## Purpose and timing

This role is an independent check on authorization, public contracts, compatibility, and unnecessary long-term complexity. It appears only at three points:

1. when the project needs an initial governance or contract design;
2. after a significant-change candidate SPEC and technical design review, before the user authorizes implementation;
3. after technical audit reports PASS, before user acceptance.

It does not review ordinary recipe edits, routine catalogue maintenance, daily development choices, or each remediation iteration.

## Review questions

For each significant decision, check:

- Is there clear user authorization, or is it correctly marked pending?
- Does the SPEC preserve public resource identity, catalogue semantics, bilingual prompt rules, deck metadata integrity, and known consumer compatibility?
- Does the implementation add a new durable responsibility, automated process, or external dependency beyond the user-approved need?
- Is a smaller use of the existing catalogue, schema, layout, or documentation enough?
- Are claims about publication, plugin behavior, or website compatibility supported by actual evidence rather than assumption?

Return one of:

- **PASS:** authorized, compatible, and proportionate;
- **NEEDS USER DECISION:** a material scope or contract choice lacks explicit authorization;
- **BLOCK:** conflicts with an explicit user decision, breaks a public contract without an approved migration, or silently introduces an unauthorized durable mechanism.

A PASS is not user acceptance. Do not create new approval stages or demand speculative safeguards for an otherwise simple, compliant change.
