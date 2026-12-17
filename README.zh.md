# AINotePro 公开配方库

[English](README.md) · [AINotePro 网站](https://ainotepro.org/) · [Anki 插件](https://github.com/ernestyu/AINotePro)

本仓库分享少量具有代表性的 AI 辅助学习配方。每个配方都是可根据学习目标、学科或语言修改的实践示例，而不是试图覆盖所有学习需求的提示词百科全书。这里是公开配方的唯一维护位置，不是插件私人 Library 的导出仓库。

## 配方索引

| 配方链接 | 配方应用摘要 |
| --- | --- |
| 大学及研究生课程 · [学术课件高保真转写](recipes/university/lecture-slide-ocr/zh.md) | 将课程截图转换为适合 Anki 的可编辑文本，保留原始文字、数学公式、表格、代码和逻辑结构。 |
| 大学及研究生课程 · [大学课程深度解析](recipes/university/university-course-explanation/zh.md) | 通过准确翻译、背景知识、原理分析和心智模型，帮助大学及研究生阶段的学习者深入理解课程内容。 |
| 中学课程 · [中学科学概念解析](recipes/secondary-school/school-science-concept/zh.md) | 通过关键词解释、概念描述和具体实例，帮助中学生理解课本中的科学知识和自然现象。 |
| 中学课程 · [中学公式理解与应用](recipes/secondary-school/school-formula-explanation/zh.md) | 通过符号解释、公式原理和简单计算实例，帮助中学生真正理解公式，而不是机械记忆。 |
| 外语学习 · [卢森堡语零基础句子精读](recipes/language-learning/luxembourgish-sentence-analysis/zh.md) | 从一个真实的卢森堡语句子出发，通过逐词解析、字面翻译、语法分析和句式变换，帮助零基础学习者逐步掌握语言。 |
| 外语学习 · [外语生词与词组深度解析](recipes/language-learning/vocabulary-analysis/zh.md) | 将阅读中收集的生词和词组转化为包含发音、词义、构词、派生词、常见搭配、例句和易混淆词辨析的个性化词汇学习笔记。 |
| 口语训练 · [英语口语情境生成](recipes/speaking-practice/english-speaking-scenario/zh.md) | 根据英语原句及中文翻译，生成能够自然引出目标表达的日常口语情境，用于主动回忆与口语练习。 |
| 口语训练 · [英语口语亮点解析与例句拓展](recipes/speaking-practice/english-speaking-takeaway/zh.md) | 结合目标英文句子与口语情境，分析核心表达的地道用法、交际功能和语气，并通过两个例句训练表达迁移能力。 |

## 使用方法

打开相应语言的配方，点击提示词代码块的复制按钮，将正文复制到 AINotePro（不包含代码围栏）。按照同目录 `meta.json` 的模式及输入输出字段配置插件。可以根据自己的学习目标修改讲解语言和示例；OCR 始终保持原文语言。

OCR 单独在 Easy 模式执行一轮，开启图片识别，将 Source 转写为 Text。完成后由学习者亲自对照截图检查、修正，再生成讲解。不使用机器 OCR 校对配方，也不建立自动执行链。Easy 模式的一轮只执行一个源字段到一个目标字段的任务，并不意味着不能批量处理多条笔记。

## 新增或修改配方

目录结构：

```text
recipes/<分类>/<稳定ID>/
  meta.json
  en.md
  zh.md
```

分类：大学课程 `university`，中学课程 `secondary-school`，外语学习 `language-learning`，口语训练 `speaking-practice`。选择最合适的一个分类，ID 使用小写英文字母、数字和单个词间连字符，全仓库唯一。

- `meta.json` 保存共享元数据；正式配方须包含 en.title、en.summary、zh.title、zh.summary。可选字段：status（published 默认或 draft）、author、mode（easy、advanced、audio、mixed）、order、domains（language、course、research、exam、other）、tasks（creation、enhancement、transformation、evaluation、practice）、features（text、ocr、audio）、各语言 keywords 与 example、有序 inputs/outputs（name 必填、en/zh 说明选填）。参考已有文件；不重复填写 ID 或正文。
- `en.md`、`zh.md` 各自只包含一个三反引号代码围栏，里面放完整提示词。围栏外不再加入正文或说明，不加语言标识；围栏仅用于 Markdown 展示和一键复制，不属于实际提示词。
- 保持两个语言版本。原始获准提示词、变量、字段名、OUT 指令、JSON/HTML 合同、例子、缩进和教学目标不得擅改。忠实翻译另一语言版本；必要时明确调整讲解输出语言，OCR 不翻译原文，口语情境仍输出英语。
- 新增、重命名或删除时同步维护两个 README 中的两列索引表。索引仅用于人工导航，网站直接读取配方目录。

详细维护规则见 [AGENTS.md](AGENTS.md)。

## 网站更新

获准公开的内容提交 main 后，在网站仓库运行 `./scripts/publish.sh build-only` 验证构建，再由作者执行 `./scripts/publish.sh publish` 正式发布。网站读取本次固定的公开配方仓库提交，按语言展示提示词并去掉外层代码围栏。Git 推送不会自动上线。草稿不进入网站，但仍公开可见。

## 许可

原创配方、提示词及说明默认使用 [CC BY 4.0](LICENSE)。署名 **AINotePro Recipes — ernestyu**，附来源、许可链接及改动说明。第三方材料按原许可处理；名称和 Logo 不授予商标权。
