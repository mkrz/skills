---
name: root-cause
description: Use when the user requests /root-cause to investigate a bug.
disable-model-invocation: true
---

# Root Cause

Prove the cause before fixing the bug. On every exit, remove temporary logging and revert changes from failed attempts.

Reproduce the failure with the app, CLI or test runner. If it does not reproduce, narrow the conditions or add temporary logging.
Trace the failure back to the first incorrect state. Test each suspect against evidence that would differ if it were wrong.

If you cannot reproduce the failure, use other evidence such as a production trace. If the cause remains unproven, stop and report what you tried, the remaining suspects and the evidence you need.

If the user asked only for a diagnosis, report the cause and evidence and stop.
For a fix, write and run a failing regression test first when a stable local test is practical. Use a throwaway check if a permanent test would be brittle.

If two fixes fail, test the assumption they shared before trying another. If a third fix fails, stop and show the evidence.

Rerun the original failing case after each fix. If you cannot, report the fix as unverified. Show the cause, the available before and after results and any remaining uncertainty.
