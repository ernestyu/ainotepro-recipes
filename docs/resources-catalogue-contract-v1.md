# Public Resource Catalogue Contract v1

**Status:** fixed prerequisite contract for the future AINotePro Resource feature.  
**Applies to:** the generated root `resources.json`, its source material, and its generator/validator.  
**Machine-readable schema:** [`schemas/resources.schema.v1.json`](../schemas/resources.schema.v1.json).

This document is the normative source contract. The schema defines the JSON shape; the rules below define relationships, source derivation, normalisation, and publication checks that JSON Schema alone cannot express. A generator must reject a catalogue or source tree that violates either document.

## 1. Stable public interface

The only plugin-facing repository file is root `resources.json`. It is generated, committed with its source changes, and never edited by hand. The plugin must read that file only; it must not scan directories, infer IDs, read sidecar metadata, inspect indexes, or use filenames as protocol fields.

The root object permits exactly the fields in the schema. It is UTF-8 JSON, at most 1 MiB encoded, and has:

- `format: "AINotePro.resources"`;
- `schema_version: 1`;
- positive integer `catalog_version`; and
- `resources`, at most 250 published entries.

Every entry permits exactly its schema fields. Unknown fields are invalid. The only statuses emitted in v1 are `published`; the only kinds are `recipe` and `demo-deck`; recipe modes are `easy`, `advanced`, `audio`, or `mixed`; categories are `language-learning`, `secondary-school`, and `university-courses`.

English and Chinese blocks are both mandatory and complete. They have no display fallback: a missing, empty, whitespace-only, or over-limit value makes the catalogue invalid. Text values must be UTF-8, have no leading or trailing whitespace, and satisfy the schema limits. The generator rejects control characters except LF and TAB in descriptive text.

## 2. Source derivation and identity

### Recipes

A published recipe is exactly one directory:

```text
recipes/<category>/<stable-id>/
  meta.json
  en.md
  zh.md
```

For recipes only, `category` and stable `id` are derived solely from the two directory segments. Recipe `meta.json` must not add duplicate `id` or `category` fields. The generator emits one and only one recipe entry for every published recipe directory, and checks that no two derived IDs collide.

Recipe metadata supplies the remaining fields. The generator reads the two language prompt files, extracts the prompt according to section 5, and writes their relative paths, final bytes, and lower-case SHA-256 values into the catalogue. It must check declared source metadata against emitted display fields, mode, inputs, and outputs, but never invent identity from metadata.

### Demo decks

A published demo deck has a package plus a sidecar `*.meta.json`. Its stable `id` and `category` are required source metadata fields. A future category-oriented directory is a maintainer layout only: moving a deck package or sidecar does not change catalogue identity or category. The generator emits the sidecar's `id`, validates its category and package/preview facts, and rejects duplicate deck IDs or a deck ID that collides with a recipe ID.

No catalogue entry receives a download URL from source metadata. All catalogue assets are repository-relative paths.

## 3. Assets, paths, and ordering

Every declared path is a normalized relative POSIX path under this repository: no leading slash, empty segment, `.`, `..`, backslash, URI scheme, or URL. Prompt paths start `recipes/`; package and preview paths start `decks/`. The generator reads final bytes and writes their exact byte length and lower-case SHA-256 digest. It rejects a mismatch or a nonexistent file.

Prompt assets are 1–524,288 bytes. A package is 1–536,870,912 bytes. A preview is PNG, JPEG, or WebP, 1–2,097,152 bytes. There are at most two previews, with unique slots `front` and `back`. A demo deck has at most 20 related recipe IDs, and each must resolve to a published recipe. `use_case_url`, if present, must satisfy the schema's fixed `https://ainotepro.org/` rule.

The generated `resources` array is sorted by this exact key: category order `language-learning`, `secondary-school`, `university-courses`; then ascending numeric `order`; then ascending ASCII stable `id`. The generator rejects a source result that cannot be uniquely sorted. Array order is the only list ordering contract.

## 4. catalogue_version ownership

The repository generator owns `catalog_version`; contributors do not hand-edit it. For a regenerated catalogue whose canonical JSON payload excluding `catalog_version` differs from the previous committed `resources.json`, the generator must set the version to the previous version plus one. For an identical canonical payload it retains the previous version. The first generated catalogue uses `1`.

Validation compares the generated candidate with the immediately preceding committed catalogue when present and rejects a lower version, a skipped increment on changed content, or an increment without changed canonical content. A deliberate history rewrite or schema change needs a separately approved migration; it is not silently accepted as v1.

## 5. Prompt fence rule

After decoding UTF-8 and normalizing CRLF to LF, each published `en.md` and `zh.md` must consist of **exactly one fenced block**: the first line is exactly three backticks, the last line is exactly three backticks, there are no other lines equal to three backticks, no opening language tag, and no text outside those two fence lines. The inner content must contain at least one non-whitespace character. The inner content is the prompt; the fence lines are not prompt content. This wording deliberately distinguishes one fenced block from its opening and closing fence lines.

## 6. Mandatory generator validation

Before publishing `resources.json`, the generator/validator must check all schema rules and all rules in this document, including: complete source coverage; exactly one entry per published resource; recipe directory-derived ID/category; deck metadata-derived ID/category; cross-kind ID uniqueness; source metadata agreement; file existence/bytes/digests; related-recipe resolution; path safety; prompt fences; list order; and catalogue-version progression.

A plugin consumes only the completed `resources.json` contract. It has no compatibility branch for unpublished layouts, stale sidecars, or temporary directories.
