# AINotePro 公开配方与演示牌组库

[English](README.md) · [AINotePro 网站](https://ainotepro.org/) · [Anki 插件](https://github.com/ernestyu/AINotePro)

本仓库分享少量具有代表性的 AI 辅助学习配方和演示牌组。每个内容都是可根据学习目标、学科或语言修改的实践示例，而不是试图覆盖所有学习需求的提示词百科全书或大型词库发布渠道。这里是公开资源的唯一维护位置，不是插件私人 Library 的导出仓库。

## 配方索引

[按分类浏览全部配方 →](INDEX.zh.md)

## 演示牌组索引

[浏览演示牌组 →](DECKS.zh.md)

演示牌组刻意保持为小型示例，用于体验卡片呈现和导入流程；它们不是大型公开词库的分发渠道。

## 使用方法

打开相应语言的配方，点击提示词代码块的复制按钮，将正文复制到 AINotePro（不包含代码围栏）。按照同目录 `meta.json` 的模式及输入输出字段配置插件。可以根据自己的学习目标修改讲解语言和示例；OCR 始终保持原文语言。

演示牌组可从其索引页面下载，再由 Anki 导入。包自身包含笔记类型、卡片模板、卡片内容以及随包附带的媒体资源。下载前先查看旁车元数据：其中说明用途、Anki 兼容性、准确包大小和 SHA-256 校验值。AINotePro 的 Resources 页面发布后，也会展示同一批公开演示牌组。

OCR 单独在 Easy 模式执行一轮，开启图片识别，将 Source 转写为 Text。完成后由学习者亲自对照截图检查、修正，再生成讲解。不使用机器 OCR 校对配方，也不建立自动执行链。Easy 模式的一轮只执行一个源字段到一个目标字段的任务，并不意味着不能批量处理多条笔记。

## 新增或修改配方

目录结构：

```text
recipes/<分类>/<稳定ID>/
  meta.json
  en.md
  zh.md
```

分类：大学课程 `university-courses`，中学课程 `secondary-school`，外语学习 `language-learning`（包括词汇学习、句子解析和口语训练）。一级目录按学习领域或教育阶段分类，不按具体学习方法或处理任务分类；二级目录为单个配方。ID 使用小写英文字母、数字和单个词间连字符，全仓库唯一。配方的 ID 与 category 只由这两个目录段得出，`meta.json` 不重复填写。

- `meta.json` 保存共享元数据；正式配方须包含 en.title、en.summary、zh.title、zh.summary。可选字段：status（published 默认或 draft）、author、mode（easy、advanced、audio、mixed）、order、domains（language、course、research、exam、other）、tasks（creation、enhancement、transformation、evaluation、practice）、features（text、ocr、audio）、各语言 keywords 与 example、有序 inputs/outputs（name 必填、en/zh 说明选填）。参考已有文件；不重复填写 ID 或正文。
- `en.md`、`zh.md` 各自只包含一个三反引号代码围栏，里面放完整提示词。围栏外不再加入正文或说明，不加语言标识；围栏仅用于 Markdown 展示和一键复制，不属于实际提示词。
- 保持两个语言版本。原始获准提示词、变量、字段名、OUT 指令、JSON/HTML 合同、例子、缩进和教学目标不得擅改。忠实翻译另一语言版本；必要时明确调整讲解输出语言，OCR 不翻译原文，口语情境仍输出英语。
- 新增、重命名或删除时同步维护 [INDEX.md](INDEX.md) 与 [INDEX.zh.md](INDEX.zh.md) 中的两列索引表，并在同一次提交中更新根目录 `resources.json` 的对应正式配方条目。索引面向读者；`resources.json` 才是插件接口。

## 新增或修改演示牌组

目录由 Anki 包和旁车元数据组成：

```text
decks/<包文件名>.apkg
decks/<稳定ID>.meta.json
```

元数据中的稳定 ID 与 category 是牌组公开身份；包文件名和未来目录布局可以不同。正式元数据须包含 `id`、`category`、`kind: "demo-deck"`、`status: "published"`、`min_anki_version`，以及包含 `path`、`bytes`、`sha256` 的 `package` 对象，并提供完整的中英文标题、摘要和说明。可选字段包括 `order`、`updated`、`note_count`、`card_count`、预览图和关联配方 ID。每次修改正式演示牌组时，都同步维护两个演示牌组索引和根目录 `resources.json` 中的对应条目。Resource 页面读取 catalogue 条目，不直接读取牌组旁车 metadata。不得提交密钥、个人学习数据或未经核验校验值的包。

详细维护规则见 [AGENTS.md](AGENTS.md)。

## 资源目录维护

日常维护步骤见 [RESOURCES.zh.md](RESOURCES.zh.md)，字段与限制以 [v1 contract](docs/resources-catalogue-contract-v1.md) 为准。维护 `resources.json` 不需要 generator、历史版本号或特殊发布流程。

## 网站更新

获准公开的内容提交 main 后，在网站仓库运行 `./scripts/publish.sh build-only` 验证构建，再由作者执行 `./scripts/publish.sh publish` 正式发布。网站读取本次固定的公开配方仓库提交，按语言展示提示词并去掉外层代码围栏。Git 推送不会自动上线。草稿不进入网站，但仍公开可见。

## 许可

原创配方、提示词及说明默认使用 [CC BY 4.0](LICENSE)。署名 **AINotePro Recipes — ernestyu**，附来源、许可链接及改动说明。第三方材料按原许可处理；名称和 Logo 不授予商标权。
