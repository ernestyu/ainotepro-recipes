# AINotePro Recipes

Official collection of reusable learning configurations for [AINotePro](https://github.com/ernestyu/AINotePro), an AI-assisted learning add-on for Anki.

[English](#english) · [中文](#中文) · [CC BY 4.0](LICENSE)

## English

### Purpose

A recipe is a reusable configuration for a specific learning or card-processing task. It may contain Easy prompts, Advanced prompts, Audio Profiles, or a combination of them. A recipe can be used on its own or shared across multiple learning cases.

This repository stores the actual configurations and any necessary public companion resources. The AINotePro website (planned at [www.ainotepro.org](https://www.ainotepro.org/)) will provide learning cases, explanations and a recipe index. The add-on itself handles importing and executing configurations.

**Status:** Repository initialized; no reviewed recipes have been published yet.

### Directory and format

Each official recipe has a stable, lowercase, hyphen-separated ID and a native AINotePro Library file:

```text
recipes/<recipe-id>/library.json
```

Optional companion files, such as a Note Type template or instructions required by the recipe, may live in the same directory. The Library JSON must be a native AINotePro export, not a new configuration format. The website index is maintained on the website side; this repository does not maintain a second catalog or copy the same configuration into multiple files.

### How to use a published recipe

1. Install the [AINotePro add-on](https://github.com/ernestyu/AINotePro/releases) and read the recipe's prerequisites and tested add-on version.
2. In the add-on's Library, use **Load from GitHub** with the following coordinates for the selected recipe:
   - Repository: `ernestyu/ainotepro-recipes`
   - Branch: `main`
   - Path: `recipes/<recipe-id>/library.json` (replace the placeholder with the actual recipe path).
3. Alternatively, when local Import has been verified for that recipe, download the reviewed commit's JSON file and use the add-on's local Import.
4. Configure the required Note Type, fields, model/provider, and audio service as applicable. Back up your Anki collection, test on a small set of notes and check the results before processing more cards.

A Library file does not install Note Types, decks, templates, media, model/provider settings or credentials automatically. Import merges saved configurations according to the add-on's native rules; it is not automatic synchronization. A branch can change after review. Use the reviewed commit file when a fixed version is needed.

### Contributions and support

Official recipes are selected and reviewed by the maintainer. Only publish configurations that have been tested with the add-on and cleared of private material. Third-party recipes should normally remain in their authors' own public repositories; the website can link to them after review. Do not copy third-party materials without permission.

See the [AINotePro project](https://github.com/ernestyu/AINotePro) for software information and [plugin Issues](https://github.com/ernestyu/AINotePro/issues) for software bugs and feature requests.

### License

Unless explicitly indicated otherwise, original recipes, prompts, accompanying learning materials and documentation in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may share and adapt them, including commercially, subject to the license terms. When sharing, give appropriate credit, link to the license and indicate changes. Suggested attribution: **AINotePro Recipes — ernestyu**, with a link to the source recipe and the license.

Third-party material retains its applicable license and attribution. Separately identified software code, if added, may carry its own explicit license. The AINotePro name and logo are not granted trademark rights under this license.

## 中文

### 仓库定位

本仓库用于归档 [AINotePro](https://github.com/ernestyu/AINotePro) 的官方可复用学习配方。配方解决一个具体学习或卡片处理任务，可以包含 Easy Prompt、Advanced Prompt、Audio Profiles，或这些配置的组合。一个配方可以独立使用，也可以被多个学习案例引用。

本仓库负责实际配置和必要的公开配套资源；AINotePro 网站（计划使用 [www.ainotepro.org](https://www.ainotepro.org/)）负责应用案例、方法说明及配方索引；插件负责导入与执行。

**当前状态：** 仓库已初始化，尚未发布经过审核的正式配方。

### 目录与格式

每个官方配方采用稳定的小写英文连字符 ID，按以下路径保存插件原生 Library 文件：

```text
recipes/<recipe-id>/library.json
```

必要的 Note Type 模板、补充说明等配套文件可保存在同一目录。Library JSON 使用插件原生导出格式，不建立新的配置协议。网站侧维护唯一的配方索引，本仓库不另建索引或重复保存同一配置。

### 使用正式配方

1. 安装 [AINotePro 插件](https://github.com/ernestyu/AINotePro/releases)，阅读配方的先决条件和实测插件版本。
2. 在插件 Library 中使用 **Load from GitHub**，填写以下三项坐标：
   - Repository：`ernestyu/ainotepro-recipes`
   - Branch：`main`
   - Path：`recipes/<recipe-id>/library.json`（替换为实际配方路径）。
3. 如果该配方已验证本地 Import，也可以下载审核 commit 对应的 JSON 文件，在插件中本地导入。
4. 根据实际需要配置 Note Type、字段、模型服务及语音服务。先备份 Anki 数据，用少量笔记测试，人工核对结果后再扩大处理范围。

Library 文件不会自动安装 Note Type、牌组、模板、媒体、模型服务设置或凭据。导入按插件原生规则合并已保存配置，不会自动同步远端更新。分支内容可能在审核后发生变化，需要固定版本时应使用审核 commit 对应的文件。

### 贡献与支持

正式配方由维护者选择和审核，仅发布经过实际插件验证、且不包含私密资料的配置。第三方配方原则上保留在原作者的公开仓库，由网站审核后链接，不未经授权复制。

软件相关信息见 [AINotePro 项目](https://github.com/ernestyu/AINotePro)，软件 Bug 与功能建议通过 [插件 Issues](https://github.com/ernestyu/AINotePro/issues) 提交。

### 许可协议

除非另有明确说明，本仓库原创配方、Prompt、配套学习材料及说明文档采用 [CC BY 4.0 国际许可协议](LICENSE)。允许使用、修改、分享及商业使用；分享时须按协议适当署名、提供许可证链接并说明修改。建议署名：**AINotePro Recipes — ernestyu**，并附源配方与许可证链接。

第三方资料保留其原有许可证和署名。日后如加入单独标明的程序代码，可使用独立明确的代码许可证。此许可不授予 AINotePro 名称及 Logo 的商标权利。
