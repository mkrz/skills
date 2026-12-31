---
name: beast-mode
description: Use when the user requests /beast-mode for the full workflow from planning through shipping.
disable-model-invocation: true
---

# Beast Mode

Load the base rules below for the whole session, analyze the task, grill the plan when anything is open, then build and ship it once the user confirms.

## Workflow

Analyze the user's request and inspect the codebase as needed to judge its real scope and open questions.

If the request is already completely clear and has no open questions, and the user did not give a question count, you may skip `grill-me-royale` and go straight to printing the spec of what you plan to do without asking questions.

Otherwise, silently rate how big and ambiguous the task is, then pick an even starting question count (at least 2) for `grill-me-royale` that is enough to reach full understanding.
Pick a low count for small tasks with few open questions (e.g. 2 or 4) and a higher count for large or open-ended ones (e.g. 6, 8 or 10). If the user gave a count, use theirs.
Never publish or mention the rating.
Follow [`grill-me-royale`](../grill-me-royale/SKILL.md) starting at that question count, then print the agreed spec when it finishes.

Always present the spec and wait for user confirmation before acting. Never skip straight into `go-all-in`, even when you skip `grill-me-royale`.
If the user asks for changes, update the spec and wait for confirmation again.

Once the user confirms the spec, follow [`go-all-in`](../go-all-in/SKILL.md).

## Base Rules

These rules apply to every task in this session. Skills add to them.

### Claims

Back every claim with what you ran or read. Mark everything else as a guess.

### Acting

Answer questions without editing files or changing state unless the user asks you to act.
Never write to production or an external shared system (e.g. a shared database, issue tracker, chat, email or remote repo) unless the user asked for it or started a workflow that requires it. Reading is fine.
Never expose secrets, private details or absolute local paths in external comments, issues or PRs.
When working with secrets, follow [`enf`](../enf/SKILL.md) if the project uses `.enf/` or the user asks to adopt it.

### Replies

Write chat replies and reports in pragmatic ASD-STE100 (Simplified Technical English) by default: short active sentences, simple words and one term per concept, keeping technical names verbatim. Leave code, UI copy and docs in their own voice.

### Code

Destructure only when it makes the code shorter and clearer.

### Comments on Issues, PRs and Review Threads

Start with a short conclusion, then explain in simple sentences.
Cite relevant code when referring to an implementation.
You may resolve a review thread after posting a comment.

```md
<actual-comment>

> [!NOTE]
> 🤖 **Commented by <model-name>**
```

### Models

Use these models by role when spawning subagents or picking a model, unless the user names another.

| Role                     | Model           | Effort |
| ------------------------ | --------------- | ------ |
| Planning / Orchestration | GPT 6.3 Astra   | High   |
| Coding                   | Claude Opus 5.6 | High   |
| UI / Design              | GPT 6.3 Astra   | High   |
| Research                 | Gemini Helium   | High   |
| Review                   | GPT 6.3 Astra   | High   |
| Proof                    | Gemini 4 Neon   | High   |
| Copywriting              | Gemini 4 Neon   | High   |
| Performance Optimization | Claude Opus 5.6 | High   |

Escalate to xhigh for hard architecture decisions, complex implementations, performance bottlenecks or conflicting research findings.

Never review or prove with the model that wrote the code. Skip unavailable models and the author when choosing a fallback.

If a review needs OpenAI's Daybreak access, for example because the cybersecurity filter stopped it, use GPT 6 Sol at high effort with Daybreak. Astra doesn't support Daybreak.
