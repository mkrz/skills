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

Leave the action under test to the user.
If sign-in is required, create a temporary test account with the correct role and workspace.
Add realistic sample data. Skip any setup that would hide or bypass the action.

| User action            | Setup                                                                        |
| ---------------------- | ---------------------------------------------------------------------------- |
| Edit an issue          | Link to an issue the test account can edit.                                  |
| Create the first issue | Leave the project empty.                                                     |
| Register an account    | Leave the email address unused. Provide a test inbox for email verification. |

## Connect through Tailscale

Check Tailscale Serve routes and ports. Use free ports.
Use `tailscale serve --bg --https=<port> http://127.0.0.1:<app-port>` for private HTTPS. Never use Funnel.
Set the exact Tailscale origin, including the port, for the app, API and sign-in redirects.

## Check the preview

Open each Tailscale link in a fresh browser session. Use the test account if required.
Check the build, styles, fonts and feature data. Confirm the user can reach the action.

Use separate test data if a check would change the user's starting state.
If blocked, report the failure and any untested steps.

Start your reply with the direct feature link, including the port. Include the test username and password if required.
Describe the first action and any simulated data or services.
