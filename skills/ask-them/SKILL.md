---
name: ask-them
description: Use when the user types /ask-them to get independent opinions from multiple models.
disable-model-invocation: true
---

# Ask Them

Ask each model below in parallel. Use a new subagent for each model.

| Model            | Effort |
| ---------------- | ------ |
| GPT 6.3 Astra    | High   |
| Claude Fable 5.2 | High   |
| Gemini 4 Neon    | High   |

Give each model the same question and relevant material. Do not include your opinion or answers from other models. Do not edit files.

- **blind.** Remove background, author names, and preferences. Use neutral labels for candidates and vary their order across models.
- **again.** Repeat the last question with the current material, including changes. Keep the previous mode and criteria. Do not include previous answers or tell the models what changed. Compare both rounds.

Report unavailable models. Do not replace them.

Collect all answers. Show each verdict, shared findings, and disagreements. Give your own recommendation based on evidence. Link to the full answers.
