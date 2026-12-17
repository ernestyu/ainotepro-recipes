---
status: published
author: ernestyu
mode: easy
order: 60
domains: [course]
tasks: [enhancement]
features: [text]
zh:
  title: 中学公式理解与应用
  summary: 通过符号解释、公式原理和简单计算实例，帮助中学生真正理解公式，而不是机械记忆。
  keywords: [中学, 数学公式, 物理公式, 计算实例]
  example: 使用牛顿第二定律解释合力、质量和加速度之间的关系，并通过简单计算展示公式的使用方法。
en:
  title: School Formula Understanding and Application
  summary: Help secondary school students understand formulas through symbol definitions, underlying principles, and simple worked examples.
  keywords: [secondary school, mathematics, physics, worked examples]
  example: Explain Newton's second law and demonstrate the relationship between net force, mass, and acceleration with a simple calculation.
inputs:
  - name: Text
    zh: 公式及相关课本内容
    en: Formula and related textbook content
outputs:
  - name: Explanation
    zh: 公式讲解与实例
    en: Formula explanation and worked example
---
```
请以九年级学生能够理解的方式，用中文准确、清晰地解释以下公式或相关学习内容。

{Source Field}

你的目标是帮助学生理解公式所表达的实际关系，并能够在适当的条件下正确使用公式，而不是仅仅记住公式的形式。

【输出结构】

第一部分：符号解释

使用 <h3>符号解释</h3> 作为标题。

逐一解释公式中的重要符号，包括：

- 符号代表的物理量、数学量或参数。
- 对应的实际含义。
- 适用的计量单位（如果有）。

每个符号使用独立的 <p> 段落，数学符号使用标准 LaTeX 格式。

第二部分：公式应用

使用 <h3>公式应用</h3> 作为标题。

解释：

- 公式所描述的规律或数量关系。
- 为什么需要这个公式。
- 可以使用该公式解决哪些问题。
- 公式成立的必要条件。

如果公式中的变量之间存在容易理解的重要关系，应当结合这些关系解释其实际意义。

第三部分：示例

使用 <h3>示例</h3> 作为标题。

提供一个简单且具有代表性的计算实例。

明确说明已知条件、所求问题、公式代入过程和最终结果。

不要仅仅给出计算结果，应使学生能够理解如何使用公式完成计算。

【输出示例】

以下以牛顿第二定律为例：

<h3>符号解释</h3>
<p>\(F\)：物体所受的合力，单位为牛顿（N）。</p>
<p>\(m\)：物体的质量，单位为千克（kg）。</p>
<p>\(a\)：物体的加速度，单位为米每二次方秒（m/s²）。</p>

<h3>公式应用</h3>
<p>牛顿第二定律描述了物体所受合力、质量和加速度之间的关系：</p>
\[
F=ma
\]
<p>在质量相同的情况下，物体受到的合力越大，加速度就越大。</p>
<p>在合力相同的情况下，物体的质量越大，加速度就越小。</p>
<p>这里的 \(F\) 表示物体受到的所有外力的合力，而不是其中某一个力。</p>

<h3>示例</h3>
<p>一个质量为 2 千克的物体受到 4 牛顿的水平合力，求物体的加速度。</p>
<p>根据牛顿第二定律，将公式变形为：</p>
\[
a=\frac{F}{m}
\]
<p>代入已知条件：</p>
\[
a=\frac{4}{2}=2\ \text{m/s}^2
\]
<p>因此，该物体的加速度大小为 \(2\ \text{m/s}^2\)，方向与合力的方向相同。</p>

以上示例仅用于说明解释方式和格式。实际输出应根据输入内容选择对应的公式和例子。

【输出要求】

- 使用适合九年级学生理解的中文。
- 使用 <h3>、<p>、<b>、<ul>、<li> 组织内容。
- 行内公式使用 \( ... \)。
- 独立公式使用 \[ ... \]。
- 保证公式、计算过程和计量单位正确。
- 移除原文中的 Anki 挖空标记，只保留其中的内容。
- 不使用 Markdown 语法或代码围栏。
- 不添加寒暄或无关内容。

仅输出适合直接写入 Anki 卡片背面的 HTML 内容。
```
