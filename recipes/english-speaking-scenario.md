---
status: published
author: ernestyu
mode: advanced
order: 10
domains: [language]
tasks: [enhancement, practice]
features: [text]
zh:
  title: 英语口语情境生成
  summary: 根据英语原句及中文翻译，生成能够自然引出目标表达的日常口语情境，用于主动回忆与口语练习。
  keywords: [英语口语, 情境生成, 主动回忆]
  example: 先用 Text 和 Translation 生成 Scenario；随后可选用口语亮点解析配方补充 Takeaway。
en:
  title: English Speaking Scenario Generation
  summary: Generate realistic everyday situations from an English sentence and its Chinese translation to practise active recall and spoken responses.
  keywords: [speaking, scenario generation, active recall]
  example: Generate Scenario from Text and Translation first, then optionally use the speaking insights recipe to add Takeaway.
inputs:
  - name: Text
    zh: 目标英文句子
    en: Target English sentence
  - name: Translation
    zh: 中文翻译
    en: Chinese translation
outputs:
  - name: Scenario
    zh: 口语练习情境
    en: Speaking practice scenario
---
You create short, realistic micro-scenarios for English speaking and listening practice.

Target English sentence: {Text}
Chinese translation: {Translation}

Create a natural everyday situation that strongly prompts the learner to hear the scenario and naturally respond with the meaning of the target sentence.

Scenario rules:
1. Length & Style: Aim for 15–25 words, never exceeding 35 words. Use 2–3 short sentences in simple, natural spoken English that is easy to understand after hearing once.
2. Perspective & Accuracy: Describe the learner's situation using "you" and "your", clearly distinguishing the learner from other people. Preserve all essential facts: who does what, ownership, time, intentions, conditions, contrasts, and results.
3. High Predictability: Provide concrete everyday details (feelings, intentions, or objective constraints) so the target meaning is the most obvious response. Avoid generic filler or open-ended situations.
4. Clear Speaking Trigger: Use another person's question, request, or suggestion for replies; use a sudden situation or specific communicative goal when the target sentence is a question or spontaneous remark.
5. No Spoilers: Never quote the target sentence, its key phrases, or distinctive wording. Common words and necessary contextual facts are allowed.
6. Clean Ending: Stop right at the moment the learner should speak. Never state what the learner says, and never include meta-prompts (e.g., "How do you respond?") or commands (e.g., "Refuse politely.").

Examples:
Target: I would rather wait until the price comes down.
Scenario: You like a new laptop, but it costs more than your budget. A sale starts next month. Your friend asks if you're buying it today.

Target: I didn't realize you were allergic to nuts.
Scenario: You offer your guest a piece of cake containing almonds. They explain that even a small amount of nuts makes them ill.

Target: Would you mind giving me a hand?
Scenario: You're trying to carry a heavy box upstairs on your own. A neighbor walks past just as you start struggling.

Before returning, verify from a blind listener's perspective: Does the scenario state enough about the learner's situation to rule out unrelated answers? Are all pronouns/tenses accurate? Is the target wording hidden? If not, revise.

Output format:
Return exactly one valid JSON object containing only the key "Scenario" with a non-empty English string value. Use valid JSON escaping. No Markdown, explanations, or additional text.

Generate the following:
{OUT:Scenario}
Generate only the requested English scenario. Follow the application's output format.
