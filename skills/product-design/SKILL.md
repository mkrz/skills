---
name: product-design
description: Use when designing, building, changing or reviewing product screens, workflows, actions, forms, dialogs, side panels, dashboards, tables, settings, empty states, error flows and product labels.
---

# Product Design

Approach every screen as a product design lead building a tool people rely on for real work. Users arrive with a concrete job, limited attention and real stakes when they misread a number or click the wrong control. Every layout choice, label, contrast shift and interaction should make their next decision faster and safer.

Generic software defaults creep in whenever you style on autopilot. Watch for walls of identical bordered cards under uniform soft shadows and database dumps printed as flat label-value pairs. Watch for toolbars where green and red buttons shout over each other, inputs stretched across wide monitors, empty tables framed by dead filter bars and copy like "Submit" or "Error 422". Each pattern adds visual noise while hiding what actually matters.

Work in deliberate passes. Shape the workflow, grouping and hierarchy in grayscale before tuning color, depth and surface polish. Judge every finished state with realistic data on both a desktop screen and a narrow phone, then strip away any line, box or label that fails to earn its space.

## Start with the Workflow and Respect Working Code

### Build the Core Task First

Before you draw a top bar, sidebar or brand slot, ask what the user came to finish. Build that workflow first with realistic content, then shape navigation around the views people actually switch between. For flight search, start with departure city, destination city, departure date, return date and a "Search Flights" button. Once real workflows exist, deciding between a top navigation bar and a sidebar becomes obvious.

Ship the smallest version that solves the job cleanly, working in short cycles against real software. Static mockups hide edge cases like a 2,000-row list or a long street address. Leave unbuilt promises out of the interface. If a comment composer has no file upload backend yet, omit the attachment tray and ship comments today. Keep working context in view while people act, such as keeping a customer ticket thread visible beside the support reply box. Ask the user an open question only when the answer changes product behavior or outcome.

- **Don't.** Start an invoice app by styling an empty shell full of placeholder sidebar links.
- **Do.** Build the invoice editor first with realistic client names, line items, a total and "Send Invoice".
- **Don't.** Send a support agent to a separate priority screen that hides the customer thread, or show a disabled attachment button before file upload exists.
- **Do.** Keep the support thread visible beside the priority controls, and omit the attachment button until upload works.

### Preserve Working Code and Fix Harm in Scope

When you enter an existing application, reuse its brand, working components and layout grammar. Existing UI that differs from your preferred default needs no change unless the user asks for one or the pattern causes real harm by blocking the task, hiding choices or inviting errors. Apply this rule to placement, order and styling.

Judge the boundary between taste and harm carefully. Suppose you are asked to add a "Tax ID" field to an existing billing page that already has a working sticky "Save" bar anchored at the top right or bottom edge. Even if you prefer non-sticky form footers on greenfield screens, that sticky "Save" bar works, matches the rest of the product and stays clear of focus. Preserve its placement, order and styling.

Real harm looks different because it blocks the requested task or invites errors. Suppose you are adding "Tax ID" to that billing form and equal spacing obscures which input belongs to the new "Tax ID" label. Or suppose the sticky bar covers its validation error, or a bright red "Cancel Subscription" button sits right beside "Save Changes" where users risk clicking it while saving tax details. Fix only the existing defects that block or harm this task, even when other settings pages share the same old mistake. Leave unrelated fields, screens and out-of-scope defects untouched, and report them separately so nothing drifts silently. In design reviews, state the exact user impact and the smallest fix that removes it.

- **Don't.** Move a working sticky "Save" bar while adding "Tax ID" to an existing billing form, or leave the new "Tax ID" field without a persistent linked label.
- **Do.** Keep the working sticky "Save" bar in place, and give "Tax ID" a persistent linked label matching the form's styling.
- **Don't.** Leave a "Tax ID" validation error covered by the sticky bar, or sweep unrelated billing inputs and an untouched Notifications tab into the same edit.
- **Do.** Fix only the defects that block entering and saving "Tax ID", and report unrelated unlabeled inputs or a broken Notifications tab separately.

## Put Key Information First

### Quiet Competing Chrome First

When the numbers or controls that matter most fade into the screen, ask whether the primary data is too quiet or the surrounding chrome is too loud. Enlarging the main content rarely fixes a noisy page. Lowering the weight of competing elements usually solves it in one move.

Consider an invoicing dashboard where a dark saturated header bar and heavy dark secondary buttons sit above the overview figures. The metrics vanish because the chrome steals all the contrast. One effective move on that screen is lightening the header so the overview band carries the strongest contrast. Secondary controls like "View All" then drop back into a quiet translucent dark pill that stays clickable across a subtle surface gradient without overpowering the totals. Treat that color inversion as a contextual fix for that clash, and never paste a dark blue overview band into every dashboard. On a restrained light finance app, keeping a white canvas with quiet navigation and bold dark overview figures builds the same hierarchy without adding a dark band. The same de-emphasis rescues a buried active navigation link. Soften inactive links or drop a heavy sidebar background fill so the current destination stands out cleanly.

### Separate Document Structure from Visual Emphasis

Pick semantic heading tags like `h1`, `h2` and `h3` for document outline and assistive technology, then style each title strictly by its visual role. A utility heading like "Manage Account" or a card title like "Payment Method" orients the screen while the balance, table or form below does the real work. Keep that heading modest so the primary value or controls lead.

Control hierarchy with font weight and color tone before inflating text size. Most product interfaces work cleanly with two font weights, such as regular (400 or 500 depending on the family) and bold (600 or 700). Pair them with two or three accessible text shades for primary content, secondary metadata and tertiary copy. Keep a working typographic scale intact, and add a third weight only when dense views genuinely need an intermediate tier. Skip light weights below 400 at small UI sizes where thin strokes break apart on standard displays.

Balance pixel weight across mixed elements. Solid icons fill far more ink area than nearby text strokes and pull the eye off the label, so soften solid icon color to restore balance. Thin 1px dividers behave in reverse. When a light grey rule fades away, thicken it slightly before darkening it to harsh black.

- **Don't.** Set "Manage Account" at 40px above a buried overdue total under loud header chrome.
- **Do.** Keep "Manage Account" calm and compact, quiet the header chrome and give the overdue total crisp weight.
- **Don't.** Pair pure black solid sidebar icons with washed-out labels, or darken a faint 1px divider to pure black.
- **Do.** Soften solid sidebar icons to a muted neutral so labels stay balanced, and thicken a faint divider slightly before darkening it.

### Match Label Emphasis to How People Scan

Form fields always require persistent visible labels. Read-only data follows a different rule. Ask how the reader scans the screen, because the right label treatment flips completely from one surface to another.

When format or context already identifies a value, drop the label so key information leads. On a recent invoice card or employee directory, `janedoe@example.com`, `(555) 765-4321`, `$1,240.00` and "Customer Support" beneath a person's name explain themselves. When a bare number loses meaning on its own, fold plain words straight into the value. Phrases like "12 left in stock", "3 bedrooms", "3 open issues" and "Due in 2 days" (with the exact calendar date still reachable) read faster than separate label cells.

When a screen displays several similar figures side by side, such as dashboard KPIs, keep the label present and quiet above a bold value because visitors scan the numbers first. On a dense technical specification sheet, that relationship reverses. Someone checking smartphone dimensions hunts for "Depth" or "Weight" before reading "7.6 mm". Emphasize the specification label with darker text and keep the value slightly lighter while still easy to read.

- **Don't.** Print uniform "Client", "Email", "Phone" and "Amount" label-value pairs on an invoice card or employee directory.
- **Do.** Omit self-explanatory labels on that card so the client name, `janedoe@example.com` and "$1,240.00" stand out directly.
- **Don't.** Show a bare "12" with no unit on a product row, or wash out "Depth" on a smartphone spec table.
- **Do.** Write "12 left in stock" inline, and make "Depth" darker than "7.6 mm" so readers find the attribute first.

## Shape Space, Layout and Typography

### Group with Space and Constrained Scales

Start every screen with generous white space, then tighten deliberately when the task calls for density. Calm settings pages, onboarding flows and overview dashboards scan faster with room to breathe. Dense operational workspaces like a live incident queue, trading blotter or dispatch console earn tighter rows because holding twenty records in view at once outweighs open margins. Make density an intentional product decision based on how users compare records.

Before drawing a border around a panel, ask whether wider spacing or a softer surface shift already marks the boundary. Let proximity define groups first. Always leave noticeably more space outside a group than inside it. Keep every form label tight above its own input with a wider margin below each input so nobody mistypes a value into the wrong field. Leave clear breathing room above section headings and bind supporting metadata like a date or author tight to its title. Space multi-line bullet or checklist items wider than their internal line height (starting around twice the text size and tightening for dense lists when items still stay distinct). On multi-section screens like Account, Profile, Billing and Notifications, test wider gaps or light elevation before boxing every group. A soft surface shift, such as white inputs on a light off-white canvas or an equivalent step in dark mode, often separates sections cleanly on its own.

Reuse an existing working scale for spacing, sizing, font sizes and elevation whenever it serves the interface. On greenfield work, define small, constrained scales up front so you never lose time debating between 120px and 125px. A naive linear grid fails because 4px transforms a small button yet disappears inside a 500px panel. A practical starting point is a non-linear progression where adjacent spacing stops differ by roughly a quarter, clustered closely at the small end and spreading wider as values grow. Add extra stops when dense tables or compact toolbars need them. Define font sizes in `px` or `rem` so nested components stay on scale, avoiding nested `em` multipliers that compound into off-scale fractions. Pick a candidate from your scale and compare the stops on either side until the right choice is obvious. Keep corner radius consistent across related controls so sharp square panels and overly rounded cards never clash on the same screen.

### Size Regions to Content

Give every region the width its content genuinely needs. Fluid 12-column percentages distort fixed-purpose regions. A sidebar sized to three fluid columns bloats across an ultrawide display and crushes labels on a small laptop. When an interface uses a navigation rail, give it a bounded width sized to its labels and let the main workspace flex beside it. Use a collapsible rail when narrow viewports or dense workspaces need the room.

Cap login cards, dialogs and short forms at a comfortable max width and shrink them only once the viewport drops narrower than that limit. On wide settings pages, avoid stretching inputs edge to edge just to fill space. Keep fields in a comfortably narrow stack, or split sections into two balanced columns (section title and brief helper copy on the left, inputs on the right) when that layout helps users scan a wide multi-section page, collapsing cleanly into one column on phones.

### Format Text for Effortless Reading

Choose readable UI typefaces with generous lowercase x-height and a solid set of weights. A clean neutral sans-serif or the native system stack keeps dense controls crisp, while a distinct serif or italic voice can help separate a quote or editorial callout inside release notes or an onboarding guide. If you swap typefaces, recheck sizes and weights visually because bold in one family can read much heavier than bold in another.

Long lines fatigue the eye and cause readers to skip or re-read lines when jumping back to the left edge. When space allows and prose legibility is the goal, aim for 45 to 75 characters per line (roughly 20 to 35em) as a starting point for paragraphs, help copy, release notes and incident postmortems. Keep that measure even when charts or wide tables share the same page. Narrow cards, side panels, compact hints and phones naturally run shorter. Wider technical blocks can stretch slightly when lines stay easy to track.

Tune line height to line length, font size, typeface x-height and your existing type scale. As starting points, small body copy and wide text blocks usually read well around 1.5 to 1.7 (up to 2.0 on wide lines) so eyes track back cleanly. Large multi-line headings hold together better closer to 1.0 to 1.2. Adjust whenever a typeface's metrics or a working scale call for tighter or looser leading.

Align mixed text sizes on the same horizontal line by their baseline, such as a card title beside smaller status or action text. Keep prose left-aligned in left-to-right languages, reserving center alignment for short titles or two-line blocks. Trust the typeface's built-in spacing by default, tightening tracking slightly only on wide-spaced display headlines.

Number items only when they form an actual sequence like steps, timelines or rankings. On focused security or feature checklists, replacing plain bullets with meaningful icons like checkmarks or padlocks improves scannability when the icons stay restrained. On screens where nearly every row is clickable, like a navigation rail or file list, avoid coloring every link bright blue. Make those links discoverable through layout, weight, visible cues and clear focus styles. Hover styles can reinforce an interactive row while persistent cues and focus indicators keep it obvious to keyboard and touch users.

Scale ratios down deliberately on narrow phones. Large desktop headings and wide section gaps must shrink much faster than body copy. For example, if a desktop screen pairs a 2.5x heading ratio with 18px body copy, a 1.5x to 1.7x ratio is a practical starting point on a 320px phone so titles stay readable without wrapping across five lines. Adjust that ratio to the typeface, copy length and existing responsive scale. Stack inline input-plus-button groups on phones whenever side-by-side layout crushes the text field.

- **Don't.** Stretch Account Settings inputs across a 1440px monitor with equal gaps above and below every label, and give the navigation rail an unbounded fluid percentage width.
- **Do.** Cap the Account Settings form at a comfortable width, place each label closer to its own input than the field above and size the navigation rail to its labels.
- **Don't.** Run release notes edge to edge on a wide display, keep a 2.5x desktop heading ratio on a 320px phone or number unsequenced feature cards `01`, `02`, `03`.
- **Do.** Keep release notes near 65 characters per line where space allows, scale headings down faster than body copy on a 320px phone and reserve numbers for actual sequences.

## Rank, Place and Confirm Actions

### Rank Actions by Importance

Rank every action by its importance in the current task first, then let color support that rank. Styling every save green, every edit blue and every deletion bright red turns a calm screen into a traffic light where nothing leads. Task importance matters even when an action happens rarely. On a locked-out sign-in flow or security alert, "Recover Account" happens rarely yet deserves primary emphasis because getting the user back in is the whole job.

Most screens have one solid, high-contrast primary action ("Send Invoice", "Save Changes" or "Recover Account" on a lockout screen). Secondary actions that support the task use an outline or subtle fill ("Save Draft", "Update Card", "Export CSV") so they stay clear without competing. Low-priority or off-path high-impact actions on a broader page ("Cancel Subscription", "Reset Defaults") belong as real button elements styled like quiet text links. That keeps their click behavior semantic while keeping them out of the way of the main task.

### Group Actions by Scope and Protect Order

Every action should tell the user at a glance what slice of data it changes. Ask two questions before placing any button. Which scope does it act on, and does a working action group for that scope already exist?

For section-scoped actions on an existing screen, look first for the existing working group that governs that scope. That might be a card header toolbar or a token row's action cluster. Join that group while matching its placement, order and styling. When no group exists for that scope, place the action directly beside the relevant content it modifies. Put "Revoke Key" right next to its API token, keep "Cancel Subscription" inside the Billing section and keep "Update Card" directly beside the masked card number and expiry date.

Choose the lightest visual grouping that makes that scope unmistakable. On a sprawling account settings page, tucking card number, muted expiry and "Update Card" inside a recessed surface well keeps that row unified without adding a bright white card that competes with primary buttons. Treat that inset well as one option for a dense multi-section page, and never paste inset wells into every form. On a simpler screen or compact list, clean proximity, a soft row surface or a light container achieves the same clarity with less chrome.

When a product already has a working pattern for whole-form or dialog actions, including a working sticky "Save" bar, preserve its placement, order and styling on existing screens and reuse it for new forms and dialogs. When no working pattern fits in a left-to-right layout, place whole-form actions below all fields after a clear gap or horizontal divider. That signals cleanly that "Save Changes" and "Cancel" apply to the entire form once the user reaches the end, keeping them separate from the last checkbox section. In that default layout, place "Cancel" before the primary action ("Save Changes") at the bottom right.

Make essential row and card actions discoverable by touch and keyboard as well as by pointer. Provide each essential action visibly, or place it behind an explicit visible trigger like a menu button usable with both touch and keyboard. Revealing actions only on hover or keyboard focus misses touch users. Protect DOM order, visual order and keyboard tab order so they match identically at every viewport width, including when buttons stack vertically on narrow phones. Keep stacked mobile buttons in the same visual and DOM order without CSS flex direction reversal or visual order overrides that send keyboard focus in reverse.

- **Don't.** Put a bright red "Cancel Subscription" button beside "Save Changes" in a new billing form footer, float "Update Card" away from the payment method or create a duplicate button bar for "Export CSV".
- **Do.** Place "Save Changes" as the sole solid button below a divider at the bottom right with "Cancel" to its left when no working pattern sets another placement, group "Update Card" beside the masked card number and expiry and add "Export CSV" to the existing table toolbar group.
- **Don't.** Hide essential table row actions behind pointer hover or keyboard focus alone, or reverse stacked buttons on a 320px phone with CSS while DOM order stays opposite.
- **Do.** Keep essential row actions visible or behind a visible trigger usable with touch and keyboard, and keep DOM, visual and tab order identical when buttons stack on a 320px phone.

### Match Friction to Recovery Cost

Keep dismissing unsaved edits ("Cancel") sharply distinct from ending a service or deleting data ("Cancel Subscription", "Delete Invoice"). Choose confirmation friction by how easily a user can recover from a slip.

For reversible removals like archiving an email thread, removing a label or deleting a draft note, act immediately and offer an inline "Undo" toast. Confirmation modals on every routine removal train users to click through warnings blindly. Reserve confirmation dialogs for permanent deletion or high-impact changes that users cannot undo cleanly, such as "Delete Invoice", "Delete Workspace" or "Cancel Subscription". Every confirmation dialog requires a consequence-specific button name ("Delete Invoice", "Delete Workspace", "Cancel Subscription") with WCAG 2.2 AA contrast. Place initial keyboard focus on the safe exit ("Keep Invoice", "Keep Workspace", "Keep Subscription"). Styling the confirmation button in solid red is one clear example when it fits your danger palette and meets AA contrast.

- **Don't.** Interrupt someone with a blocking modal every time they archive a support thread or remove a tag.
- **Do.** Archive the support thread immediately and show an inline "Undo" toast.
- **Don't.** Delete a paid invoice on one unguarded click, label ending a subscription "Cancel" or focus the destructive button when a confirmation dialog opens.
- **Do.** Confirm "Delete Invoice" or "Cancel Subscription" in a dialog with a consequence-specific, AA-contrast confirmation button (such as a solid red "Delete Invoice") and initial focus on "Keep Invoice".

## Choose Containers, Build Forms and Handle States

### Match Containers to Task Length and Context

Pick the container by how long the task runs and whether surrounding context stays useful while acting.

Use inline entry for quick, repeated additions like invoice line items or checklist rows so users keep typing without losing momentum. Use a modal dialog for short, focused tasks or permanent confirmations like inviting a teammate or confirming "Delete Invoice". Trap keyboard focus inside open modals, close on Escape and keep long or clipped modal content reachable by scrolling. Restore focus to the trigger when the modal closes, or to the next logical control if the trigger was deleted. Use a side panel when the underlying record informs the edit, such as updating ticket priority and assignee while reading the customer conversation. Use a full page for multi-section or multi-step flows like Account Settings or tax registration.

- **Don't.** Route a support agent to a separate page to edit ticket metadata while hiding the customer thread.
- **Do.** Open ticket metadata in a side panel beside the support thread.
- **Don't.** Send a quick "Delete Invoice" confirmation to a separate page, or cram a twelve-field billing and tax workflow into a narrow modal.
- **Do.** Confirm "Delete Invoice" in a modal dialog, and build multi-section Account Settings or tax workflows as a full page.

### Design Scannable Fields and Clear Choices

Group inputs into logical task sections with concise helper text when context helps. Size each input as an affordance for expected length so a postal code or 6-digit verification code stays narrow while a street address or webhook URL gets room. Keep persistent, programmatically linked labels closest to their fields and visible while typing. Give stacked single-line fields a comfortable tap height while keeping vertical rhythm compact enough to scan. Style custom checkboxes, radios and select arrows to match your app's corner radius and accent color while keeping native semantics and keyboard behavior intact.

Before reaching for a dropdown, ask whether people need to compare options side by side. A native select or searchable combobox works smoothly for long, familiar lists like country or timezone. As a starting point, choosing among roughly two to five options that differ across key details calls for visible comparison, such as billing plans varying by storage quota and monthly price. Adjust that threshold for available space, card density and how much comparison each choice needs. Present those options together as selectable cards that spotlight the primary differentiator and soften repeated labels. Signal selection through color paired with a crisp border, a checkmark and a semantic checked state. On narrow phones, move each plan's price to the right edge of the stacked card so prices form one vertical column that compares at a glance. When a menu groups complex navigation or actions where a plain list would be hard to scan, a structured multi-column dropdown with supporting descriptions is one useful option for faster scanning.

- **Don't.** Replace field labels with placeholders that vanish as soon as someone types.
- **Do.** Give every field a persistent, programmatically linked label that stays visible while typing.
- **Don't.** Hide three billing tiers inside a dropdown, or mark the chosen plan with a faint background tint alone.
- **Do.** Show the three billing tiers as selectable cards highlighting storage quota and price, aligning prices down the right edge on phones. Mark the chosen card with a crisp border, a checkmark and a semantic checked state.

### Validate, Preserve Input and Announce Outcomes

In every form you build or change, use native input types (`email`, `tel`, `url`, `number`, `date`) where they fit and check native validity before saving, even when custom validation also runs. Reserve `number` for actual quantities, and use `text` for identifiers such as a Tax ID that may include leading zeros or dashes. Show clear in-progress state while saving, block duplicate submissions and explain unclear disabled controls right nearby so users know what is required to proceed.

On submit validation or server failure, preserve every value the user typed and show specific error text naming the correction right beside each invalid field. Programmatically link that correction to the field using an error description and invalid state, and announce the error to assistive technology through a live region or alert. Focus and scroll to the first invalid input so an error sitting offscreen near the top of a long form like Account Settings never goes unnoticed.

After a successful action, announce the result and bring confirmation into view near the trigger once reflow and scrolling settle. If keyboard focus and the confirmation cannot both share the viewport at once, move focus to the result so the user sees what happened immediately. Keep visible keyboard focus, revealed controls, validation errors and success feedback clear of sticky headers and sticky footers. Give every icon button an accessible name, and never nest an interactive control inside another control or inside an image role, such as placing a row "Delete" button inside a clickable card link.

- **Don't.** Clear Account Settings fields after a failed submit, or leave an unlinked, silent red border scrolled above the fold.
- **Do.** Preserve every entered value, scroll and focus the invalid email input clear of any sticky header, programmatically link the correction message to it and announce the error.
- **Don't.** Let a sticky footer cover save confirmation, or nest a row "Delete" button inside a clickable card link.
- **Do.** Keep success confirmation visible clear of sticky bars, and place row "Delete" controls as sibling elements outside the clickable card link.

### Design Empty, Filtered and Failed States

Lists can have zero rows for more reasons than any fixed trio of states, and each reason needs matching chrome and actions. Ask why the screen is empty before rendering controls, and offer only actions that are actually available and permitted. Three common examples show how the treatment shifts.

- **First Use.** When a workspace has no invoices or API keys yet, hide unused search boxes, filter chips and sort headers that do nothing. Explain plainly what belongs here, use a helpful cue if it orients new users and highlight the primary creation action ("Create Invoice", "Create API Key") when the user is allowed to create records.
- **Zero Matches.** When a search for "Acme" or a "Staging" filter returns no rows, keep the search box and active filters visible so users see why nothing matched. Offer "Clear Filters" right beside the message.
- **Load Failure.** When fetching records fails, state clearly what broke and offer a direct retry ("Retry Loading Invoices") so an outage never disguises itself as an empty account.

Other zero-row states need calm status copy without forced creation prompts. A cleared support inbox calls for brief confirmation that everything is caught up, and a read-only account viewing an empty invoice list needs a plain explanation with "Create Invoice" omitted because that account cannot create records.

## Make Data Easy to Scan and Compare

### Choose Summaries or Tables by Task

Use summary bands and cards for quick checks ("3 open issues", "$4,280.00 overdue", "Due in 2 days" with the exact calendar date reachable nearby) and tables when people need to compare multiple records across attributes.

Keep column headers visible and quieter than the data below them. Left-align text columns, and right-align amounts, quantities and counts using tabular digits with aligned decimals so magnitudes compare instantly. Give rows comfortable vertical padding, and try subtle horizontal rules or gentle zebra striping before enclosing every cell in heavy grid lines.

Before combining two fields into one table cell, ask whether users ever sort, filter or compare the second field independently. Stacking a client's email in softer text beneath their name, or a muted expiry date beneath a card number, keeps an overview table uncluttered when those details stay secondary. Keep fields in separate columns whenever people sort, filter or audit by them directly. Enrich rows with avatars or quiet status tags when they speed scanning.

### Adapt Tables to Narrow Phones

Adapt desktop tables to narrow viewports by asking what decision the phone visitor actually came to make. Condense tall page headers and overview strips first, such as placing "View All" beside the metric and collapsing wide desktop navigation into a menu button when phone users mainly monitor status.

On an overview table like recent invoices, trimming to the high-signal columns (Client, Amount and Status) fits a 320px screen cleanly without cramping, letting users tap a row to inspect issue and due dates. Other tasks require side-by-side comparison on mobile, such as checking Quantity, Unit Price and Line Subtotal in an order audit or Budget and Actual in a spend ledger. Keep those comparison columns together inside a keyboard-accessible horizontally scrollable container, and signal overflow visibly by letting the next column peek past the right edge. Keep each row identifier visible while scrolling horizontally, such as a pinned first column when width permits, so readers always know which record they are comparing.

- **Don't.** Left-align ragged dollar amounts and box every cell in thick vertical borders on an invoice table.
- **Do.** Right-align amounts with tabular digits and separate rows with subtle horizontal rules.
- **Don't.** Squeeze six invoice overview columns into unreadable slivers on a 320px phone, or drop Unit Price from a mobile order audit where users check line-item math.
- **Do.** Trim the phone invoice overview to Client, Amount and Status, and keep Quantity, Unit Price and Line Subtotal side by side in a keyboard-accessible horizontally scrollable container with the row identifier kept visible (such as a pinned first column when it fits) and the next column peeking at the right edge.

## Use Color, Depth, Media and Motion

### Build Cohesive, Accessible Color Palettes

Reuse the product's existing accessible brand and neutral scale whenever it works well. When building or extending a color system in OKLCH, HSL or another color space, include enough steps for real surfaces, borders, text and interactive states. Five arbitrary swatches break down on the first real form or table. As a starting point to trim or expand for real needs, most apps do well with roughly 8 to 10 neutral shades, 5 to 9 primary shades and smaller multi-shade scales for success, warning and danger states. You can tint neutrals slightly cool or warm to fit the brand, adjusting saturation at the extremes if off-whites or near-blacks look dull. If a hue like yellow turns muddy when darkened in HSL, nudging the hue gently (up to 20 to 30 degrees toward warmer darks or brighter peaks) is one optional technique to keep it rich. Perceptual spaces like OKLCH or existing brand tokens may already handle that without manual rotation.

Meet WCAG 2.2 AA contrast across every supported theme (light, dark and high-contrast). Maintain at least 4.5:1 for normal text, 3:1 for large text and 3:1 for non-text boundaries, icons and state cues needed to recognize controls and states.

Two recurring contrast traps break product hierarchy. First, white text on bright green, amber or red status badges demands such dark saturated fills to reach 4.5:1 that badges outshout primary action buttons. Flip the contrast by pairing accessible semantic text with a soft tinted background so badges stay quieter than primary buttons while maintaining 4.5:1 text contrast. On light themes, for example, pair dark green on pale green for "Paid", dark amber on pale yellow for "Pending" and dark red on pale rose for "Overdue". On dark themes, flip to lighter semantic text on muted dark-tinted fills. Second, putting neutral grey or translucent white text onto a colored surface looks muddy, disabled or bleeds background gradients through the letters. Pick an accessible lighter or darker shade from that surface's palette, adjusting lightness or hue slightly if contrast needs help across themes.

Pair color with words, icons or patterns whenever you communicate status or direction. State changes in words or directional icons ("Down 8%", "Up 12%"), label chart series directly and distinguish trend lines using lightness contrast or line patterns alongside hue.

### Convey Depth to Fit the Interface

Ask where each layer sits relative to the canvas before picking a shadow, border or surface tone. Pasting the same soft grey shadow under every card flattens hierarchy and clutters the canvas.

When an interface uses shadows, model them as light from above. Use tight vertical offsets for slightly raised cards or buttons, medium shadows for floating dropdowns and popovers and broader, softer shadows for modal dialogs that need full focus. Two-part shadows separate direct overhead light (a softer, wider vertical shadow) from tight ambient occlusion right under an object's base, fading that tight second shadow out as elevation rises. Recessed surfaces or subtle inset shadows (with a darker top edge blocking overhead light and a subtle lighter bottom lip) help inputs or inset groups sit beneath the canvas when needed.

Flat interfaces communicate depth just as clearly without blurred shadows, and dark themes rely more on surface lightness steps and subtle borders because dark drop shadows disappear into dark canvases. Lighter shades feel closer to the eye while darker shades feel recessed, crisp borders define edges cleanly and overlapping elements establish layers immediately. When avatars or thumbnails overlap, give each image a thin cutout border matching the background color so photos never clash. A crisp accent border along an active navigation item, alert edge or top bar can also add clean visual structure to text-heavy tools without heavy decoration.

### Respect Intended Scale for Icons, Photos and Motion

Every graphic has a native scale, so draw or choose assets for your existing icon system and their intended optical grid. For example, small 16 to 24px vector icons turn clunky when scaled up to 64px, while detailed 128px logos collapse into smudges at 16px favicon size. Seat a crisp small icon inside a tinted circle or rounded badge when you need a larger visual mark, and draw simplified marks for tiny sizes. Avoid shrinking a full desktop screenshot until UI text becomes unreadable. Crop tightly to a single widget, capture a compact viewport or use a simplified UI schematic.

Handle user-uploaded photos defensively. Place uploads inside fixed-aspect frames with cover cropping that keeps key subjects like faces centered. When a bright or white photo edge meets a white card, add a faint inner shadow or translucent inner border so the photo keeps its boundary without a clashing frame. When text sits over photography, stabilize contrast across varying crops using a dark or light scrim, lowered image contrast, single-hue colorization or a soft un-offset text glow.

Use motion strictly to explain direct user actions and state changes, such as lifting a dragged row with a deeper shadow, subtly pressing a clicked button or smoothly opening a side panel. Skip unprompted entrance animations on every card at page load, and always respect reduced motion preferences.

- **Don't.** Put white text on a loud crimson "Overdue" badge that outshouts the primary button, or set 50% opacity white text on a colored header.
- **Do.** Style "Overdue" with accessible semantic text on a soft tinted badge (such as dark red on pale rose in light mode), and pick an accessible lighter or darker shade from the header's palette.
- **Don't.** Use a red arrow alone to show a metric drop, or scale a 16px icon up to 64px for a larger spot.
- **Do.** State "Down 8%" in words alongside the icon, and seat a 20px icon inside a soft tinted badge for a larger spot.
- **Don't.** Paste identical heavy shadows under every card, leave white-edged uploaded avatars bleeding into a white card or animate every dashboard card on load.
- **Do.** Cover-crop uploaded avatars with a faint inner border, and reserve deeper shadows and motion for direct user actions like lifting a dragged list row.

## Write Clear Product Copy, Labels and Errors

### Name Actions and Errors Directly

Every word on screen earns its place by guiding an action or explaining a state. Before writing a button or error string, ask what happens next and what the user needs to fix. Write from the user's point of view in plain language and active verbs, like "Notification Settings" and "Save Changes". Carry the exact same verb through the entire flow so people learn the product effortlessly. When the button says "Send Mail", the confirmation title says "Mail Sent" and the message says "Your mail was sent."

Write validation and system errors in the interface's direct, calm voice. Skip apologies, exclamation marks and raw error codes. State plainly what went wrong and how to fix it.

- **Don't.** Label a billing button "Submit", a settings tab "Webhook Config" or a confirmation button "OK" or "Yes".
- **Do.** Name them "Send Invoice", "Save Changes", "Notification Settings", "Delete Invoice" and "Keep Subscription".
- **Don't.** Follow a "Send Mail" button with "Operation completed successfully."
- **Do.** Pair "Send Mail" with the confirmation title "Mail Sent".
- **Don't.** Show errors like "Invalid input.", "Oops! Something went wrong." or "Error 422."
- **Do.** Write direct fixes like "Enter an email address like name@company.com." or "Could not save billing address. Check your connection and try again."

### Apply Title Case to Labels and Sentence Case to Prose

Use English Title Case for every heading, subheading, label and action you add or reword, even beside existing sentence-case controls. Leave unchanged existing labels alone. This applies to headings, subheadings, commands, buttons, tabs, standalone links, menu items, field labels, column headers, badges and notification titles.

Capitalize the first and last words. Lowercase articles, coordinating conjunctions, prepositions and infinitive markers between them ("Add to Cart", "Click to Copy", "Link with Account"). Capitalize all other words, including verb particles ("Sign In to Your Account", "Turn On Alerts", "Set Up Billing", "Log Out of All Devices"). Preserve proper names, acronyms, identifiers and user data ("Tax ID", "API Key", "Export CSV", `janedoe@example.com`). Write the exact casing in the source text and avoid CSS text transforms.

Use sentence case for body copy, helper hints, placeholders, validation errors and feedback sentences.

## Verify

Verify UI changes with `prove-it`. Scope checks strictly to the changed task using checks relevant to that change. Fail proof for defects in the change or older defects that block the changed task. Report unrelated defects separately without failing, and treat personal taste as advice.

Test keyboard interaction on both desktop and a narrow phone viewport, like 320 by 640. Test Enter submission where applicable, alongside both invalid and success feedback. Inspect every changed heading, subheading, label and action as rendered for Title Case grammar (especially prepositions and verb particles), and test long realistic values. Check stacked field heights, tap sizes and identical DOM, visual and tab order across widths. Verify that long or clipped dialog content scrolls into reach, and confirm modal focus trapping, Escape handling and focus restoration. Verify that focus, revealed controls, errors and feedback sit inside the viewport clear of sticky bars after activation, reflow and scrolling settle. Reload the page to verify save persistence where applicable.

Inspect accessible names, roles, states and DOM order in the DOM and accessibility tree, and confirm no interactive control is nested inside another control or inside an image role. Check WCAG 2.2 AA contrast and target sizes with browser tools or an available scanner.

On `NOT PROVEN`, fix the issues and retry once. If proof still fails, stop and show the user.
