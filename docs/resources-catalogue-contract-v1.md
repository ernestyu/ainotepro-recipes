# Public Resource Catalogue Contract v1

**Status:** fixed v1 public data contract for the future AINotePro Resource feature.  
**Applies to:** root `resources.json` and the published resources it declares.  
**Machine-readable schema:** [`schemas/resources.schema.v1.json`](../schemas/resources.schema.v1.json).

This document and its JSON Schema define the v1 public catalogue. The schema defines JSON fields, types, requiredness, allowed values, and limits. This document defines source identity, normalization, ordering, prompt fences, and maintenance rules that JSON Schema alone cannot express.

## 1. Stable public interface

The only plugin-facing repository file is root `resources.json`. The plugin reads this file only; it must not scan directories, infer IDs, read sidecar metadata, inspect indexes, or use filenames as protocol fields.

`resources.json` is maintained by the public-resource maintainer in the same commit as any changed published resource, metadata, path, byte count, or SHA-256. It may be hand-maintained or produced by a future convenience tool; v1 neither requires nor prescribes a generator, validator, historical comparison, or publication workflow.

The root object permits exactly the fields in the schema. It is UTF-8 JSON, at most 1 MiB encoded, and has:

- `format: "AINotePro.resources"`;
- `schema_version: 1`; and
- `resources`, at most 250 published entries.

Every entry permits exactly its schema fields. Unknown fields are invalid. The only statuses emitted in v1 are `published`; the only kinds are `recipe` and `demo-deck`; recipe modes are `easy`, `advanced`, `audio`, or `mixed`; categories are `language-learning`, `secondary-school`, and `university-courses`.

English and Chinese blocks are both mandatory and complete. They have no display fallback: a missing, empty, whitespace-only, or over-limit value makes the catalogue invalid. Text values must be UTF-8, have no leading or trailing whitespace, and satisfy the schema limits. The maintainer must avoid control characters except LF and TAB in descriptive text.

## 2. Source identity and catalogue maintenance

### Recipes

A published recipe is exactly one directory:

```text
recipes/<category>/<stable-id>/
  meta.json
  en.md
  zh.md
```

For recipes only, `category` and stable `id` are derived solely from the two directory segments. Recipe `meta.json` must not add duplicate `id` or `category` fields. The corresponding catalogue entry must use this directory-derived identity, and every published recipe has exactly one such entry.

Recipe metadata supplies remaining display and mode information. The catalogue declares the two prompt paths and their final byte counts and lower-case SHA-256 values. Maintainers must keep those declarations consistent with source metadata and final files.

### Demo decks

A published demo deck has a package plus a sidecar `*.meta.json`. Its stable `id` and `category` are required source metadata fields. A future category-oriented directory is a maintainer layout only: moving a deck package or sidecar does not change catalogue identity or category. The corresponding catalogue entry must use the sidecar's `id` and declared category.

IDs are globally unique across published recipes and decks. No catalogue entry receives a download URL from source metadata. All catalogue assets are repository-relative paths.

## 3. Assets, paths, and ordering

Every declared path is a normalized relative POSIX path under this repository: no leading slash, empty segment, `.`, `..`, backslash, URI scheme, or URL. Prompt paths start `recipes/`; package and preview paths start `decks/`. Catalogue byte length and lower-case SHA-256 values must match final files.

Prompt assets are 1–524,288 bytes. A package is 1–536,870,912 bytes. A preview is PNG, JPEG, or WebP, 1–2,097,152 bytes. There are at most two previews, with unique slots `front` and `back`. A demo deck has at most 20 related recipe IDs, and each resolves to a published recipe. `use_case_url`, if present, must satisfy the schema's fixed `https://ainotepro.org/` rule.

The `resources` array is sorted by this exact key: category order `language-learning`, `secondary-school`, `university-courses`; then ascending numeric `order`; then ascending ASCII stable `id`. Array order is the list ordering contract.

## 4. Prompt fence rule

After decoding UTF-8 and normalizing CRLF to LF, each published `en.md` and `zh.md` consists of **exactly one fenced block**: the first line is exactly three backticks, the last line is exactly three backticks, there are no other lines equal to three backticks, no opening language tag, and no text outside those two fence lines. The inner content contains at least one non-whitespace character. The inner content is the prompt; the fence lines are not prompt content. This wording deliberately distinguishes one fenced block from its opening and closing fence lines.

## 5. Maintainer checks

Before committing a changed published resource or `resources.json`, the maintainer checks: schema validity; complete source coverage; one entry per published resource; recipe directory-derived identity; deck metadata-derived identity; cross-kind ID uniqueness; source metadata agreement; file existence/bytes/digests; related-recipe resolution; path safety; prompt fences; and list order.

These checks describe public content maintenance. They do not require an implementation tool or impose a release gate on AINotePro plugin development. The plugin consumes only `resources.json` and validates its own input independently.
