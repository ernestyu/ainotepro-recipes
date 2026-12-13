# AINotePro Recipes

[网站构建、预览与发布指南](https://github.com/ernestyu/ainotepro-website/blob/spec/issue3-website-learning-cases-recipes-publish/README.md)

## 单文件配方 / One file per recipe

在公开配方仓库直接添加 UTF-8 文件，例如 `recipes/docs.md`。文件名取稳定 ID，小写英文字母或数字组成，词间用单个连字符。不要重复填写 ID。公开仓库中的草稿也对所有人可见，切勿放入私人材料。

```markdown
---
status: published
domains: [language]
tasks: [enhancement]
features: [text]
mode: easy
order: 10
zh:
  title: 情境回应
  summary: 结合已有回答与情境说明语气。
  keywords: [口语, 语气]
  example: 说明回答为何留有余地。
en:
  title: Contextual reply
  summary: Explain tone using the original reply and situation.
  keywords: [tone, speaking]
inputs:
  - {name: Text, zh: 原回答, en: Original reply}
  - {name: Scenario, zh: 情境, en: Situation}
outputs:
  - {name: Takeaway, zh: 用法说明, en: Usage note}
---
结合 {Scenario} 解释 {Text} 的语气。
  {OUT:Takeaway}
```

- 发布必需 en、zh 两组 title 和 summary，以及结束分隔行后的完整提示词。仅 CRLF 转 LF，保留其余空格、空行、缩进及末尾换行。模板和 HTML 按纯文本处理。
- status 省略即 published。draft 可暂缺发布内容，不进入网站。inputs、outputs 是有序数组，每项 name 必填，zh、en 说明选填。数组均可省略或为空。
- 可选 domains 取 language/course/research/exam/other，tasks 取 creation/enhancement/transformation/evaluation/practice，features 取 text/ocr/audio。mode 可选 easy、advanced、audio、mixed，未填只在全部中显示。
- 各语言可附 keywords 字符串数组及 example 字符串。author 为署名，order 为数值，小的在前，同序按 ID 排列。不要手工建立索引。
- 将公开文件推到配方库 main 后，在网站仓库运行 `./scripts/publish.sh build-only` 核对构建。网站锁定本轮 main 提交并提供公开原文及历史链接。Git 推送不会自动上线。

Use one UTF-8 `recipes/<stable-id>.md` with the required English and Chinese titles and summaries and the full prompt below the closing delimiter. Everything else in the example is optional. Draft files remain publicly readable in Git. Publish to main and rebuild from the website checkout. No separate catalog or automatic deployment.

## License / 许可

Original recipes, prompts and documentation are licensed under [CC BY 4.0](LICENSE) unless stated otherwise. Attribute **AINotePro Recipes — ernestyu**, link the source and license, and indicate changes. Third-party materials retain their own licenses. The name and logo are not granted trademark rights under this license.
