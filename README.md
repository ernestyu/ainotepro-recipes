# AINotePro Recipes

[简体中文](README.zh.md) · [AINotePro website](https://ainotepro.org/) · [Anki add-on](https://github.com/ernestyu/AINotePro)

A small collection of representative AI-assisted learning recipes and demo decks for Anki. Each item is a practical example that learners can adapt to their own subjects, languages, and goals. This is the public resource repository, not a private plugin Library export.

## Recipe index

[Browse all recipes by category →](INDEX.md)

## Demo deck index

[Browse demo decks →](DECKS.md)

Demo decks are intentionally small examples for trying card presentation and import. They are not a distribution channel for a large public vocabulary library.

## How to use

Open the recipe in your preferred language and use the copy button on its fenced prompt block. In AINotePro, select the mode and map the fields described in the recipe directory's `meta.json`. Copy the prompt content only, without the fence markers. Translate or adapt the teaching language and examples to your learning goals as needed; the OCR recipe always preserves the source language.

A demo deck can be downloaded from its index entry and imported with Anki. It contains its own note types, card templates, cards, and packaged media. Check its sidecar metadata before downloading: it states the intended use, Anki compatibility, exact package size, and SHA-256 checksum. The AINotePro Resources tab will offer the same public demo decks once that feature is released.

OCR is a separate Easy-mode pass: enable Image Recognition and transcribe Source to Text. Then personally compare the transcription with the screenshot and correct it before generating an explanation. The workflow does not use a machine OCR-review recipe or an automatic chain. Easy mode means one source/destination task per pass, not necessarily one note per batch.

## Add or update a recipe

Use the following structure:

```text
recipes/<category>/<stable-id>/
  meta.json
  en.md
  zh.md
```

Categories: `university-courses`, `secondary-school`, `language-learning` (including vocabulary, sentence analysis, and speaking practice). Choose a learning domain or educational stage, not a learning method or processing task. Use lowercase letters, digits and single hyphens for identifiers; the recipe ID is globally unique. Its ID and category come only from the two directory segments; do not duplicate either field in `meta.json`.

- `meta.json` holds shared metadata. Required for published recipes: `en.title`, `en.summary`, `zh.title`, `zh.summary`. Optional: status (published default, or draft), author, mode (easy, advanced, audio, mixed), order, domains (language, course, research, exam, other), tasks (creation, enhancement, transformation, evaluation, practice), features (text, ocr, audio), language-specific keywords and example, and ordered inputs/outputs with name and optional en/zh descriptions. See an existing metadata file for an example. Do not duplicate the ID or prompt in metadata.
- Each language Markdown file contains exactly one fenced code block with the complete prompt. The opening and closing lines are three backticks; no language tag or text outside the block. The fence is for Markdown display and copying, not part of the executable prompt.
- Maintain both language versions. Preserve the approved source prompt, variables, field names, OUT directives, JSON/HTML contracts, examples, formatting and teaching purpose. Translate the counterpart faithfully; adapt the output explanation language explicitly where applicable. OCR preserves the original language and speaking scenarios remain in English.
- Add or update the two-column entry in **both** standalone indexes ([INDEX.md](INDEX.md) and [INDEX.zh.md](INDEX.zh.md)). Update the matching published recipe entry in root `resources.json` in the same commit. The indexes are for people; `resources.json` is the plugin interface.

## Add or update a demo deck

Use a package plus its sidecar metadata:

```text
decks/<package-filename>.apkg
decks/<stable-id>.meta.json
```

The stable ID and category in the metadata are the deck's public identity; package filenames and future directory layout may differ. Published metadata requires `id`, `category`, `kind: "demo-deck"`, `status: "published"`, `min_anki_version`, a `package` object containing `path`, `bytes`, and `sha256`, and complete `en`/ `zh` title, summary, and description. Optional values include `order`, `updated`, `note_count`, `card_count`, previews, and related recipe IDs. Update both demo-deck indexes and the matching root `resources.json` entry in the same commit. The Resource tab consumes the catalogue entry, not a deck sidecar directly. Do not publish secrets, personal study data, or an unverified package checksum.

See [AGENTS.md](AGENTS.md) for the full maintenance rules.

## Resource catalogue maintenance

See [RESOURCES.md](RESOURCES.md) for the practical checklist and [the v1 contract](docs/resources-catalogue-contract-v1.md) for the exact fields and limits. `resources.json` is maintained with public content; it does not require a generator, historical version counter, or special release workflow.

## Website publication

Approved recipes are committed to main. The website build reads a fixed snapshot of the public repository and displays the selected language prompt without its Markdown fence. From the website checkout, run `./scripts/publish.sh build-only` to validate, then `./scripts/publish.sh publish` when ready to deploy. A Git push alone does not publish the website. Drafts remain public in Git even though excluded from the website.

## License

Original prompts and documentation are licensed under [CC BY 4.0](LICENSE) unless stated otherwise. Attribute **AINotePro Recipes — ernestyu**, link the source and license, and indicate changes. Third-party material retains its own license. The name and logo do not grant trademark rights.
