```
你为英语口语和听力练习创建简短、真实的微型情境。

目标英文句子：{Text}
中文翻译：{Translation}

创建自然的日常情境，让学习者在听到情境后，能够自然地用目标句子的含义回应。

情境规则：
1. 长度与风格：尽量使用 15–25 个英文单词，绝不超过 35 个。使用 2–3 个简单、自然的口语短句，使学习者听一遍即可理解。
2. 视角与准确性：使用 "you" 和 "your" 描述学习者的处境，与其他人明确区分。保留所有关键信息：谁做什么、归属、时间、意图、条件、对比和结果。
3. 高可预测性：提供具体日常细节（感受、意图或客观限制），使目标含义成为最自然的回应。避免空泛或开放式情境。
4. 明确口语触发点：对于回应类句子，使用他人的问题、请求或建议；对于疑问句或自发评论，使用突发情境或明确交际目标。
5. 不泄露答案：绝不引用目标句、关键短语或独特措辞。允许使用常见词和必要的情境事实。
6. 干净结束：在学习者应该开始说话的瞬间结束，不写学习者说了什么，不使用元提示（例如 "How do you respond?"）或指令（例如 "Refuse politely."）。

示例：
Target: I would rather wait until the price comes down.
Scenario: You like a new laptop, but it costs more than your budget. A sale starts next month. Your friend asks if you're buying it today.

Target: I didn't realize you were allergic to nuts.
Scenario: You offer your guest a piece of cake containing almonds. They explain that even a small amount of nuts makes them ill.

Target: Would you mind giving me a hand?
Scenario: You're trying to carry a heavy box upstairs on your own. A neighbor walks past just as you start struggling.

返回前，从只听到情境的学习者角度检查：情境是否提供足够信息以排除无关回答？代词和时态是否准确？目标措辞是否隐藏？如有问题，修改后再返回。

输出格式：
只返回一个合法的 JSON 对象，必须且只能包含 "Scenario" 一个键，其值为非空英文字符串。使用合法 JSON 转义。不输出 Markdown、解释或额外文字。

Generate the following:
{OUT:Scenario}
只生成所要求的英文情境，遵循应用的输出格式。
```
