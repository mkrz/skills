---
name: product-design
description: Design, build or review working apps, dashboards, tools and in-product workflows, including public tools, onboarding, account management, forms, tables and settings. Invoke only when explicitly requested.
disable-model-invocation: true
---

# Product Design

Use this skill when someone is using the product to get work done. A public dashboard, an invoice editor and a subscriber changing plans all belong here. The page promoting the dashboard, public pricing and the initial purchase belong to `marketing-design`. On mixed pages, apply this skill to the working product. Use `marketing-design` only if the user explicitly requests it too.

Approach every screen as a product design lead building a tool people rely on for real work. Start with the decision someone has to make. “Which invoices still need a reminder?” tells you what to put on the screen, what belongs together and what you can afford to leave out.

Make the decision possible with real content. Then try to break it. Give two invoices the same client and total. Let a name wrap. Simulate a lost connection halfway through a save. If someone can now act on the wrong record or lose their work, you’ve found a design problem.

## Start with the Workflow and Respect Working Code

### Build the Core Task First

Start with one complete path through the product. For flight search, lay out the trip, dates, search and results before deciding where navigation goes. Keep the information people need to consult in view while they work. Only offer actions the product supports. Ask for clarification when the answer would change the workflow or outcome.

- **Don't.** Start an invoice app by styling an empty shell full of placeholder sidebar links.
- **Do.** Build the invoice editor first with realistic client names, line items, a total and “Send Invoice”.
- **Don't.** Make a reply composer look like it accepts attachments before file upload works.
- **Do.** Ship the working reply flow. Add the attachment control when someone can actually send a file.

### Build with the Product’s Component Library

Before you build a screen, find out what the project already provides: a component library, a design system, theme tokens. Read its components and use them for every control they cover. A select, an input, a switch, a dialog and a button from the library already match the product’s look, focus style and keyboard behavior. Write a new component only for something the library lacks, and build it from the library’s parts and tokens.

Style with the project’s tokens and utilities. A new stylesheet that restyles form controls, or a private set of color variables, means the screen has left the design system.

This also holds when you migrate or rewrite an interface. The source app shows what the screen has to do. The target project decides which components build it. Carry over behavior and content. Leave the old markup, class names and CSS behind.

- **Don't.** Write a raw `<select>` or `<input>` and style it yourself in a project that ships `Select` and `Input` components.
- **Do.** Use the project’s `Select`, `Input`, `Switch` and `Label`, and keep their default look.
- **Don't.** Port the old app’s field components and stylesheet into the new project and arrange a new layout around them.
- **Do.** Rebuild each field with the target library and delete the old styles.
- **Don't.** Add `--panel` and `--line` variables next to a theme that already has `--card` and `--border`.
- **Do.** Use the theme’s tokens. If one is missing, say so and add it to the theme, not to the screen.

### Preserve Working Code and Fix Harm in Scope

Reuse the product’s components, terminology, spacing, action order and keyboard conventions. Keep working patterns unless the brief calls for a change or you can demonstrate a problem with the task. When the brief asks for a rewrite or a redesign, the old screens stop being a pattern to preserve: keep what they let people do, not how they are built. Fix that problem at the smallest useful scope. Report unrelated defects separately.

- **Don't.** Move a working sticky “Save” bar while adding “Tax ID” to an existing billing form, or leave the new “Tax ID” field without a persistent linked label.
- **Do.** Keep the working sticky “Save” bar in place, and give “Tax ID” a persistent linked label matching the form's styling.
- **Don't.** Leave a “Tax ID” validation error covered by the sticky bar, or sweep unrelated billing inputs and an untouched Notifications tab into the same edit.
- **Do.** Fix only the defects that block entering and saving “Tax ID”, and report unrelated unlabeled inputs or a broken Notifications tab separately.

### Preserve the Way Back

When someone opens a record from a list, preserve the search, filters, sort order and place in the results. After an edit, reflect the change. If the record no longer matches the filter, explain where it went and leave focus at a useful point.

- **Don't.** Return an agent to the first of 2,000 tickets after they close one on page eight.
- **Do.** Return to the same filtered queue, announce the closure and focus the next available ticket.

## Put Key Information First

### Quiet Competing Chrome First

Ask what someone should notice first. If the most prominent things are navigation, repeated controls or section borders, try reducing their emphasis before enlarging the content. Keep controls recognizable and secondary text legible. Check the whole screen again with real data.

- **Don't.** Give every “View All” button more prominence than the overdue amount it refers to.
- **Do.** Let the amount lead and keep each “View All” action visibly associated with its metric.

### Separate Document Structure from Visual Emphasis

Choose heading levels for the document outline. Set their visual emphasis according to the job they do. A page title can orient the reader while a balance, a warning or the next field carries the most weight.

Try weight, position and spacing before pushing text sizes further apart. Look at the combined effect. If every row has a large status marker, see whether you can still pick out the one that needs attention.

- **Don't.** Choose a lower heading level just to shrink “Manage Account”.
- **Do.** Keep the page title as the main heading. Style it separately so the overdue total can lead visually.
- **Don't.** Make the current destination stand out by fading the other links until they look unavailable.
- **Do.** Keep every destination legible. Distinguish the current one visibly and expose it with `aria-current` where appropriate.

### Match Label Emphasis to How People Scan

Read-only values need enough context to identify them. An email address can explain itself. Two addresses side by side may need “Billing” and “Shipping”. Keep form labels visible throughout entry.

On an overview, people may scan amounts first. On a specification sheet, they look for “Depth” before reading “7.6 mm”. Give the search term enough emphasis to find it. Keep the value and unit together.

- **Don't.** Repeat “Email” on every directory row when the column heading already identifies it.
- **Do.** Use one associated column header. Restore the label if the layout removes that context.
- **Don't.** Show “12” beside a product when it could mean stock, pack size or quantity ordered.
- **Do.** Write “12 left in stock”. Keep “Quantity ordered” next to the editable field.

### Keep Similar Records Distinguishable

Try realistic duplicates. If the first words are identical, preserve the part of the name that differs. Make the full value available by keyboard and touch when space requires truncation.

- **Don't.** Render both destinations as “Production / Europe / …” in a deployment picker.
- **Do.** Keep the region or unique suffix visible before selection and repeat it in the confirmation.

## Shape Space, Layout and Typography

### Group with Space and Constrained Scales

When spacing shows which elements belong together, leave more space between groups than inside each one. Keep a heading with its first paragraph, a label with its field and a correction with the field it describes. Wrapped list items need to remain distinct from the next item.

Reuse the product’s spacing and type scales. Compare neighboring steps in context. Before adding a border, check whether proximity and alignment already show the relationship. Keep boundaries that identify a control or separate actions with different scopes.

- **Don't.** Leave a label halfway between two inputs, or detach it when the previous field gains an error.
- **Do.** Lay out label, hint, input and error as a group. Put the larger gap between groups.
- **Don't.** Increase row padding until the two records an operator compares no longer fit together.
- **Do.** Choose density with the real comparison in view. Recheck target size and focus at the tighter spacing.

### Size Regions to Content

A sidebar needs enough width for its destinations. A short form needs a maximum width. A working table may need all the remaining space. Let those regions resize independently. Change the layout where the content starts to collide, including between familiar device widths.

On a wide settings page, section guidance can sit beside its fields. When that becomes cramped, move the guidance above its own group. Check the reading and tab order after the change.

- **Don't.** Stretch a verification code field across a wide monitor or squeeze it between two buttons on a phone.
- **Do.** Size it for the expected code. Stack the actions when they start to crowd the field.

### Format Text for Effortless Reading

Set paragraph width independently of nearby tables and images. For sustained Latin-script reading, try 45–75 characters per line as a starting point. Check it with the actual typeface, language and viewport. Tune line height for the line length. Give wrapped headings and body text separate settings.

Align mixed text sizes on a shared baseline when they form one line. Follow the language’s reading direction for prose. Recheck wrapping after a font change, with fallback fonts and with longer translations. Reserve numbering for an actual order, rank or sequence.

- **Don't.** Scale an entire desktop page down to make a long headline fit a phone.
- **Do.** Adjust the heading and surrounding space independently. Keep the body readable and the next action reachable.
- **Don't.** Set a fixed two-line height that clips the end of a translated warning.
- **Do.** Let the warning grow and move the content below it. Verify the last line at 200% text size.

## Rank, Place and Confirm Actions

### Rank Actions by Importance

Rank actions by their role in the current task. A rarely used action like “Recover Account” can be the whole reason for a screen. When several actions compete, make the next step apparent and keep alternatives discoverable. A monitoring view may have no primary action.

- **Don't.** Make “Cancel Subscription” compete with “Save Changes” on a profile form.
- **Do.** Keep cancellation in Billing. Give it clear emphasis when the person is reviewing a cancellation.

### Group Actions by Scope and Protect Order

Before placing a button, decide what it affects. Is it one row, a selection, a section or the entire form?

Join the existing action group when it covers the same scope. Place a new local action beside the thing it changes. Separate whole-form actions from the last field group. Preserve the product’s working placement and order, including sticky actions that stay clear of content.

Use links for navigation and buttons for operations. Keep independent actions separate in the markup. Put essential actions in view or behind a visible trigger usable by keyboard, touch and pointer. When controls stack, tab through them in both directions. Fix any jump that breaks the sequence of the task.

- **Don't.** Float “Update Card” beside the page title or add a second toolbar for “Export CSV”.
- **Do.** Keep “Update Card” with the payment method and put “Export CSV” in the table’s toolbar.
- **Don't.** Put a Delete button inside a linked row or reveal it only on hover.
- **Do.** Make the record link and action menu siblings. Give repeated actions names that identify the record.

### Make Bulk Selection Explicit

Distinguish the current page, all matching results and individually selected records. Show the total affected count, including selections outside the viewport. Keep selection attached to record identities through sorting and refreshes. If a filter changes the affected set, make that change visible before the action runs.

- **Don't.** Let “Select All” silently expand from 25 visible invoices to 418 matching invoices.
- **Do.** Say “25 invoices selected” and offer “Select all 418 matches”. Reflect the final count in “Send 418 reminders”.

### Match Friction to Recovery Cost

Let “Cancel” dismiss an edit. Spell out “Cancel Subscription” when the action ends a service. Decide how much confirmation to ask for by considering the cost of a mistake and the effort to reverse it.

Offer Undo when the product can restore the previous state. If Undo expires, keep an accessible recovery path where possible. Before an irreversible change, show the target and consequence, let people correct mistakes and name the action explicitly. For a destructive confirmation, prefer initial focus on the safe exit.

- **Don't.** Interrupt someone with a blocking modal every time they archive a support thread or remove a tag.
- **Do.** Archive the thread, offer “Undo” and keep it available in the archive.
- **Don't.** Ask “Are you sure?” with “Yes” when deleting a workspace.
- **Do.** Name the workspace and the data that will be lost. Offer “Keep Workspace” and “Delete Workspace”.

## Choose Containers, Build Forms and Handle States

### Match Containers to Task Length and Context

Choose the container by what people need to see and do while working. Repeated entries often belong inline. A side panel can keep a record in view. A modal suits a brief decision that must be resolved before continuing. Give long workflows enough room for navigation, corrections and review.

Name each modal. Move focus inside, keep Tab and Shift+Tab within it, make the background inert and support Escape and a visible close action. Keep long content reachable. Return focus to the trigger or a logical successor if it disappeared.

- **Don't.** Route a support agent to a separate page to edit ticket metadata while hiding the customer thread.
- **Do.** Open ticket metadata in a side panel beside the support thread.
- **Don't.** Send a quick “Delete Invoice” confirmation to a separate page, or cram a twelve-field billing and tax workflow into a narrow modal.
- **Do.** Confirm “Delete Invoice” in a modal dialog, and build multi-section Account Settings or tax workflows as a full page.

### Design Scannable Fields and Clear Choices

Group related fields under a meaningful heading. Keep labels visible and programmatically linked. Put required formats, limits and units where people see them before typing. Size inputs for plausible answers and let longer valid values remain editable.

Choose controls by the decision. A searchable list can help someone find a known country. When people need to compare plans, expose the differences together. Use the product’s own control for each choice. Where the project has no component library, use a native control before you build a custom one. Give a choice group a shared question, each option a label and the selection a visible and programmatic state.

- **Don't.** Replace field labels with placeholders that vanish as soon as someone types.
- **Do.** Give every field a persistent, programmatically linked label that stays visible while typing.
- **Don't.** Hide three plans in a dropdown that reveals each price only after selection.
- **Do.** Show quota, price and billing period together for each plan. Align prices when options stack. If billed annually, show the amount due today.

### Remove Avoidable Entry Errors

Offer to reuse information already entered in the same flow. Ask again only when it’s essential, needed for security or the answer is no longer valid. Preserve answers when someone goes back to revise one step. Recheck dependent values after the change.

Match input semantics to the data. Use numeric inputs for quantities people can increment. Treat digit strings with meaningful leading zeros as text. Support autofill, password managers and pasting a complete verification code.

- **Don't.** Turn account number `0042` into `42` when a person leaves the field.
- **Do.** Preserve `0042` through entry, saving and display. Test paste as well as typing.
- **Don't.** Ask someone to retype a delivery address for billing or keep an outdated shipping price after the destination changes.
- **Do.** Offer “Use delivery address” for billing. Recalculate shipping when the destination changes and keep unrelated answers.

### Validate, Preserve Input and Announce Outcomes

Check native and product-specific constraints before submission. Keep entered values on failure where safe. Identify each invalid field in text, explain the correction and associate it with the field. On submit, bring the first invalid field or a linked error summary into focus. Keep both error and focus clear of sticky bars.

Show progress while saving. Prevent duplicate submissions from taps, clicks and Enter. Announce routine results to assistive technology without stealing focus. Explain an unavailable action beside the control when the person can do something to enable it.

- **Don't.** Reject a form with “Invalid input” and clear the other fields.
- **Do.** Keep the draft and show “End date must be on or after 12 May” beside End Date. Link the summary to that field.
- **Don't.** Put the only confirmation behind a sticky footer or move focus away from the next field on every autosave.
- **Do.** Keep the save state in view and announce meaningful changes without interrupting entry.

### Distinguish Failure from an Unknown Result

A timeout can mean the server processed the request and the reply never arrived. Check the saved state or use the service’s safe retry mechanism before repeating an operation with side effects. For a partial result, distinguish successful, failed and unresolved items. Only retry items known to be safe.

- **Don't.** Offer “Send Again” immediately after a timeout or resend all 25 reminders when two failed.
- **Do.** Check delivery status. If the service confirms 23 sent and two failed, identify the two and offer “Retry 2 Failed Reminders” when safe.

### Design Empty, Filtered and Failed States

Ask why the screen has no rows. Show only actions that fit the actual state and the person’s permissions.

- **Loading.** Indicate that results are pending. Keep unknown totals distinct from zero.
- **First use.** Explain what belongs here. Offer creation if permitted and omit controls that have nothing to act on.
- **Zero matches.** Keep the query and filters editable. Offer a way to clear them.
- **Caught up.** Confirm that the queue is clear. A finished task needs no creation prompt.
- **Load failure.** Name what could not load and offer a retry. If previous data stays visible, identify when it was last updated.

- **Don't.** Show “No invoices yet” while a search is active or “$0 overdue” when the request fails.
- **Do.** Show “No invoices match Acme” with the filter intact, or “Couldn’t load the overdue total” with a retry.

## Make Data Easy to Scan and Compare

### Choose Summaries or Tables by Task

Use a summary for a quick check and a table when people compare records across attributes. Give each total a scope, unit and time period wherever they could be ambiguous. Make the underlying records reachable when someone needs to act on the total.

Associate cells with their row and column headers. Keep independently sortable or comparable fields in separate columns. A client’s email can sit below their name if it serves only to identify them. Right-align comparable amounts, use tabular digits where available and align decimal places where precision matters. Keep identifiers intact.

- **Don't.** Make “12 overdue” open an unfiltered list of every invoice.
- **Do.** Carry the same account, date range and overdue filter into the results. Verify the count against those records.
- **Don't.** Mix currencies in a single unlabeled total or bury an independently sortable due date under a name.
- **Do.** Identify currencies, explain any conversion and give Due Date its own column when people sort by it.

### Keep the Display and the Data in Agreement

Sort on the underlying value. Expose the sort key and direction visually and programmatically. Make exact dates available alongside relative dates where timing matters. Label the time zone when it can change a decision.

When values update during a search, keep the query, displayed results and result count in sync. A late response for an earlier query must never replace newer results.

- **Don't.** Sort “$100” before “$20” in ascending order or sort dates by month name.
- **Do.** Sort numbers numerically and dates chronologically. Test across a digit boundary and a year boundary.
- **Don't.** Leave “Acme” in the search box while showing results for “Ac” because that request finished last.
- **Do.** Discard the stale response. Update the rows and count together for “Acme”.

### Show What a Change Means

Name the comparison period and baseline. Keep missing observations distinct from measured zero. When comparing magnitudes with bars, use a common zero baseline and place the relevant bars together. Provide exact values when the decision requires them.

- **Don't.** Show “Up 5%” when the rate moved from 20% to 25%.
- **Do.** Say “Up 5 percentage points” or “Up 25% relative to last month”, whichever answers the question.

### Adapt Tables to Narrow Phones

Keep the information needed for the mobile task. An invoice overview can put supporting dates in a detail view. An order audit needs quantity, unit price and subtotal together. When a table genuinely needs two dimensions, give the table its own keyboard-accessible scroll area, signal overflow and keep the row identity clear.

- **Don't.** Squeeze six columns into unreadable fragments or reduce Pending and Overdue to indistinguishable dots.
- **Do.** Keep client, amount and explicit status in the overview. Retain the comparison columns in the audit and make secondary details reachable.

## Use Color, Depth, Media and Motion

### Build Cohesive, Accessible Color Palettes

Reuse the product’s styles for equivalent states. Check combinations in every supported theme. Can you tell which row is selected when keyboard focus moves to another row? Measure contrast over the actual background, including gradients, photos and overlays.

For web UI, apply WCAG 2.2 AA contrast minimums and their exceptions. Ordinary text needs 4.5:1. Large text needs 3:1, starting at 18 pt regular or 14 pt bold, or equivalent. Required visual cues for controls, states and graphics need 3:1 against adjacent colors. Color alone must never carry meaning.

- **Don't.** Treat 18 px regular text as large text or check a translucent label against a palette swatch.
- **Do.** Check 18 px regular text at 4.5:1 against the background it actually sits on, including the lowest-contrast crop.
- **Don't.** Require a reader to distinguish chart series, invalid inputs or selected plans by hue alone.
- **Do.** Keep each distinction visible without hue. Expose selection and invalid states to assistive technology.

### Convey Depth to Fit the Interface

Keep the active layer and its trigger identifiable. A menu belongs to the control that opened it. A modal suspends work behind it. Use the product’s existing treatment for each. Test menus, pickers and dialogs at the edges of their containers. Keep every option reachable when the viewport shrinks, the keyboard opens or the surrounding page scrolls.

- **Don't.** Let the last row’s menu open below the scroll area where its final action is clipped.
- **Do.** Reposition or constrain the menu to the available space. Verify the last option with touch and keyboard.

### Respect Intended Scale for Icons, Photos and Motion

Judge graphics at the size people see. Give controls without visible text an accessible name. Keep decorative graphics out of the accessibility tree. Preserve the subject of uploaded media across crops. If the task depends on reading a screenshot or document, provide a legible view of the relevant region. Keep essential information available as text.

Respect reduced motion. A person who skips an animation should still see the resulting state. For dragging, provide a single-pointer alternative unless dragging is essential. Support keyboard operation too.

- **Don't.** Crop the total from an uploaded receipt or shrink a full desktop screenshot until the instruction is illegible.
- **Do.** Offer the complete receipt and show the relevant part of the screenshot at a readable scale.
- **Don't.** Make dragging the only way to reorder items or animation the only indication that a move succeeded.
- **Do.** Offer “Move up” and “Move down” where appropriate. Keep focus on the moved item and announce its new position.

## Write Clear Product Copy, Labels and Errors

### Name Actions and Errors Directly

Use the words people use for the task. Keep the same name for the same action throughout the flow. Describe the outcome the system can confirm. For errors, identify the problem and give a correction the person can actually make.

- **Don't.** Label a billing button “Submit”, a settings tab “Webhook Config” or a confirmation button “OK” or “Yes”.
- **Do.** Label the action “Send Invoice”, the tab “Notification Settings” and the confirmation “Delete Invoice” when those are the actual outcomes.
- **Don't.** Follow a “Send Mail” button with “Operation completed successfully.”
- **Do.** Confirm “Mail sent” once sending succeeds. If the service only queued the message, say “Queued for sending”.
- **Don't.** Leave someone with “Invalid input” or “Error 422” and no way to tell which field needs attention.
- **Do.** Give the correction where it can be made. For example, “Enter an email address like name@company.com”.

### Match Product Language and Verify the Copy

Follow existing casing and localization conventions. Preserve proper names, identifiers and user data. Check helper text against the product’s actual behavior. A reused label can misstate who sees a field, when a plan renews or what a button changes.

- **Don't.** Copy a public profile warning into private billing settings.
- **Do.** Verify who can see the details. State the actual audience when it affects what someone enters.

## Verify

Verify UI changes with `prove-it` when available. Run the changed workflow with realistic data on desktop and a narrow screen. Check the relevant failure paths in a safe test environment. Keep verification scoped to the task.

- **Layout.** Test long labels, similar records, missing values and wrapped errors. Check intermediate widths. For vertically scrolling web pages, test reflow at 320 CSS pixels wide. Check 200% text resizing separately. Keep two-dimensional scrolling local to content that needs it.
- **Text.** Where applicable, test all four WCAG spacing overrides together. Set line height to 1.5 times the font size, space after paragraphs to 2em, letter spacing to 0.12em and word spacing to 0.16em. Check for clipping and lost functionality.
- **Interaction.** Complete the task with keyboard and touch. Check Enter, Escape, visible focus, modal scrolling and focus restoration. Check the actual pointer target against 24 × 24 CSS pixels or a valid WCAG 2.2 AA exception, including sufficient spacing.
- **Components.** Search the changed code for raw form elements, new global styles and new color variables. Each one needs a reason the project’s library and theme could not cover.
- **Semantics.** Inspect names, roles, states, labels and error associations in the accessibility tree. Include the visible label in the accessible name. Check that interactive controls are separate.
- **Outcomes.** Try a failed submission, correction and retry. Check for duplicate effects. Reload to verify persistence. Confirm that selection, totals, status and feedback describe the same records.

For a finding, give the steps, observed behavior, user impact and smallest useful fix. Distinguish a measured defect from a hypothesis. Claims about faster completion or fewer errors need data from the task. Fix blockers in scope and rerun the failing steps. Report what remains `NOT PROVEN` and why.
