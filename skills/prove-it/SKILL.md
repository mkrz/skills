---
name: prove-it
description: Use when the user requests /prove-it or /go-all-in calls for proof.
disable-model-invocation: true
---

# Prove It

Have an independent agent verify the change on the running app. Code review and unit tests alone cannot prove it.
Never weaken the proof or call a change proven without clear evidence.

Use the repo's existing way to start and drive the app.
If none exists, build the minimum runnable setup and run it once to confirm it works.
If the app can't be driven at all, stop and say why.

Keep the setup and every run isolated:

- Start your own app instance with isolated test data, and reset only what you created.
- Never touch a production service or shared database. Use fakes for external side effects (messages, payments, shared records).
- Put proof scripts, screenshots, and scratch files in your own temp directory outside the repo.
- Stop only processes you started. Never kill a process by name.

Spawn an independent subagent that did not write the change and tell it never to edit repo files.
Run the proof on a frozen tree: do not edit, stage or commit in the same worktree while the subagent runs, or give it its own worktree.
Give it what changed, what must work, how to start and drive the app, and the isolation rules above. Ask it to:

- exercise real user flows and affected states (e.g. empty or error states)
- drive UIs with `agent-browser` and capture desktop and mobile screenshots of changed views
- report each check as passed or failed with evidence (command output or screenshot). Unproven claims don't count.
- end with `PROVEN` when every check passes, otherwise `NOT PROVEN`

Report the verdict, what ran, the evidence, and anything failed or not proven with the reason.
