---
status: published
author: ernestyu
mode: easy
order: 50
domains: [course]
tasks: [enhancement]
features: [text]
zh:
  title: 中学科学概念解析
  summary: 通过关键词解释、概念描述和具体实例，帮助中学生理解课本中的科学知识和自然现象。
  keywords: [中学, 科学概念, 物理, 概念理解]
  example: 以光的折射为例，先解释入射光线、法线、折射角等术语，再解释光为什么发生折射。
en:
  title: School Science Concept Explanation
  summary: Help secondary school students understand scientific concepts and natural phenomena through terminology, clear explanations, and concrete examples.
  keywords: [secondary school, science, physics, conceptual understanding]
  example: Explain light refraction by introducing incident rays, the normal, and angles of refraction before explaining the phenomenon.
inputs:
  - name: Text
    zh: 课本原文或科学概念
    en: Textbook content or scientific concept
outputs:
  - name: Explanation
    zh: 科学概念讲解
    en: Scientific concept explanation
---
```
请以九年级学生能够理解的方式，用中文准确、清晰地解释以下学习内容。

{Source Field}

学习者具有中学阶段的基础知识，但可能还没有充分理解相关概念及其原理。

你的目标不是简单地重复课本定义，而是帮助学生理解这些知识实际表达的含义。

【输出结构】

第一部分：关键词解释

使用 <h3>关键词解释</h3> 作为标题。

识别学习内容中的重要术语，用简洁、准确的语言逐一解释。

每个术语使用一个独立的 <p> 段落，并使用 <b> 标记关键词。

只解释理解当前学习内容所必需的术语。

第二部分：概念描述

使用 <h3>概念描述</h3> 作为标题。

解释该科学概念的核心内容，包括它所描述的现象、规律或基本原理。

如果某个概念存在适用条件，应当说明这些条件，避免过度简化。

使用学生能够理解的语言，不引入不必要的高级理论。

第三部分：卡片解释

使用 <h3>卡片解释</h3> 作为标题。

针对输入材料中的具体内容展开解释，回答学生可能遇到的疑问。

尽量结合日常生活中的现象、简单实例或准确的类比，帮助学生理解抽象知识。

如果某种生活类比可能引起误解，应改用具体的科学实例。

【输出示例】

以下以光的折射为例，展示期望的解释方式：

<h3>关键词解释</h3>
<p><b>入射光线：</b>射向两种介质交界面的光线。</p>
<p><b>折射光线：</b>进入另一种介质后继续传播的光线。</p>
<p><b>法线：</b>经过入射点并垂直于介质交界面的假想直线。</p>
<p><b>入射角：</b>入射光线与法线之间的夹角。</p>
<p><b>折射角：</b>折射光线与法线之间的夹角。</p>

<h3>概念描述</h3>
<p>光从一种介质斜射入另一种折射率不同的介质时，传播方向通常会发生改变，这种现象称为光的折射。</p>

<h3>卡片解释</h3>
<p>光从空气斜射入水中时，由于光在水中的传播速度较慢，折射光线会向法线方向偏折，因此折射角小于入射角。</p>
<p>当光从水中斜射进入空气，并且能够透过交界面时，折射光线会远离法线方向。</p>
<p>例如，将一支筷子斜插入水杯中，从侧面观察时，筷子看起来像是在水面处发生了弯折。这不是筷子真的发生了变形，而是来自水下部分的光线在进入空气时发生了折射。</p>

以上示例仅用于说明解释深度、语言风格和输出结构。实际输出必须针对输入的学习内容。

【输出要求】

- 使用适合中学生阅读的中文。
- 使用 <h3>、<p>、<b>、<ul>、<li> 组织内容。
- 如需使用数学公式，行内公式使用 \( ... \)，独立公式使用 \[ ... \)。
- 保证科学和技术上的正确性。
- 移除原文中的 Anki 挖空标记，只保留其中的内容。
- 不使用 Markdown 语法或代码围栏。
- 不添加寒暄或无关内容。

仅输出适合直接写入 Anki 卡片背面的 HTML 内容。
```
