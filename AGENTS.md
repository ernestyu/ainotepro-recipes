# AINotePro Recipes — Repository Maintenance Rules

## 1. Purpose and authorization

Read [README.md](README.md), [INDEX.md](INDEX.md), and their Chinese counterparts first. This repository is the sole public source of recipes, separate from private plugin Libraries and configuration repositories. Prefer a small number of representative and reusable real learning examples rather than attempting to cover every subject or task. Publish only content explicitly authorized by the author. Never import or sync a private Library automatically.

## 2. Categories and structure

Each recipe has its own `recipes/<category>/<id>/` directory containing `meta.json`, `en.md`, and `zh.md`. The current categories are `university-courses`, `secondary-school`, and `language-learning`. The first directory level groups recipes by learning domain or educational stage; the second identifies an individual recipe. Choose the closest learning context. Do not create categories for individual subjects, learning methods, or processing tasks. Speaking practice, vocabulary learning, and sentence analysis belong under `language-learning`; use existing metadata fields to describe tasks and features. IDs must consist of lowercase English letters, digits, and single separating hyphens, and must be globally unique. Keep existing IDs stable, even if a category changes.

Store shared metadata in meta.json. Published recipes require zh.title, zh.summary, en.title, and en.summary. For optional fields and permitted values, see README.md. Do not duplicate id or prompt in metadata or invent fields or capabilities. No private Library JSON or additional machine-readable index is needed.

## 3. Bilingual and complete prompts

Each language Markdown file must start and end with a separate line of exactly three backticks, enclosing the entire nonempty prompt. Do not add a second fence, language specifier, or text outside the fence. Preserve HTML, LaTeX, JSON, blank lines, and indentation inside the fence. Copying and website display use only the enclosed text, normalizing CRLF to LF and preserving the rest.

Preserve the author's approved original prompt. Do not shorten, optimize, or rewrite it without authorization. When bilingual publication is authorized, faithfully translate the other language version while preserving variables, field names, OUT directives, JSON/HTML contracts, examples, and teaching design. Explanation recipes may explicitly select their output language; OCR retains the source language, and speaking scenarios remain in English. Report potential problems separately instead of changing the learning goal or protocol without approval.

## 4. Workflows and OCR

Each recipe is independently usable. Do not introduce mandatory dependencies, automatic execution chains, or extra workflow configuration. Describe natural sequencing in the metadata example. OCR must use Easy mode for a separate image-to-text pass (Source → Text), with Image Recognition enabled and without translation, explanation, or review in the same pass. Easy mode runs one source-field-to-destination-field task per pass and may batch notes of the same type. After OCR, the learner compares and corrects the text against the screenshot manually before generating explanations. Do not add a machine OCR-review recipe.

## 5. Agent workflow for adding, updating, or deleting a recipe

1. Read the existing categories, recipes, both standalone indexes, and the author's authorization. Check for duplicate teaching purposes.
2. Confirm the stable ID, mode, fields, and metadata. Create the recipe directory and its three files in the appropriate category.
3. Check both complete prompts, single fences, variables, and input/output contracts. Update the two-column tables in [INDEX.md](INDEX.md) and [INDEX.zh.md](INDEX.zh.md), linking to the corresponding language file and providing a concise application summary. Include every published recipe. Keep the two README files concise, with links to the standalone indexes rather than repeating their contents.
4. Before deletion or renaming, check website references, index links, and build compatibility; repair affected references as necessary. Preserve unrelated recipes.
5. Check the Git diff, metadata JSON, directory structure, fence integrity, and index coverage and links. Commit authorized changes to main. Do not introduce content certification, mandatory plugin testing, CI, or extra approval mechanisms.

## 6. Publication, privacy, and licensing

The website builds from a fixed public main commit. A Git push alone does not publish the website. The author may run build-only in the website checkout to verify and publish when ready. Do not deploy to production or modify the plugin or external services without authorization. Drafts remain public in Git even when excluded from the website. Never commit secrets, private server configuration, private learning data, or unauthorized content. Original material is licensed under LICENSE (CC BY 4.0) by default. Retain attribution, source, license, and change notices; respect third-party licenses.
