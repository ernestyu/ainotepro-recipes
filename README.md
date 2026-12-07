# AINotePro Recipes / 官方配方库

[AiNotePro 插件](https://github.com/ernestyu/AINotePro) 的公开配方及说明。**这是配方的唯一维护位置。** 网站构建自动读取每个配方的 README，不需要另行维护网站索引。

## 中文：如何新增配方

1. 在插件内导出你准备好的 Library JSON。
2. 在本仓库 recipes/ 下新建一个稳定的小写英文目录，例如 english-vocabulary。
3. 上传 library.json，同时新建 README.md，按以下最小格式写入说明。

```text
recipes/
  english-vocabulary/
    library.json
    README.md
```

README.md 示例：

```markdown
---
mode: easy
en:
  title: English vocabulary
  summary: Generate vocabulary learning cards.
zh:
  title: 英语词汇学习
  summary: 生成词汇学习卡片。
---

这里自由填写操作方法、配套文件说明或其他内容。
```

四种 mode：easy、advanced、audio、mixed。目录名就是 ID；默认展示，不需要审核记录、版本字段或手工编写坐标。可选在各语言添加 keywords（数组）、prerequisites（文本），共享字段 order（数字，较小的排前）、author、authorUrl、domains、tasks、features、relatedFiles；不用填写不需要的字段。status: draft 可暂不在网站展示，但此仓库本身是公开的。网站展示 YAML 中的标题、简介与可选说明，并链接完整 README。

第三方配方：在本仓库建立仅包含 README.md 的目录，使用相同说明格式并在 YAML 添加原始坐标，例如：

```yaml
source:
  repository: another-author/recipes
  branch: main
  path: recipes/example/library.json
```

不复制第三方配置。官方配方不用 source；网站自动推导为 ernestyu/ainotepro-recipes、main、recipes/<id>/library.json。网站不检查、解析或执行实际 Library 文件。

提交到 main 后，到网站目录重新构建：

```bash
docker compose build --build-arg RECIPES_REFRESH="$(date +%s)" && docker compose up -d
```

或本地 npm run build。无需修改网站仓库。详见 [网站使用指南](https://github.com/ernestyu/ainotepro-website/blob/development/website-rebuild-20261207/README.md)。

## English: add a recipe

Export the prepared Library in the add-on. Create recipes/<id>/library.json and README.md using the bilingual frontmatter example above. The website discovers README files at build time; it does not read or validate the Library. The directory supplies the ID and default GitHub coordinates. A third-party entry only needs README.md with a source mapping to the original repository, branch and path. Optional fields and draft behavior are described above. Rebuild the website after publishing; there is no separate website catalog to maintain.

## Import / 导入

在插件 Library 中选择 Load from GitHub，使用网站展示的 Repository、Branch、Path。也可在 GitHub 下载配置后自行使用插件支持的导入方式。配方说明、配置及配套资源由作者维护；网站只提供文本和链接。

## License / 许可

Original recipes, prompts and documentation are licensed under [CC BY 4.0](LICENSE) unless stated otherwise. Attribute **AINotePro Recipes — ernestyu**, link the source and license, and indicate changes. Third-party materials retain their own licenses. The name and logo are not granted trademark rights under this license.
