# AINotePro Recipes — Maintenance Rules

This is a public resource repository, not a software project or a website. Read [README.md](README.md) before changing files.

## Scope

- Keep official recipes in `recipes/<id>/library.json`, with stable lowercase hyphen-separated IDs. Use the AINotePro add-on's native Library export; do not extend or replace its protocol.
- Store only necessary public companion files beside the recipe. Keep the website catalog and case/article content on the website side. Do not create a second catalog, duplicate recipes, mirror third-party resources, or add services, CI, sync jobs, release machinery or a separate versioning system without explicit user authorization.
- Git preserves history. Keep published paths stable. The owner approves official content and material changes; routine file organization does not need a separate approval workflow.

## Before publishing or changing a recipe

- Check the actual add-on version and its native parser and import behavior. Use a genuine nonempty export; do not invent schema fields or publish placeholders as usable recipes.
- Keep both source file and native serialized Library at or below 900,000 bytes (conservative website distribution policy, not a claim about the native Load limit).
- Verify anonymous GitHub Load using the actual public repository/branch/path and test the task on a small isolated Anki sample. Verify local Import separately if it is to be advertised as tested. Record actual add-on version, date, verification methods, result, relevant model/service and prerequisites. Do not claim tests that were not run.
- Inspect all content, including prompt and preview text, for credentials, private endpoints or other sensitive material, personal data and third-party rights. Only publish material authorized for public distribution. Never commit private consultation data, real user collections, secrets or unreviewed examples.
- State required Note Type and exact fields, model/provider capabilities, audio service and other prerequisites as applicable. A Library import does not automatically install those resources.
- Supply the website maintainer with the reviewed commit and file blob SHA, actual repository/branch/path, date, tested add-on version, methods, result and review notes. Verify that the distributed branch file matches the reviewed blob before official website publication. If the file changes, review the new version before renewing the website's published record; never silently retain an outdated review claim. The website owns its own catalog and release checks.

## Licensing and changes

Original recipes, prompts, learning materials and documentation are CC BY 4.0 under [LICENSE](LICENSE), unless explicitly stated otherwise. Respect third-party licenses and attribution; do not include third-party content without permission. Separate code, if ever needed, requires an explicit applicable license.

Do not change the plugin or website repository, repository settings, external services or real user data as part of recipe maintenance without the corresponding authorization. Report the actual changed paths, commit, test evidence and remaining unverified items. Do not manufacture test evidence. No extra governance documents or automation are required for normal recipe additions.
