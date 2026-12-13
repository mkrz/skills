---
name: preview
description: Use when the user invokes /preview to try the app or a feature themselves.
disable-model-invocation: true
---

# Preview

Leave the app running on the user's tailnet with a direct link to the first step they want to test.

Run the requested PR or branch. Otherwise use the current worktree including local edits.
Use the repo's preview or test setup with an isolated database. Keep production and shared data untouched.
Install dependencies, run migrations and start the services the feature needs. Sandbox external effects such as mail and payments.

## Prepare the starting state

Identify the action the user wants to take. Set up its prerequisites and leave that action to them.
For a signed-in feature, create a disposable account with the right role and workspace.
Seed realistic examples the user can interact with. Skip any setup that would bypass or hide the behavior under test.

- To edit an issue, give them an editable issue and link to it.
- To create the first issue, give them an empty project.
- To test signup, leave the email unused and give them access to the test inbox if verification is required.

## Share and check

Check existing listeners and Tailscale Serve routes. Use free ports and leave other services alone.
Use `tailscale serve --bg --https=<port> http://127.0.0.1:<app-port>` for private HTTPS. Never use Funnel.
Configure the app, API and sign-in redirects for the exact tailnet origin including the port.
Run the whole stack under a supervisor or detached from the session so it survives the turn.

Open each link in a fresh browser session through Tailscale. Sign in with the preview account when needed.
Check that the intended build, styles, fonts and feature data load. Confirm the user can reach the action.
Use separate disposable data for checks that would consume an invitation, complete onboarding or change the starting state.
Fix setup failures and retry. If blocked, say what failed and what remains untested.

Lead with the clickable feature URL including the port. Give the preview username and password when needed.
Say what to try first and which data or services are simulated.
Include how to stop just this preview.
