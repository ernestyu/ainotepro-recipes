# AINotePro Recipes

[简体中文](README.zh.md) · [AINotePro website](https://ainotepro.org/) · [Anki add-on](https://github.com/ernestyu/AINotePro)

A small collection of representative AI-assisted learning recipes for Anki. Each recipe is a practical example that learners can adapt to their own subjects, languages, and goals. This is the public recipe repository, not a private plugin Library export.

## Recipe index

| Recipe | Application summary |
| --- | --- |
| University courses · [High-Fidelity Lecture Slide Transcription](recipes/university/lecture-slide-ocr/en.md) | Convert lecture screenshots into editable Anki content while preserving text, equations, tables, code, and logical structure. |
| University courses · [In-Depth University Course Explanation](recipes/university/university-course-explanation/en.md) | Develop a deep understanding of university and postgraduate course material through translation, background knowledge, reasoning, and mental models. |
| Secondary school · [School Science Concept Explanation](recipes/secondary-school/school-science-concept/en.md) | Help secondary school students understand scientific concepts and natural phenomena through terminology, clear explanations, and concrete examples. |
| Secondary school · [School Formula Understanding and Application](recipes/secondary-school/school-formula-explanation/en.md) | Help secondary school students understand formulas through symbol definitions, underlying principles, and simple worked examples. |
| Language learning · [Luxembourgish Sentence Analysis for Beginners](recipes/language-learning/luxembourgish-sentence-analysis/en.md) | Learn Luxembourgish from individual sentences through word-by-word explanations, literal translation, grammar analysis, and sentence transformations. |
| Language learning · [In-Depth Vocabulary and Phrase Analysis](recipes/language-learning/vocabulary-analysis/en.md) | Transform unfamiliar words and phrases collected during reading into personalized vocabulary notes with pronunciation, definitions, word formation, derivatives, collocations, examples, and word distinctions. |
| Speaking practice · [English Speaking Scenario Generation](recipes/speaking-practice/english-speaking-scenario/en.md) | Generate realistic everyday situations from an English sentence and its Chinese translation to practise active recall and spoken responses. |
| Speaking practice · [English Speaking Insights and Example Expansion](recipes/speaking-practice/english-speaking-takeaway/en.md) | Analyse natural usage and conversational tone in context, and provide two example sentences for transferring the expression to new situations. |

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

Categories: `university`, `secondary-school`, `language-learning`, `speaking-practice`. Choose the closest category. Use lowercase letters, digits and single hyphens for identifiers; the recipe ID is globally unique.

- `meta.json` holds shared metadata. Required for published recipes: `en.title`, `en.summary`, `zh.title`, `zh.summary`. Optional: status (published default, or draft), author, mode (easy, advanced, audio, mixed), order, domains (language, course, research, exam, other), tasks (creation, enhancement, transformation, evaluation, practice), features (text, ocr, audio), language-specific keywords and example, and ordered inputs/outputs with name and optional en/zh descriptions. See an existing metadata file for an example. Do not duplicate the ID or prompt in metadata.
- Each language Markdown file contains exactly one fenced code block with the complete prompt. The opening and closing lines are three backticks; no language tag or text outside the block. The fence is for Markdown display and copying, not part of the executable prompt.
- Maintain both language versions. Preserve the approved source prompt, variables, field names, OUT directives, JSON/HTML contracts, examples, formatting and teaching purpose. Translate the counterpart faithfully; adapt the output explanation language explicitly where applicable. OCR preserves the original language and speaking scenarios remain English.
- Add or update the two-column entry in **both** README indexes. The indexes are for navigation only; the website reads recipe directories directly.

See [AGENTS.md](AGENTS.md) for the full maintenance rules.

## Website publication

Approved recipes are committed to main. The website build reads a fixed snapshot of the public repository and displays the selected language prompt without its Markdown fence. From the website checkout, run `./scripts/publish.sh build-only` to validate, then `./scripts/publish.sh publish` when ready to deploy. A Git push alone does not publish the website. Drafts remain public in Git even though excluded from the website.

## License

Original prompts and documentation are licensed under [CC BY 4.0](LICENSE) unless stated otherwise. Attribute **AINotePro Recipes — ernestyu**, link the source and license, and indicate changes. Third-party material retains its own license. The name and logo do not grant trademark rights.
