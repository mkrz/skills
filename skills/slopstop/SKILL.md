---
name: slopstop
description: Use when designing, building, changing or reviewing any UI.
---

# Slopstop

## Design for the Task

Let the user's task determine the layout. Follow the brief and the product's design system. For small changes, match the surrounding UI.

For new screens and redesigns, work with realistic content. Keep the information users need for a decision in view together. Align amounts when matching payments to invoices. Show the reported issue beside the reply editor when answering a support ticket.

Put actions beside what they affect. Keep dense views where they help users scan or compare. Use type, spacing and alignment to show what matters first and what belongs together. Add cards or dividers only where they clarify a grouping. Number steps only when order matters.

Choose type and color that fit the product. Use motion to show what changed after an action. Respect reduced motion.

## Text and Case

Use Title Case for short UI labels (titles, sublines, buttons, links, tabs, menu items, form labels, table headers, badges and notifications). Keep short articles, conjunctions and prepositions lowercase unless first or last ("Sign In to Your Account", "Terms of Service").

Use sentence case for body copy (paragraphs, descriptions, helper text, error messages and full sentences). Keep brand names, code identifiers and user data as written.

Do not use small, letter-spaced, uppercase caplines.

Use the user's vocabulary. Name actions by their result ("Send Invoice") and keep the wording through confirmation ("Invoice sent."). Cut copy that repeats what the controls already say.

Give empty states a next step. Tell users what went wrong and how to fix it.

## Values and Forms

Write values so they read on their own beside what they describe ("3 open issues", "Paid on 12 March", "Synced 5 minutes ago"). Replace `Label: value` pairs, key-value grids and decorative pills with position, typography and grouping. Color and icons only reinforce the words. Multi-record tables keep their column headers.

Put multi-field create flows in a modal, or on a separate page if large or multi-step. Do not add an inline dropdown and Add button to a list or detail view. Use inline entry only for rapid repeated items or single-field composers (e.g. tags, line items or comments).

## Verify

Verify UI changes with the `prove-it` skill. Ask its subagent to check the rules above plus broken layout, clipped or overlapping text, wrong states, edge alignment, contrast and visible keyboard focus.

For new screens and redesigns, ask it to flag where users have to switch views to compare values or hunt for the next action.

If it returns `NOT PROVEN`, fix the issues and run `prove-it` once more. If it still fails, stop and show the user.
