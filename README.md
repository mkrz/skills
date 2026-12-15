# Michael's Skill Stack

These are the agent skills I use for my daily work.

Start with `/beast-mode`. It is the main entry point: it loads the shared base rules (including models by role), sizes your task silently, grills your plan with `grill-me-royale` when anything is open and runs `go-all-in` once you confirm the spec.

## Skills

### User Invoked

Only you can start these by typing their name. The agent never fires them on its own.

| Skill             | Say                | What it does                                                                                                                   |
| ----------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `beast-mode`      | `/beast-mode`      | Main entry point: loads the base rules, sizes the task silently, grills the plan when needed and ships it once you confirm it. |
| `grill-me-royale` | `/grill-me-royale` | Grills you about your plan in rounds that shrink until two finisher questions remain.                                          |
| `preview`         | `/preview`         | Runs the app on your tailnet with a direct link, a test login and sample data when the feature needs them.                     |
| `ask-them`        | `/ask-them`        | Compares independent answers. Use `blind` to hide context or `again` to repeat the last round with current material.           |

### Model Invoked

The agent loads these when the task matches. You can also call them by name.

| Skill              | Fires when                                                    | What it does                                                                                                  |
| ------------------ | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `go-all-in`        | you say 'go all in'                                           | Works on your tasks through commits, reviews, proof and CI, then merges and deploys on a clean run.           |
| `prove-it`         | you say "prove it" or a change needs proof                    | Proves a change on the running app with an independent agent, and builds the setup when it is missing.        |
| `root-cause`       | you say "find the root cause" or a bug's cause is unknown     | Finds the root cause of a bug with evidence from the running code, then fixes it.                             |
| `never-again`      | you say "never again" or a mistake came up twice              | Turns a repeated mistake into a design change, a type, a lint rule or a test.                                 |
| `satisfy-ci`       | you want to satisfy the CI                                    | Verifies every bot comment and CI failure in a PR, fixes the real ones and dismisses the rest.                |
| `consolidate`      | you say "consolidate it" or want a review                     | Reviews the changes in up to 3 rounds (5 for sensitive areas) and fixes the real findings in the main thread. |
| `easy-fix`         | fixing findings from a review, bots or CI                     | Verifies the finding, then fixes its cause with the easiest correct change.                                   |
| `commit`           | creating a commit                                             | Single line conventional commits that say why, or precisely what when the why is unknown.                     |
| `pr-it-ty`         | working with PRs                                              | A conventional commit title and a description with the problem, solution, verification and risks.             |
| `writing-issues`   | writing an issue                                              | Describes the problem and the facts to watch out for, without proposing a fix.                                |
| `suggest`          | you say "propose", "suggest", "challenge" or "improvements"   | Challenges your idea and proposes a better fit for your goal.                                                 |
| `product-design`   | designing, building, changing or reviewing product UI         | Organizes screens around the user's task and has an independent agent verify the flow.                        |
| `marketing-design` | designing, building, changing or reviewing marketing sites    | Gives landing pages, pricing pages and campaigns a visual identity that fits the audience and offer.          |
| `tanstack`         | writing, changing or reviewing TanStack Router and Query code | Ensures route queries preload through `loader` and `queryClient.ensureQueryData`.                             |

I vendored [Anthropic's frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) as `marketing-design`. I condensed it for marketing sites and added guidance from _Refactoring UI_, advice on explaining the offer and verification with `prove-it`. The [Apache 2.0 license](skills/marketing-design/LICENSE.txt) still applies.

Some skills call others. Install the ones they need too:

- `beast-mode` uses `grill-me-royale` and `go-all-in`.
- `go-all-in` uses `consolidate`, `prove-it`, `easy-fix`, `pr-it-ty` and `satisfy-ci`.
- `product-design` uses `marketing-design` and `prove-it`.
- `marketing-design` uses `product-design` and `prove-it`.
- `root-cause` uses `easy-fix`.
- `easy-fix` uses `root-cause`.
- `consolidate` uses `easy-fix`.
- `satisfy-ci` uses `easy-fix`.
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
- `product-design` and `marketing-design` use `prove-it` to drive the UI with the `agent-browser` CLI from [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser).

## Changing a Skill

Read [`AGENTS.md`](AGENTS.md) first. `pnpm run verify` checks the format, the house rules and that the skills, their triggers and this page still match.
