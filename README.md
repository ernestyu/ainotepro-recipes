# AINotePro Recipes / 公开配方库

[AiNotePro 插件](https://github.com/ernestyu/AINotePro) 的公开提示词及说明。这里是公开配方的唯一维护位置，与插件私人 Library 和私人配置仓库独立。网站静态构建自动读取本仓库 main，无须另外维护索引。

## 中文：新增配方

在 recipes/ 下建立一个 UTF-8 Markdown 文件，例如 recipes/english-speaking-scenario.md。文件名即稳定 ID，使用小写英文字母、数字和词间单个连字符。每个配方独占一份文件，不需要导出 Library JSON。

示例（下列正文只是格式示例，不是正式配方）：

```markdown
---
status: published
author: ernestyu
mode: advanced
order: 10
domains: [language]
tasks: [enhancement, practice]
features: [text]
zh:
  title: 口语情境
  summary: 根据原句和翻译生成练习情境。
  keywords: [口语, 情境]
en:
  title: Speaking scenario
  summary: Generate a practice scenario from a sentence and its translation.
  keywords: [speaking, scenario]
inputs:
  - {name: Text, zh: 原句, en: Original sentence}
  - {name: Translation, zh: 中文翻译, en: Chinese translation}
outputs:
  - {name: Scenario, zh: 情境, en: Scenario}
---
根据 {Text} 和 {Translation} 生成口语情境。
{OUT:Scenario}
```

正式发布必需 zh、en 各自的 title 和 summary，以及结束分隔线后的完整非空提示词。不要在 YAML 中填写 id 或 prompt。正文不加代码围栏，不改原文，包括空格、空行、缩进、HTML 标记、变量和输出要求；网站仅将 CRLF 转 LF。

可选字段：
- status: published（默认）或 draft。草稿不进入网站，但 GitHub 仍公开。
- author: 作者；order: 数值，小的排前，同序按 ID 排列。
- mode: easy、advanced、audio、mixed；未填只在全部中显示。
- domains: language、course、research、exam、other。
- tasks: creation、enhancement、transformation、evaluation、practice。
- features: text、ocr、audio。
- zh/en 可分别添加 keywords（字符串数组）及 example（字符串）。
- inputs/outputs: 有序数组，每项 name 必填、zh/en 说明选填；可省略或为空。

配方可独立使用；若多个配方按顺序补充字段，在说明中指出先后关系即可，不建立强制依赖。提示词修改须由作者批准。详细维护规则见 [AGENTS.md](AGENTS.md)。

## 使用与网站更新

从网站配方详情复制完整提示词，在插件中按配方声明的模式配置实际输入、输出字段。这里保存的是提示词及元数据，而不是可直接通过 Load from GitHub 导入的私人 Library JSON。

将获准公开的文件提交到 main 后，在网站仓库运行：

```bash
./scripts/publish.sh build-only
./scripts/publish.sh publish
```

前者仅验证构建，后者由作者在配置好正式目标后执行。日常发布也可直接运行 publish。网站读取本轮固定的公开 main 提交。无需修改网站代码，Git 推送不会自动上线。详见[网站维护指南](https://github.com/ernestyu/ainotepro-website/blob/main/README.md)。

## English: add and use a recipe

Create one UTF-8 file at recipes/<stable-id>.md using the bilingual YAML example above. Each published recipe requires English and Chinese titles and summaries and the full original prompt after the closing delimiter. All other fields are optional; keep IDs stable and use the listed taxonomy values. Do not wrap or edit the prompt. Drafts remain public in Git.

Copy the prompt into AINotePro and configure its input and output fields. These Markdown files are not private Library JSON exports. Recipes may be used independently or in a documented sequence. Push approved content to main, then rebuild or publish from the website checkout using the commands above. There is no separate catalog or automatic deployment.

## License / 许可

Original recipes, prompts and documentation are licensed under [CC BY 4.0](LICENSE) unless stated otherwise. Attribute **AINotePro Recipes — ernestyu**, link the source and license, and indicate changes. Third-party materials retain their own licenses. The name and logo are not granted trademark rights under this license.
