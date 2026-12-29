---
name: enf
description: Use when working with secrets in a project that uses .enf/ or when the user asks to adopt it.
---

# enf is a convention, not a tool

Keep one file per variable in `.enf/` at the project root.
The filename is the variable name. The entire file is the raw value, without `KEY=` or wrapper quotes.
Have the app read only the files it needs at runtime.

Before storing anything, ensure Git ignores `.enf/` and tracks no files in it.
Add `/.enf/` to `.gitignore` if needed.

List names only. Use `test -s .enf/NAME` to check for a nonempty file.
Never inspect, print or log values or ask for them in chat.

Never overwrite a secret. Use secure file delivery for missing values when available.
Otherwise, create empty files (`0600`) in `.enf/` (`0700`) using an operation that fails if the file exists.
Ask the user to fill the empty files locally.
