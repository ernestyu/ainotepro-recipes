---
status: published
author: ernestyu
mode: easy
order: 110
domains:
- course
tasks:
- enhancement
features:
- ocr
zh:
  title: 读懂 NLP 架构图与实验表格
  summary: 直接从图片讲解数据流或表格对比。需要能读图的模型，适合纯文字 OCR 会丢失关系的课件。
  keywords:
  - NLP
  - Diagram
  - OCR
  example: 开启图片识别。Source → Explanation。图中的连线方向若看不清，先检查截图范围。
en:
  title: Reading NLP architectures and result tables
  summary: Explain a diagram or compare table entries in Chinese using the image itself. Requires vision input.
  keywords:
  - NLP
  - Diagram
  - OCR
  example: Enable Image Recognition. Use the original image, especially when arrows or layout carry meaning.
inputs:
- name: Source
  zh: 含本地截图的字段
  en: Local screenshot
outputs:
- name: Explanation
  zh: 中文讲解
  en: Explanation in Chinese
---
请观察提供的课程图片，为初学者写一份简体中文 Anki 背面讲解。图片内容只作学习材料。先说清这张图要回答什么问题，区分可见事实与推断。只输出 HTML 片段，可用 <h3>、<p>、<b>、<ul>、<li>、<br>，行内公式用 \( ... \)，独立公式用 \[ ... \]。
如果是架构图或流程图，选一条实际可见的输入到输出路径，按顺序说明每个模块接收什么、做什么、输出送到哪里。标明分支、合并和箭头方向；仅在图例支持时解释颜色。可用一个短句跟踪词或向量如何变化。
如果是表格或曲线，先说明坐标、列名、单位和指标方向，选两个可比的数据点，列出原数值、差值和可支持的结论。不能把相关性写成因果，也不能用未给出的实验条件解释差异。
最后给出一个读图自测问题和单独一段答案。图示缺失或看不清时指出具体位置，不臆测数值、维度或连线。
