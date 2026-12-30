# Michael's Skill Stack

These are the agent skills I use for my daily work.

Start with `/beast-mode` for the full workflow. It loads the shared rules, calls `grill-me-royale` for open questions and starts `go-all-in` once you confirm the spec.

## Skills

### User Invoked

Start these by name or as part of a workflow you choose. For example, `/go-all-in` includes `consolidate`, `prove-it` and `satisfy-ci`.

| Skill             | Say                | What it does                                                                                                         |
| ----------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------- |
| `beast-mode`      | `/beast-mode`      | Loads the base rules, clarifies the plan and waits for your approval before shipping.                                |
| `grill-me-royale` | `/grill-me-royale` | Asks fewer questions each round until two final questions remain.                                                    |
| `go-all-in`       | `/go-all-in`       | Implements the task, reviews and tests it, opens a PR, then merges and deploys when checks pass.                     |
| `consolidate`     | `/consolidate`     | Runs independent reviews, fixes confirmed blockers and commits the fixes.                                            |
| `prove-it`        | `/prove-it`        | Has an independent agent test the running app and show evidence. Builds a test setup if needed.                      |
| `satisfy-ci`      | `/satisfy-ci`      | Fixes CI failures, pushes changes, replies to bot reviews and resolves threads.                                      |
| `root-cause`      | `/root-cause`      | Traces a bug to its cause, shows the evidence and verifies the fix when requested.                                   |
| `quick-fix`       | `/quick-fix`       | Limits the fix to the specified bug or finding. Its rules apply only in the step that calls it.                      |
| `never-again`     | `/never-again`     | Proposes a way to prevent a repeated mistake and waits for your approval before changing anything.                   |
| `preview`         | `/preview`         | Runs the app on your tailnet with a direct link, a test login and sample data when needed.                           |
| `ask-them`        | `/ask-them`        | Compares independent answers. Use `blind` to hide context or `again` to repeat the last round with current material. |

### Model Invoked

The agent loads these when the task matches. You can also call them by name.

| Skill            | Fires when                                              | What it does                                                                             |
| ---------------- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `commit`         | creating a commit                                       | Writes a single-line conventional commit that explains why or, if unknown, what changed. |
| `pr-it-ty`       | opening a PR or pushing to one                          | Keeps the title and description in sync with the full diff.                              |
| `writing-issues` | writing an issue                                        | Describes the problem and facts an implementer might miss, without proposing a fix.      |
| `suggest`        | you ask for recommendations, alternatives or a critique | Weighs the tradeoffs and recommends what best fits your goal.                            |
| `enf`            | working with secrets in `.enf/` or asked to adopt it    | Checks for missing values without reading secrets.                                       |

Some skills call others. Install the ones they need too:

- `beast-mode` uses `grill-me-royale` and `go-all-in`. It calls `enf` for projects using or adopting `.enf/`.
- `go-all-in` uses `consolidate`, `prove-it`, `quick-fix`, `pr-it-ty` and `satisfy-ci`.
- `consolidate` uses `quick-fix`.
- `satisfy-ci` uses `quick-fix`.
- `pr-it-ty` uses `commit` and reports results from `prove-it`.
- `grill-me-royale` adds suggestion questions when you use `suggest` between rounds.

`go-all-in`, `consolidate` and `satisfy-ci` end with the causes that came up twice, so you can run `never-again` on them.

## Get Them Now

```bash
git clone https://github.com/mkrz/skills
cp -R skills/skills/* ~/.claude/skills/   # Claude Code
cp -R skills/skills/* ~/.codex/skills/    # Codex
```

Or install all skills directly with `npx skills@latest add mkrz/skills`.

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`) for `satisfy-ci` and `go-all-in`.
- Access to the models listed in [`beast-mode`](skills/beast-mode/SKILL.md) (or name your own) for role-based subagents and `consolidate`.
- `preview` needs [Tailscale Serve](https://tailscale.com/kb/1312/serve) on the host and a device on your tailnet to open the link.
- `prove-it` drives the UI with the `agent-browser` CLI from [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser).

## Changing a Skill

Read [`AGENTS.md`](AGENTS.md) first. `pnpm run verify` checks the format, the house rules and that the skills, their triggers and this page still match.
