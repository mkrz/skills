---
name: product-design
description: Use when designing, building, changing or reviewing product UI, including dashboards, forms, tables, settings and labels.
---

# Product Design

## Start With the Task

Follow the brief. Reuse the product's components and layout conventions. Match nearby screens for small edits. Use the layout defaults below where conventions are missing.

Design the main task with realistic data before adding navigation. Keep actions and context together. For example, show the ticket while the user replies.

## Set the Hierarchy

Reuse scales for type, spacing, color and shadows. Reduce the weight or contrast of competing titles and icons before enlarging the main content. Keep supporting text legible.

Name actions in the user's words. Rank them by task. Emphasize "Send Invoice" over "Save Draft". Offer undo for reversible actions. Confirm permanent deletion. Give "Delete Invoice" prominence only in that dialog.

State changes in words ("Down 8%"). Color and icons can reinforce the message. Try dark text on a light tint for notices. Use shadows for raised elements like menus. Use motion to show changes. Respect reduced motion.

## Layout and Data

Leave more space between groups than within them. Keep each label closest to its input. Try spacing before cards or dividers. Number only real sequences. Align mixed text sizes on a shared baseline.

Let tables expand. Limit the width of short forms. On small screens, reduce large headings and gaps first. Keep comparison columns together. Allow horizontal scrolling before hiding data users need.

Write values in context ("3 open issues", "Paid on 12 March"). Skip decorative pills. Use labeled pairs when users look up specific fields, as in a record inspector. Keep form labels and table headers.

Right-align amounts with tabular digits and aligned decimals. Group related details, such as email below a name, unless users compare or sort them separately.

## Text and Case

Use Title Case for English labels you add or reword, even beside sentence-case controls. Only an explicit casing request overrides this rule. Leave other labels unchanged.

This includes short commands, headings, buttons, tabs, standalone links, menu items, field labels, table headers, badges and notification titles.

Capitalize the first and last words. In between, lowercase articles, coordinating conjunctions, prepositions and infinitive markers ("Add to Cart", "Click to Copy"). Capitalize all other words, including verb particles ("Sign In to Your Account", "Turn On Alerts").

Preserve names, acronyms, identifiers and user data. Set case in the text. Do not change it with CSS. Avoid small, widely spaced uppercase labels.

Use sentence case for body copy, hints, placeholders, errors and feedback sentences. Keep the same verb across the button ("Send Mail"), notification title ("Mail Sent") and message ("Your mail was sent.").

## Forms and States

Use modals for short, self-contained tasks and side panels when users need the underlying record. Give complex or multi-step forms their own page. Reserve inline entry for simple or repeated additions like tags and invoice lines.

Match empty states to the cause. Before the first invoice, show "Create Invoice" and omit filters. For filtered results with no matches, keep the filters and offer "Clear Filters".

Omit unsupported actions. Explain what enables a disabled action. Show pending requests and prevent duplicate submissions. Offer a retry after load failures. Preserve input on failure. Explain corrections beside invalid fields.

Give icon buttons accessible names. Keep focus inside open modals. Support Escape and return focus to the trigger on close.

## Verify

Verify changes with `prove-it`. Ask its subagent to complete the task on mobile and by keyboard on desktop. Have it check each new or reworded label on screen, especially the case of prepositions and verb particles.

Flag unnecessary view switches and hard-to-find actions. Test error recovery and reload to check saved data where applicable. Check crowded views and long values for clipping, overlap and misalignment. Check contrast and visible focus.

If the result is `NOT PROVEN`, fix the issues and retry once. If proof still fails, stop and show the user.
