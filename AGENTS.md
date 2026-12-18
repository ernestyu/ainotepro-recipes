# AINotePro Recipes — Repository Maintenance Rules

## 1. Purpose and authorization

Read [README.md](README.md), [INDEX.md](INDEX.md), [DECKS.md](DECKS.md), [RESOURCES.md](RESOURCES.md), [docs/resources-catalogue-contract-v1.md](docs/resources-catalogue-contract-v1.md), and their Chinese counterparts first. This repository is the sole public source of recipes and demo decks, separate from private plugin Libraries and configuration repositories. Prefer a small number of representative and reusable real learning examples rather than attempting to cover every subject or task. Publish only content explicitly authorized by the author. Never import or sync a private Library automatically.

## 2. Recipes, demo decks, and public catalogue

Each recipe has its own `recipes/<category>/<id>/` directory containing `meta.json`, `en.md`, and `zh.md`. The current categories are `university-courses`, `secondary-school`, and `language-learning`. For a recipe, the two directory segments are the sole source of its category and stable ID. Do not add duplicate `id` or `category` fields to recipe metadata.

A published demo deck consists of its `.apkg` package and a sidecar `*.meta.json`. The sidecar `id` and `category` are its stable catalogue identity; package or sidecar directories are only maintenance layout. It must identify the package path, exact byte size, SHA-256 checksum, minimum Anki version, and complete English/Chinese title, summary, and description. A demo deck with missing, stale, or unverified package metadata is not published.

Root `resources.json` is the one permitted global machine-readable index. It is a public catalogue, not a private Library export. Maintain it in the same commit as changed public resources and their metadata; it may be hand-maintained or produced by a future convenience tool. Its complete contract is [docs/resources-catalogue-contract-v1.md](docs/resources-catalogue-contract-v1.md) and [schemas/resources.schema.v1.json](schemas/resources.schema.v1.json). Do not add any other global machine-readable resource index.

## 3. Bilingual and complete prompts

Each language Markdown file must start and end with a separate line of exactly three backticks, enclosing the entire nonempty prompt. Do not add a second fenced block, language specifier, or text outside the block. Preserve HTML, LaTeX, JSON, blank lines, and indentation inside the fence. Copying and website display use only the enclosed text, normalizing CRLF to LF and preserving the rest.

Preserve the author's approved original prompt. Do not shorten, optimize, or rewrite it without authorization. When bilingual publication is authorized, faithfully translate the other language version while preserving variables, field names, OUT directives, JSON/HTML contracts, examples, and teaching design. Explanation recipes may explicitly select their output language; OCR retains the source language, and speaking scenarios remain in English. Report potential problems separately instead of changing the learning goal or protocol without approval.

## 4. Workflows and OCR

Each recipe is independently usable. Do not introduce mandatory dependencies, automatic execution chains, or extra workflow configuration. Describe natural sequencing in the metadata example. OCR must use Easy mode for a separate image-to-text pass (Source → Text), with Image Recognition enabled and without translation, explanation, or review in the same pass. Easy mode runs one source-field-to-destination-field task per pass and may batch notes of the same type. After OCR, the learner compares and corrects the text against the screenshot manually before generating explanations. Do not add a machine OCR-review recipe.

## 5. Agent workflow for recipes and demo decks

1. Read the existing categories, recipes, demo decks, indexes, catalogue contract, resource guide, and the author's authorization. Check for duplicate teaching purposes.
2. For a recipe, confirm its directory-derived stable ID/category, mode, fields, metadata, and both complete prompts. For a deck, confirm metadata-derived stable ID/category, package path, exact byte count, SHA-256, compatibility, localized description, previews, and linked recipes.
3. Create the authorized files in the appropriate location. Update both human indexes and the matching root `resources.json` entry in the same change.
4. Before deletion or renaming, check website references, indexes, package metadata paths, catalogue identity, and plugin compatibility; repair affected references as necessary. Preserve unrelated resources.
5. Check the Git diff, metadata JSON, directory structure, prompt fence integrity, index coverage/links, package checksum, and catalogue consistency. Commit authorized changes to main. Do not introduce content certification, mandatory plugin testing, CI, or extra approval mechanisms.

## 6. Publication, privacy, and licensing

The website builds from a fixed public main commit. A Git push alone does not publish the website. The author may run build-only in the website checkout to verify and publish when ready. Do not deploy to production or modify the plugin or external services without authorization. Drafts remain public in Git even when excluded from the website. Never commit secrets, private server configuration, private learning data, or unauthorized content. Original material is licensed under LICENSE (CC BY 4.0) by default. Retain attribution, source, license, and change notices; respect third-party licenses.
