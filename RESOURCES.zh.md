# 资源目录维护

[返回首页](README.zh.md) · [English](RESOURCES.md) · [精确 v1 contract](docs/resources-catalogue-contract-v1.md)

本指南面向仓库维护者，说明如何让公开资源与根目录 `resources.json` 保持一致。它不替代配方和演示牌组的人工索引。

## 插件实际读取什么

AINotePro Resource 只读取根目录 `resources.json`。它不扫描仓库目录、不解析 Markdown 索引，也不直接读取配方或牌组 metadata。因此，catalogue 必须包含插件展示和读取资源所需的展示信息与资产声明。

完整 JSON 字段、允许值、大小、路径与排序规则以 [v1 contract](docs/resources-catalogue-contract-v1.md) 和 [机器可读 schema](schemas/resources.schema.v1.json) 为准。schema 是严格的：未知字段或不完整的双语条目都会失效。

## 稳定身份

| 资源类型 | 稳定 ID 与 category 来源 | 目录的含义 |
| --- | --- | --- |
| 配方 | `recipes/<category>/<stable-id>/` | 公开身份；不要在 `meta.json` 中重复 ID/category。 |
| 演示牌组 | 旁车 metadata 的 `id` 与 `category` | 仅是维护布局；移动文件不改变身份。 |

两类资源共用同一 ID 空间。不要把既有 ID 用于内容上不同的资源。

## 修改正式配方

1. 修改配方目录、`meta.json` 与两份 prompt 文件。
2. 每份 prompt 文件都保留且只保留一个非空三反引号代码块。
3. 同步更新英文与中文人工索引。
4. 同步更新根目录 `resources.json` 的配方条目：目录得出的 ID/category、双语展示信息、mode、inputs/outputs、两份 prompt 的路径、最终字节数与 SHA-256。
5. 按 contract 规定的 category/order/ID 顺序放置条目。

## 修改正式演示牌组

1. 在记录包信息前先完成 `.apkg`。
2. 修改旁车 metadata，包括稳定 `id`、`category`、package 路径、最终字节数、SHA-256、兼容性与双语展示信息。
3. 同步更新英文与中文牌组索引。
4. 同步更新根目录 `resources.json` 的对应条目：相同身份、双语信息、package 信息、预览图、关联配方，以及可选的获准 use-case URL。
5. 确认每个关联配方 ID 都已正式发布，预览图信息与最终文件一致。

## 提交前检查

- 按 schema 与 v1 contract 检查 `resources.json`。
- 检查每条 path 存在、相对本仓库，且没有不安全的路径段。
- 最终文件到位后，重新计算 byte size 与小写 SHA-256。
- 检查中英文信息完整且不为空。
- 检查人工索引、源 metadata 与 catalogue 描述的是同一公开资源。
- 资源文件、metadata、索引和 catalogue 在同一次提交中更新。

不要求 generator。若维护者觉得方便，可以使用本地辅助工具；提交的 catalogue 仍是公开接口。
