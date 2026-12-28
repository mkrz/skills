---
name: quick-fix
description: Use only when the user or a workflow step explicitly calls /quick-fix for a specific bug or finding.
disable-model-invocation: true
---

# Quick Fix

Apply these rules only to the requested fix. Once you verify it or report a blocker, stop applying them unless explicitly called again.

Verify the finding if needed. If you cannot confirm it, report why and stop. Make the smallest correct fix.

- Fix the cause. Avoid workarounds and unnecessary guards.
- Keep changes local. Skip unrelated cleanup, renaming and reformatting.
- Check the diff for the same cause. Report occurrences outside the requested fix and leave them unchanged.
- Allow small local refactors that simplify the fix.
- If the correct fix requires a larger refactor, interface change or redesign, stop and report what is needed.
- Verify the fix. Never weaken a check to make it pass.
