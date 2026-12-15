---
name: marketing-design
description: Use when designing, building, changing or reviewing public marketing sites, landing pages, product feature pages, pricing and ticket pages, campaign or waitlist signup flows, event promotion pages and marketing copy, headings, labels or calls to action.
license: Complete terms in LICENSE.txt
---

# Marketing Design

Approach every new marketing page and redesign like the design lead at a studio hired because the client already turned down templated proposals. Visitors and stakeholders spot generic pages in seconds and tune them out. Make deliberate, opinionated decisions across palette, typography, layout, and copy that belong unmistakably to this client and offer, and take justified visual risk wherever the brief leaves room.

## Start with the Offer and Scope

Pull the audience, the offer, and the primary action from the brief and real content before sketching a layout. Preserve every supplied fact, including dates, venues, schedules, deadlines, capacities, limits, and prices. Build what the brief asks for and leave out unrequested features. When a brief leaves the subject, audience, or primary job open, look to any known client context as a hint. Propose one concrete subject, audience, and main job, and ask for confirmation only when that choice changes the offer.

Let visual identity grow straight out of the subject's world, materials, setting, and everyday vernacular. A toy site for girls aged 8 to 11 lives in a completely different visual register from a product page for a financial analyst dashboard. The toy site earns tactile color, buoyant proportions, and playful display lettering, while the analyst page earns composed surfaces, disciplined tabular alignment, and quiet type. The same principle holds across unfamiliar domains. A neighborhood ceramic kiln cooperative calls for raw stoneware surfaces, clear cone-temperature schedules, and direct firing-slot booking. A mechanical watch repair studio calls for brushed metal neutrals, close-up movement photography, and transparent turnaround estimates. Work with the brief's real words from the first draft so hierarchy, column widths, and spacing fit the actual offer.

Keep scope tight on existing sites. Retain effective existing design, established visual brand patterns, working components, and familiar layout conventions, even when they differ from your personal defaults or resemble common styles. Inside the requested flow, fix harmful existing patterns that obscure the offer, skew plan or ticket comparisons, hide costs, or block the next step. Leave unrelated sections and older defects outside scope untouched, and report them separately. In design reviews, lead with visitor impact and the smallest effective fix.

## Work in Two Passes

Split open new designs and full redesigns into two clear passes so visual direction gets tested before code locks it in.

### Pass One Sets Direction and Ends with the Lookalike Test

Before writing markup, settle palette, typography, layout, alignment, and the brief-specific principles that make this page unique. On an open brief, a compact design plan is one fast way to work out those choices. Start with a focused palette (often four to six hex values for surfaces, ink, and accents as a practical starting point, adjusted to what the brief needs). Name the typefaces and the exact role each one plays. Write a one-sentence layout concept with explicit alignment guidance (left-aligned, centered, or justified with hyphenation), and sketch a rough ASCII wireframe to compare structural options quickly.

That compact sketch illustrates one working method and stays optional. Skip or adapt it whenever a brand guide or a tight brief already fixes the visual direction.

Here is one illustrative sketch for an open outdoor tidal-pool brief that includes a real supplied tide and lane-status feed. Adapt the method to each brief and leave this look behind.

```text
Saltwell Lido (outdoor tidal pool with a supplied live tide and lane feed)

Palette
  Tile White   #F7FAF9   open page canvas
  Harbor Mist  #E6F0EF   schedule band and form surface
  Deep Slate   #16262E   primary headlines and body ink
  Channel Gray #4A606B   secondary copy, dates, and metadata
  Pool Teal    #0D6E6E   primary actions and focus accents
  Buoy Yellow  #E6B800   lane depth marker and active indicator

Type
  Display      Barlow Condensed (700) for water readouts and section titles
  Body         Source Sans 3 (400, 600) for schedules, rates, and prose

Principles
  Lead with the supplied water temperature, tide time, and open lane count so swimmers judge conditions before booking.
  Echo painted poolside boards with clean horizontal alignment and zero resort decoration.

Layout (left-aligned poolside board and headings, right-aligned session times and rates, single-column stack on phones)
  Saltwell Lido                         Sessions   Passes   Water
  ===============================================================
  [14 C Water, High Tide 17:40]         Swim Today's Tide
  [4 of 6 Lap Lanes Open      ]         Fifty-meter tidal lanes open until dusk.
  [Buoy Yellow Depth Bar      ]         [Book a Lane]   See Today's Hours
  ---------------------------------------------------------------
  Evening Sessions and Pass Tiers (aligned times, limits, and rates)
```

Before moving to code, check your plan against five cliché families that show up across generated pages regardless of subject.

1. An example palette pattern: a warm cream background near `#F4F1EA` paired with a high-contrast serif display headline and a terracotta or warm-clay accent near `#D97757`. That pairing has become an overused default across unrelated sites, so reach for it only when the subject or brand genuinely earns warm earth tones. Keep every color available when earned, and avoid reaching for this pairing by default.
2. Another example palette pattern: a near-black background paired with a single vivid acid-green or vermilion accent.
3. A broadsheet newspaper layout built from hairline rules, zero corner radius, and dense multi-column grids.
4. The generic SaaS card kit. Every band gets sliced into uniform rounded boxes, and one corner radius sits on every element regardless of hierarchy. The same soft gray shadow (`rgba(0,0,0,.1)`) hangs under each card while decorative gradient washes fill empty space.
5. Template chrome pasted across unrelated subjects. Watch for tracked-out all-caps eyebrow labels above every heading, metadata chains joined with middle dots (`A · B · C`), and labels built from an uppercase word followed by a spaced em dash and a short fragment. Watch as well for tinted near-black (`#0B0B0B` or `#111`) standing in automatically for rich dark ink, monospace type for tiny data labels, and a trailing right arrow (`→`) bolted onto buttons and links.

None of those palette, layout, or visual styling traits is automatically wrong. A literary publisher can genuinely earn warm paper and serif display type. A precision hardware datasheet or laboratory instrument page can earn crisp hairline rules and monospace specifications. Whenever a brief or brand guide sets a visual direction for palette, layout, or typography, follow that visual guidance, even when it asks for one of these looks. Where the brief leaves an axis open, spend that freedom on the subject's own character. Good studio work balances proven craft with fresh exploration on every project.

End pass one with the lookalike test before writing any code. Run a competing business or a neighboring industry through your plan by swapping only the logo and headline to check whether the design feels interchangeable. On the Saltwell Lido plan above, a coastal spa could plausibly share the teal-and-slate palette, yet the opening layout is driven by live water temperature, high-tide timing, open lap lanes, and a depth indicator specific to a tidal pool. Because tidal status drives the structure, a shared palette alone is no reason to redesign. Revise interchangeable choices only when the brief gives you a more specific direction.

### Pass Two Builds, Inspects, and Critiques

Build from the revised direction and critique the live page against the brief. Inspect rendered screenshots as you iterate.

Structure CSS selector specificity with care while building layouts. Broad structural classes like `.section` and component classes like `.cta` easily collide in specificity and silently cancel out vertical padding or margin between bands. Give layout wrappers ownership of outer vertical rhythm between sections and give components ownership of their internal padding.

## Open Strong and Shape the Layout

The hero sets a visitor's first judgment. Open with the single most characteristic thing from the subject's world in the format that demonstrates the offer with the least friction.

- **Do** open with the defining artifact from the subject's world, whether a crisp headline, a commanding photograph, an animation, a live demo, or an interactive moment. Strong examples include a live typeface tester for a type foundry, headliners and dates for a concert series, or a supplied live conditions board for an outdoor pool.
- **Don't** default to an oversized headline number with a tiny label, supporting stat tiles, and a decorative gradient accent. That stat-first treatment works well when a verified metric is genuinely the primary proof visitors came to inspect, and feels hollow whenever it delays showing the actual product or offer.

Design hierarchy in grayscale thinking first, using spacing, size, weight, and contrast to separate primary ideas from supporting detail before adding decorative color. Start with generous white space and tighten intentionally where a compact comparison serves the visitor.

Build emphasis by dialing back competing noise before enlarging the main subject. If a headline, active navigation link, or primary button fails to stand out, quiet the elements competing beside it. Soften visually heavy solid icons next to regular text by giving them a lighter tone, because solid shapes cover more pixels than letter strokes and pull the eye away from words.

Use fewer borders and keep repeated devices in check. Before wrapping every section or feature in a hairline box, try extra white space, a gentle background-surface shift, or a subtle vertically offset shadow that simulates overhead light. When elevation fits the brand, a two-part shadow (a softer wider drop paired with a tight, darker under-edge shadow that fades at higher elevation) feels cleaner than a heavy single blur. Watch for repeated devices such as identical rounded cards, pill tags, top accent bars, or divider rules showing up on every band out of habit. Repeating the same container across distinct topics turns varied information into wallpaper. Let each band's structure match the job its content performs.

Color discipline protects hierarchy across surfaces. On colored hero bands or tinted callouts, flat gray or low-opacity white turns muddy and washed out. Pick a lighter or darker shade in the same hue, rotating slightly toward a brighter neighbor like cyan or yellow when needed to hold contrast. For status pills or tags that threaten to steal attention from the main action, flip the contrast to dark colored ink on a soft tinted surface. Tinting pure grays slightly warm (toward yellow or orange) or cool (toward blue) unifies neutral surfaces with the brand, raising saturation slightly at the lightest and darkest stops so those shades stay crisp.

Let proximity declare what belongs together without extra lines. Place headings noticeably closer to their own paragraphs than to the section above. Tuck contextual details like a conference date and city directly beneath the event title so they read as one unit. Leave wider gaps between bulleted list items (around twice the body font size) than the line spacing inside a wrapped item so multi-line lists stay scannable. When mixing font sizes on a single horizontal row, align them by their text baseline so the eye follows one clean anchor.

Visual structure carries information. Borders, outlines, rules, eyebrows, dividers, labels, and numbers exist to clarify relationships between pieces of content.

- **Do** use numbered indicators (`01`, `02`, `03`) when the content is a real sequence, such as a stepped onboarding workflow, a multi-day workshop agenda, or a repair timeline.
- **Don't** stamp `01`, `02`, `03` onto unordered feature lists or benefit summaries to fabricate rhythm, because false sequence slows scanning and marks the page as generated.

When a prose-heavy marketing page lacks photography or custom artwork, draw selectively on quiet finishing touches that fit the brief. Swapping plain bullet dots for purposeful icons (checkmarks, arrows, or a lock beside security guarantees) clarifies scannable lists. A narrow colored accent bar across the top of a page, card, or callout introduces brand color cleanly without clutter. Use these options selectively when the page genuinely benefits from extra visual structure, and skip them whenever typography and spacing already carry the section.

## Typography and Reading Comfort

Typography carries most of a page's personality. One well-crafted family with a deep weight range can cover display and body cleanly, or two clearly distinct families can separate roles like editorial headlines and running prose. Skip pairing two near-twin families whose differences look accidental.

Pick typefaces deliberately for this brief and build a clear type scale grounded in classic typographic craft (as in _The Elements of Typographic Style_), setting intentional weights, widths, and spacing. When type anchors a hero or section opener, treat the lettering itself as an active visual centerpiece. Whenever you swap font families, recheck sizes, weights, and line breaks, because x-height, width, and bold weight differ sharply across families. A bold weight in one typeface often calls for semibold in another.

Shape hierarchy with weight and tone alongside size so headlines stay composed and captions stay readable. Pair dark primary ink for headlines with a softer accessible tone for body copy and metadata, plus a lighter accessible tone for low-priority notes, sticking to roughly three text tones so contrast stays reliable. Light display weights can feel refined at large hero scale while heavier weights feel sturdy and direct. Weights around 400 are a solid starting example for body copy, so check legibility in the actual font and viewport and adjust as needed. Pick heading tags (`h1`, `h2`, `h3`) for semantic document structure and style them by visual importance.

Protect reading comfort at every viewport width. Treat the line lengths, ratios, and sizes below as flexible starting examples, and verify every choice against the actual font and viewport.

- Start body prose around 45 to 75 characters per line (roughly 20 to 35 em, often staying under 80 characters where layout allows), checking measure against the actual typeface even when surrounding photographs, tables, or hero media span wider.
- Give serif body text room for slightly longer lines when appropriate, and give serif prose slightly more line height than sans-serif prose.
- Adjust line height inversely to font size and proportionally to line length. Give small body text generous line height (around 1.4 to 1.7 as a starting point) so the eye lands cleanly on the next line. Tighten line height on large multi-line headlines (closer to 1.0 to 1.2) so display titles hold together as one shape.
- Scale large elements down faster than body copy on phones. Desktop ratios often break on narrow screens, for example when a 45px headline at 2.5 times 18px desktop body scales to an oversized 35px over 14px mobile copy. Step phone headlines down to a calmer scale that keeps display type clearly leading at 320px without breaking words across lines or overflowing, verified in the actual font and viewport, and tighten wide section gaps before shrinking body size.
- Match alignment to reading length. Left-align prose longer than two or three lines, reserve center alignment for short headlines or brief blocks, and enable hyphenation whenever justifying text for a formal print tone. Right-align numbers in pricing or schedule tables so decimal places line up for fast comparison. Underline links inside body prose. Navigation bars and dense link lists can skip default underlines only when placement, weight, accessible contrast, and visible non-hover cues (alongside hover and focus states) make them clearly interactive.

Watch for two default typographic treatments that immediately mark a page as generated.

- **Do** let a complete headline earn emphasis through sharp phrasing, scale, and breathing room, using selective weight, italic, or color emphasis inside a headline only when it clarifies a real distinction in meaning on either new or existing work.
- **Don't** flip a single word or short phrase inside a headline to italic, bold, or an accent color purely as visual spice when no meaningful distinction calls for it.
- **Do** let clear section headings introduce their own blocks.
- **Don't** stack decorative eyebrow tags above every heading, where they add repetitive noise and push the real message down.

## Offer Clarity, Pricing, and Forms

Explain who benefits, what they can do, and why it matters, answering one visitor question per section. When copy is missing from the brief, draft directly from the supplied facts and flag drafted lines for review.

Ground every benefit or performance claim in concrete evidence right beside it, such as a real workflow, a verified outcome, or a named customer example. When no proof or customer quotes are supplied, show the service workflow, who runs it if known, and the clear terms, and omit testimonials without inventing substitutes. Drop unsupported factual claims and flag missing proof. Do not invent statistics, figures, endorsements, testimonials, live metrics, or prices, even as temporary placeholders. Label interactive simulations clearly.

- **Do** pair each benefit or performance claim with nearby supplied proof, such as a concrete workflow summary or a named quote from the brief. Style quotes visually apart from marketing copy with the speaker's name nearby (plus role or portrait when supplied). On a sans-serif page, setting a quote in an italic serif and turning the quotation mark into an oversized colored accent makes the shift in voice unmistakable.
- **Don't** publish unverified performance promises, invented placeholder numbers, or anonymous quotes blended into body prose.

Keep plan, pass, and ticket tier comparisons fair and effortless to scan. Give equivalent offers equal visual weight unless the brief supports recommending one option, and state any recommendation in plain words backed by the brief. Align prices, billing periods, registration or early-bird deadlines, usage limits, and extra costs directly beside the right action so visitors compare rows cleanly on desktop and narrow phones without hover tooltips. Highlight concrete differences between tiers and soften repetitive row labels so the differentiating values stand out. On narrow phones, placing each tier's price into one aligned column right beside its title and action saves height and makes scanning fast.

Rank actions by visitor importance and commitment, because an infrequent action can still be primary. Give the primary action the strongest visual emphasis, style secondary actions with an outline or softer fill, and use a real button styled quietly for minor in-page actions while keeping links for navigation. Preserve accessible contrast and a visible non-hover interactive cue on every button and link, including tertiary controls. Even a destructive or exit option stays secondary or tertiary on a marketing or pricing page, taking bold high-contrast treatment only inside its confirmation dialog. Update action wording as commitment rises across the funnel, such as "See Pricing" in a hero leading to "Subscribe" at checkout, or "Check Available Dates" leading to "Reserve a Spot".

Build conversion and signup forms so they feel clear, inviting, and dependable.

- Give every field a visible boundary and a linked, persistent label that stays visible while typing. Setting crisp white inputs against a subtle tinted band (or a gentle top-to-bottom shift into the form band) separates the form cleanly from surrounding copy whenever it suits the palette.
- Size fields to match expected input length as a visual affordance, and keep stacked single-line fields compact with a comfortable tap height. Leave noticeably more vertical space below each field than between a label and its own input so visitors do not enter information into the wrong box.
- Place the submit button beside a single-field signup when horizontal space fits, and stack it cleanly below on narrow screens so controls do not squish. Place submit below multi-field forms. Keep identical DOM, visual, and tab order at every width, including when stacked.
- In forms you build or change, use native input types and run native validity checks before submitting, even alongside custom validation.
- On validation failure, preserve the visitor's entered input and place specific actionable errors with clear fixes right beside each invalid field (such as "Enter a five-digit ZIP code."). Programmatically link every error message to its field with an invalid state, announce the error to assistive technology, and move focus to the first invalid input.
- On success, bring the result into view near the trigger and announce outcomes to assistive technology. When focus and the result cannot both stay visible inside the viewport together, move focus to the result. Keep focus, revealed fields, errors, and results clear of sticky bars on desktop and narrow phones, and keep long or clipped dialog content reachable by scroll.

## Copywriting and Casing

Words appear in a design to make the offer easy to understand and act on. Treat copy as core design material with the same discipline you bring to spacing and color. Before writing any line, ask what the visitor needs to know here and the plainest way to help them act. Keep tone conversational, direct, and matched to brand and audience, with plain verbs, zero filler, and one clear job per element.

- **Do** write from the visitor's perspective in everyday terms, describing what something is and does clearly, such as "Manage Notifications" on a control or "manage notifications" in body copy. Specific, legible language serves new visitors far better than clever slogans.
- **Don't** expose internal architecture jargon like "Webhook Config" or replace clear product descriptions with vague marketing hype.
- **Do** use active voice that names the exact outcome ("Save Changes"). Carry one consistent verb through the whole flow so clicking "Publish" produces confirmation reading "Published" or "Your page was published." Consistent wording acts as signposting so visitors learn their way around.
- **Don't** rely on generic labels like "Submit" or switch verbs between trigger and confirmation.
- **Do** treat failure and empty states as clear next steps in the interface's matter-of-fact voice. Explain what failed and how to fix it ("Enter an email address with an @ symbol, like name@company.com."). When active filters return no matches ("No workshops match your dates."), keep the date controls visible so visitors can adjust them and offer clearing them (such as "Clear Dates" or "Browse All Workshops"). On a true first-use or no-inventory view (such as "No workshops are scheduled yet."), hide filters or tabs that do nothing yet and offer a real next step, offering "Join the Waitlist" only if a waitlist actually exists.
- **Don't** write apologetic or vague error notices ("Oops, sorry! Something went wrong.") or leave empty screens as dead ends ("Nothing here yet.").

Apply English Title Case to every new or reworded English heading, subheading, label (including field, metadata, and navigation labels), button, and standalone action link, even when it sits beside unchanged text using another casing convention such as sentence case, lowercase, or all caps. Leave untouched existing text alone. Keep body sentences, descriptions, hints, placeholders, and error messages in sentence case.

Capitalize the first and last words of every Title Case string. Lowercase articles, coordinating conjunctions, prepositions, and infinitive markers between them ("Request a Place", "What to Bring", "Join the Waitlist"). Capitalize all other words, including verb particles ("Sign Up for Updates"). Preserve official spellings, proper names, acronyms, and identifiers. Write exact casing directly in the source text and avoid all-caps labels or CSS text transforms, because uniform letter heights flatten word shapes and slow scanning.

## Images, Motion, and Restraint

Use final photography or clearly flagged placeholders, and preserve strong text contrast across every crop. Photographs often combine bright highlights and deep shadows that break legibility underneath headlines. Evening out the image dynamics fixes contrast reliably. Try a semi-transparent dark or light overlay, lower the image contrast while balancing brightness, or tint the photo with a single brand color. When you want to preserve more photographic contrast, pair a mild contrast reduction with a soft zero-offset text glow behind the type.

Keep visual assets close to their intended scale. Crop product screenshots tightly to the featured workflow, capture them at narrower viewports, or simplify miniature UI details so app labels stay readable. Keep small 16 to 24px vector icons near their drawn size, seating them inside a tinted shape or badge when they need larger presence so strokes do not turn chunky. Place user-supplied or mixed-aspect photos inside fixed aspect containers with consistent crops, and add a subtle inner shadow or semi-transparent inner border when a photo's background blends into the page surface.

Pair color cues with icons or text whenever communicating status, availability, or trends so visitors with color vision differences read the full meaning. Write informative alt text for meaningful images, leave alt text empty for purely decorative graphics, and give every icon button an accessible name. Expose interactive graphics as groups of named controls with their own semantics. Do not nest one interactive control inside another control or inside an image role, because nesting hides controls from screen readers.

Use motion with discipline and always honor reduced-motion preferences.

- **Do** concentrate unprompted motion into one cohesive, orchestrated moment, such as a single page-load sequence or one purposeful reveal, and welcome visitor-triggered motion (opening, expanding, confirming) whenever it clarifies what changed.
- **Don't** attach fade-and-slide-up entrances to every section on scroll or identical lift transitions to every card on hover, which adds visual fatigue and signals a generated layout.

Spend your boldness selectively so visual energy stays focused, while allowing equivalent options equal prominence when the brief puts them on equal footing. Keep surrounding elements quiet and disciplined, and cut any decoration that serves no goal in the brief. Meet the quality floor quietly without announcing it, delivering mobile responsiveness down to narrow phones, visible keyboard focus, reduced motion support, accessible contrast, and harmonious color palettes on every build. Before calling a page complete, apply Chanel's mirror test. Step back, view the finished page as a whole, and remove an accessory whenever something competes with the visitor's task or offer.

## Verify

Verify UI changes with `prove-it`. Scope testing to the changed task using checks relevant to that change. Fail proof for defects introduced by the change, older defects that block the changed task, or unsupported factual claims, and report unrelated defects separately without failing proof. Judge generic choices against the brief and treat personal taste as advice.

Confirm these items on the running app.

- Have the verifier name the offer and primary action from the rendered page, exercise that action, and confirm outcomes match labels. On plan, pass, or ticket tiers, exercise each relevant path to confirm aligned prices, billing periods, deadlines, limits, extra costs, and outcomes.
- Verify factual claims on the rendered page, including prices, deadlines, and quotes, against supplied sources, failing proof for any unsupported factual claim.
- Test keyboard navigation on both desktop and a narrow phone viewport (such as 320 by 640), including Enter submission where applicable plus invalid and success feedback.
- Inspect every new or reworded English heading, subheading, field and navigation label, button, and standalone action link as rendered on desktop and phone for Title Case grammar and rendered casing.
- Check stacked field heights and order, reading order, image crops, and save persistence across reload where applicable.
- Confirm long or clipped dialog content scrolls into view, and that focus, revealed fields, errors, and confirmations stay inside the viewport and clear of sticky bars after activation, reflow, and scrolling settle.
- Inspect accessible names, roles, states, DOM order, and programmatic error-to-field links in the DOM and accessibility tree, confirming controls are never nested.
- Check WCAG 2.2 AA contrast and target sizes with browser tools or an available scanner.

On `NOT PROVEN`, fix the issues and retry once. If proof still fails, stop and show the user.
