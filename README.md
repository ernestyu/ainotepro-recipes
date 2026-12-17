# AINotePro Recipes

[简体中文](README.zh.md) · [AINotePro website](https://ainotepro.org/) · [Anki add-on](https://github.com/ernestyu/AINotePro)

A small collection of representative AI-assisted learning recipes for Anki. Each recipe is a practical example that learners can adapt to their own subjects, languages, and goals. This is the public recipe repository, not a private plugin Library export.

## Recipe index

[Browse all recipes by category →](INDEX.md)

## How to use

Open the recipe in your preferred language and use the copy button on its fenced prompt block. In AINotePro, select the mode and map the fields described in the recipe directory's `meta.json`. Copy the prompt content only, without the fence markers. Translate or adapt the teaching language and examples to your learning goals as needed; the OCR recipe always preserves the source language.

OCR is a separate Easy-mode pass: enable Image Recognition and transcribe Source to Text. Then personally compare the transcription with the screenshot and correct it before generating an explanation. The workflow does not use a machine OCR-review recipe or an automatic chain. Easy mode means one source/destination task per pass, not necessarily one note per batch.

## Add or update a recipe

Use the following structure:

```text
recipes/<category>/<stable-id>/
  meta.json
  en.md
  zh.md
```

Categories: `university-courses`, `secondary-school`, `language-learning` (including vocabulary, sentence analysis, and speaking practice). Choose a learning domain or educational stage, not a learning method or processing task. Use lowercase letters, digits and single hyphens for identifiers; the recipe ID is globally unique.

- `meta.json` holds shared metadata. Required for published recipes: `en.title`, `en.summary`, `zh.title`, `zh.summary`. Optional: status (published default, or draft), author, mode (easy, advanced, audio, mixed), order, domains (language, course, research, exam, other), tasks (creation, enhancement, transformation, evaluation, practice), features (text, ocr, audio), language-specific keywords and example, and ordered inputs/outputs with name and optional en/zh descriptions. See an existing metadata file for an example. Do not duplicate the ID or prompt in metadata.
- Each language Markdown file contains exactly one fenced code block with the complete prompt. The opening and closing lines are three backticks; no language tag or text outside the block. The fence is for Markdown display and copying, not part of the executable prompt.
- Maintain both language versions. Preserve the approved source prompt, variables, field names, OUT directives, JSON/HTML contracts, examples, formatting and teaching purpose. Translate the counterpart faithfully; adapt the output explanation language explicitly where applicable. OCR preserves the original language and speaking scenarios remain English.
- Add or update the two-column entry in **both** standalone indexes ([INDEX.md](INDEX.md) and [INDEX.zh.md](INDEX.zh.md)). The indexes are for navigation only; the website reads recipe directories directly.

See [AGENTS.md](AGENTS.md) for the full maintenance rules.

## Website publication

Approved recipes are committed to main. The website build reads a fixed snapshot of the public repository and displays the selected language prompt without its Markdown fence. From the website checkout, run `./scripts/publish.sh build-only` to validate, then `./scripts/publish.sh publish` when ready to deploy. A Git push alone does not publish the website. Drafts remain public in Git even though excluded from the website.

## License

Original prompts and documentation are licensed under [CC BY 4.0](LICENSE) unless stated otherwise. Attribute **AINotePro Recipes — ernestyu**, link the source and license, and indicate changes. Third-party material retains its own license. The name and logo do not grant trademark rights.
