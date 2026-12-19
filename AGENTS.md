# AINotePro Recipes — Agent Roles and Shared Boundaries

This file routes work to the right role and defines project-wide authorization limits. Role-specific rules are in `agents/`. The workflow for significant changes is [docs/DEVELOPMENT-WORKFLOW.md](docs/DEVELOPMENT-WORKFLOW.md).

## Roles

| User-specified role | Primary rules | Responsibility |
| --- | --- | --- |
| Design and technical audit | [agents/design-audit.md](agents/design-audit.md) | Check the current repository, propose a minimal design and draft SPEC, and independently audit implementation and evidence. |
| Architecture reviewer | [agents/architecture-review.md](agents/architecture-review.md) | Independently check authorization, scope, compatibility, and unnecessary complexity at the defined gates. |
| Development | [agents/development.md](agents/development.md) | Implement only an authorized change, run proportionate checks, and commit the result. |
| User | Not delegated | Sole product owner, scope approver, implementation authorizer, and final acceptor. |

Read the current role file first. Read this file and the workflow for a significant change. Read the resource catalogue contract, schema, and affected files before changing published resources. An agent may not gain another role's authority merely by reading its rules.

## What requires the full workflow

A significant change is one that changes a public contract, public resource identity, or an external consumer's interpretation. It includes changes to:

- `resources.json`, its schema, or the catalogue contract;
- recipe or deck identity/category rules, public path/layout, renames, removals, or compatibility;
- website ingestion, plugin integration, deck packaging, checksum/metadata semantics, or publication mechanism;
- an automated validation, workflow, service, or a new long-lived repository convention.

A new or revised author-approved recipe, a bilingual translation, a normal demo-deck addition that follows the existing contract, or a matching index/catalogue update is routine maintenance. It does not require a SPEC or architecture review. It still requires the checks in the resource-maintenance section below.

## Website boundary

The AINotePro website is a display-only consumer of this public repository. Recipes, translations, demo decks, resource metadata, indexes, and `resources.json` are created and maintained here, never in the website repository. The website may read a fixed public commit and render its selected language or resource metadata; it must not create, rewrite, translate, synchronize, package, or publish a recipe or demo deck on this repository's behalf. Website code changes belong to the website project and require separately scoped authorization.

## Shared authorization and safety boundaries

1. User decisions override agent proposals, Issues, checkboxes, SPEC status words, audit conclusions, and old documents. An Issue or a SPEC written by an agent never authorizes implementation.
2. For a significant change, implementation starts only after: a draft SPEC, independent design/technical audit, architecture review, and the user's explicit implementation authorization. The user may approve a smaller stated scope; do not infer approval for adjacent work.
3. Use the smallest compatible change. Do not introduce a database, service, account system, CI gate, external API, automated publishing chain, or mandatory quality-certification process unless the user explicitly approves it.
4. A technical-audit PASS and an architecture-review PASS are evidence, not final acceptance. Do not call a change accepted until the user accepts it.
5. Keep one active work branch per significant Issue. Draft SPEC, authorized implementation, audit remediation, and final documentation remain on that branch. Record the relevant fixed commit SHA in handover/audit reports. Do not create competing design and implementation branches for the same Issue.
6. Do not publish the website, modify the Anki add-on, change GitHub repository settings, upload private learning material, or alter external services without separate user authorization.
7. Do not claim checks passed unless they were actually run. Distinguish repository facts, inference, unverified compatibility, and user acceptance.

## Resource-maintenance checks

For every authorized resource change, preserve the published contract: bilingual recipe prompts, approved prompt content, resource identity, index links, catalogue entries, deck metadata, package size and SHA-256 where applicable. Before renaming or deleting, check the catalogue, human indexes, website references, and compatibility implications. Keep private libraries, credentials, personal learning data, and unapproved material out of the repository.

Original material is licensed under [LICENSE](LICENSE). Respect third-party licenses and attribution.

## Active project documents

- [Resource catalogue contract](docs/resources-catalogue-contract-v1.md)
- [Resource schema](schemas/resources.schema.v1.json)
- [Development workflow](docs/DEVELOPMENT-WORKFLOW.md)
- Role rules: [design and technical audit](agents/design-audit.md), [architecture review](agents/architecture-review.md), [development](agents/development.md)
