---
name: preview
description: Use when the user types /preview.
disable-model-invocation: true
---

# Preview

## Start the app

Run the requested PR or branch. Otherwise, use the current worktree including local edits.
Use the repo's preview or test setup with a separate database.
Never change production or shared data. Simulate external calls such as email and payments.

Keep the app and its services running after the session ends.

## Prepare the test

Leave the action under test to the user. Skip setup that hides or bypasses it.
For features that require sign-in, create a temporary test account with the correct role and workspace.
Add realistic sample data.

| User action            | Setup                                                                        |
| ---------------------- | ---------------------------------------------------------------------------- |
| Edit an issue          | Link to an issue the test account can edit.                                  |
| Create the first issue | Leave the project empty.                                                     |
| Register an account    | Leave the email address unused. Provide a test inbox for email verification. |

## Connect through Tailscale

Check Tailscale Serve routes and choose free ports.
Use `tailscale serve --bg --https=<port> http://127.0.0.1:<app-port>` for private HTTPS. Never use Funnel.
Set the exact Tailscale origin, including the port, for the app, API and sign-in redirects.

## Check the preview

Open each Tailscale link in a fresh browser session, using the test account if needed.
Check the build, styles, fonts and feature data. Confirm the user can reach the action.

Use separate test data for checks that change the user's starting state.
If blocked, report the failure and any untested steps.

Lead with the direct feature URL (including the port) and any required test username and password.
Describe the first action and any simulated data or services.
