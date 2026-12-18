# Resource catalogue maintenance

[Back to README](README.md) · [简体中文](RESOURCES.zh.md) · [Exact v1 contract](docs/resources-catalogue-contract-v1.md)

This guide is for repository maintainers. It explains how to keep public resources and root `resources.json` aligned. It does not replace the human recipe and demo-deck indexes.

## What the plugin reads

AINotePro Resource reads only root `resources.json`. It does not scan repository directories, parse Markdown indexes, or read recipe/deck metadata directly. The catalogue therefore contains the display data and asset declarations that the plugin needs.

The exact JSON fields, allowed values, sizes, paths, and ordering rules are in the [v1 contract](docs/resources-catalogue-contract-v1.md) and [machine-readable schema](schemas/resources.schema.v1.json). The schema is strict: unknown fields and incomplete bilingual entries are invalid.

## Stable identity

| Resource type | Stable ID and category source | Meaning of its directory |
| --- | --- | --- |
| Recipe | `recipes/<category>/<stable-id>/` | Public identity; do not repeat ID/category in `meta.json`. |
| Demo deck | Its sidecar metadata `id` and `category` | Maintenance layout only; moving a file does not change identity. |

IDs are unique across both resource kinds. Do not reuse an ID for materially different content.

## Updating a published recipe

1. Edit the recipe directory, its `meta.json`, and both prompt files as needed.
2. Preserve exactly one nonempty three-backtick block in each prompt file.
3. Update the English and Chinese human indexes.
4. Update the recipe entry in root `resources.json`: directory-derived ID/category, localized display data, mode, inputs/outputs, each prompt path, final byte count, and SHA-256.
5. Confirm the entry is in the contract's category/order/ID order.

## Updating a published demo deck

1. Finalize the `.apkg` before recording its facts.
2. Update the sidecar metadata, including its stable `id`, `category`, package path, final bytes, SHA-256, compatibility, and bilingual display data.
3. Update the English and Chinese deck indexes.
4. Update the matching root `resources.json` entry with the same identity, localized data, package facts, previews, related recipes, and optional approved use-case URL.
5. Confirm each related recipe ID is published and that preview facts match final files.

## Before committing

- Check `resources.json` against the schema and v1 contract.
- Check every declared path exists, is repository-relative, and contains no unsafe segments.
- Recalculate final byte sizes and lower-case SHA-256 values after the final file is in place.
- Check all English and Chinese values are complete and not empty.
- Check the human indexes, source metadata, and catalogue describe the same public resource.
- Keep the resource files, metadata, indexes, and catalogue update in one commit.

A generator is not required. A maintainer may use a local helper if useful, but the committed catalogue remains the public interface.
