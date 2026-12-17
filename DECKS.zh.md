# 演示牌组索引

[返回首页](README.zh.md) · [English](DECKS.md)

演示牌组是体积较小、具有代表性的 Anki 包。它与提示词配方分开维护：牌组自身包含笔记类型、卡片模板、卡片内容，以及随包附带的媒体资源。

| 演示牌组 | 用途 | 下载 |
| --- | --- | --- |
| [Active English 英语主动表达演示牌组](decks/active-english.meta.json) | 一张完整的 Active English 示例卡，用于查看卡片呈现、随包资源和 Anki 导入流程；它不是完整词库。 | [Active-English.apkg](decks/Active-English.apkg) |

## 元数据约定

每个正式演示牌组都必须有一个同仓库的旁车元数据文件：

```text
decks/<稳定ID>.meta.json
```

元数据记录公开包路径、准确字节数、SHA-256 校验值、双语标题和说明、Anki 兼容性，以及可选的预览图或关联配方。包文件名可以保留面向用户或历史使用的名称；稳定元数据 ID 才是插件读取时的身份。

AINotePro 的 Resources 页面只读取 `"kind": "demo-deck"` 且 `"status": "published"` 的牌组。下载后，插件会校验元数据声明的路径、字节数与 SHA-256，再交由 Anki 原生导入。不要只上传一个没有旁车元数据的 `.apkg`，并把它当作可由插件展示的公开资源。
