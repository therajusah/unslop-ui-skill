---
name: unslop-ui
description: Remove "AI slop" from user interfaces. Use when building, reviewing, or polishing any UI (web, mobile, landing page, dashboard, form, settings screen), when the user says a design looks generic, AI-generated, templated or sloppy, or asks to "unslop", "de-slop", clean up, or make a UI feel designed. Applies 50 core rules plus an extended set covering decoration, color, type, copy, layout, components, states, motion, charts, accessibility and honesty of content.
---

# Unslop UI

Fifty rules distilled from the five-part "How to unslop your UI" video series by @gkurttech. Each rule names a pattern that makes an interface read as machine-generated, and the fix.

## How to use

**Building new UI:** read the rules before writing markup. Most slop is added by default (gradient, badge, helper text, toast), so the cheapest fix is not adding it.

**Reviewing existing UI:** walk the checklist section by section. Report each hit as `file:line`, the rule, and the fix. Then apply the fixes unless the user asked for review only.

**Order of work:** delete first (sections 1 to 3), then align (4), then fix behavior (5 and 6). Deleting changes the layout, so aligning before deleting is wasted work.

**Extended rules:** `references/extended-rules.md` holds 133 further rules merged from eight other anti-slop skills, including motion, charts, forms, accessibility and right-to-left or CJK text, plus a table of code searches that find each pattern. Read it for a full review, when the core pass is clean but the screen still feels generated, or when the work touches one of those topics.

**Triage first:** heavy slop gets a full pass. Light slop gets only the hits fixed, keeping the palette, type and layout. A good screen is left alone; do not redesign it just to make it different.

One principle sits under all fifty: every element must carry information or enable an action. If it does neither, remove it.

## 1. Decoration

- **No glows or gradients.** Purple-to-pink gradient cards, gradient headings, gradient buttons and colored box-shadow glows go. Use a flat neutral surface and a solid button.
- **No colored left borders.** A 3-4px colored stripe on the left edge of every card or row is decoration, not status. Remove it.
- **No grid backgrounds.** No faint grid, dot matrix or graph-paper pattern behind a hero.
- **No eyebrow labels.** Drop the small uppercase pill or tag above a headline ("• THE RULE", "NEW", "INTRODUCING"). The headline stands alone.
- **Never use the sparkles icon.** AI features are labeled by what they do: "Summarize", "Improve", "Shorten". No sparkle prefix.
- **Emoji are not icons.** Replace emoji in navigation, lists and buttons with one consistent line-icon set.
- **No fake live dots.** A pulsing green dot or "Live" badge appears only on the one thing that is live right now, never on every row and never as ambience.
- **Stop fading everything in.** No scroll-triggered fade or slide-in on every section. Content is there when the page loads.
- **Use fewer borders.** No box inside a box inside a box. Separate with whitespace, a heading, or a single hairline between rows. A label/value list needs no outline around each value.
- **Match nested corners.** Inner radius = outer radius minus the padding between them. A 24px card with 12px padding holds 12px-radius children.
- **Don't draw your photos.** Do not stand in for photography with gradient sunsets or abstract illustrations. Use real photos, or leave the image out.
- **Beige is the new AI slop.** Cream background, serif headline and terracotta button is the current default look. Choose a palette that belongs to this product.
- **Change the default font and icons.** If the font and icon set are what the framework shipped with, pick deliberately: a typeface with some character, an icon set whose weight matches the text.

## 2. Color and emphasis

- **Use color only for meaning.** Not a different hue per row, icon or category. Icons are neutral. Color is reserved for states: error, warning, the one item needing attention.
- **Badges are for exceptions.** If every row has a status pill, none stands out. Normal states become plain text ("Delivered Dec 18"); only the exception ("Delayed") gets a badge.
- **One primary button.** One filled button per view, for the main action. Everything else is secondary or tertiary. The primary may be wider.
- **One strong visual anchor.** Each screen has one thing the eye lands on first: a large image, a big number, a headline. A wall of equal-weight text blocks has none.

## 3. Copy

- **Delete extra text.** Remove intro paragraphs that restate the title, helper lines under every label that restate the label, and captions under buttons that restate the button. Keep text that tells the user something they cannot infer.
- **Critique it, then delete more.** After the first pass, look again: welcome lines, stat tiles nobody asked for, filter chips with one useful option, per-row metadata ("Booked 3 days ago on the website"). Cut what does not serve the task.
- **Write plain copy.** Headings name the thing: "Storage", not "Room to breathe". "Backups", not "Sleep well tonight".
- **Delete AI words.** Seamlessly, effortless, unlock, supercharge, elevate, game-changing, cutting-edge, empower, revolutionize. "Seamlessly plan the week" becomes "Plan the week".
- **Skip the greeting.** "Good morning, Dave! 👋 Here's what's happening today." becomes the fact itself: "5 repairs today".
- **Buttons name the action.** Not Submit, OK or Confirm. Use verb plus object: "Send invite", "Create term", "Archive class".
- **No arrows on buttons.** Drop "→" from button labels. A chevron on a navigable row is fine; an external link may carry "↗" and should look like a link, not a button.
- **Use words customers know.** Internal and technical vocabulary goes: "Umbilical cable: DISCONNECTED" becomes "Charger: Unplugged"; "Initiate retrieval" becomes "Send home". No all-caps status values.
- **Say what went wrong.** Never "Oops! Something went wrong. Please try again later." State the cause and the next step: "Your card expired in November. Pay with another card." Mark the offending field, and make the button the fix ("Change card"), not "Try again".
- **Avoid unusual characters.** No ¶, §, em dashes, ellipses or decorative quotes in UI text. Use plain words and commas.
- **No separator characters.** Do not join facts with "|" or "•". Put them in columns or space them apart, with the fact people compare (such as the price) at the right edge.
- **Write dates and numbers one way.** One date format and one currency format across the whole product. Not "Jan 4, 2027", "6th of January" and "Friday" in one column, nor "$1,250.00", "980 USD", "$1.4k" and "2310$".
- **Don't invent numbers.** No fabricated "9,949+ happy customers", "99.4% uptime", "10x faster". Show the product doing its job with realistic content instead.
- **Number only real steps.** "01 / 02 / 03" belongs on a sequence the user performs in order. A list of features or benefits is not numbered.

## 4. Layout and alignment

- **Align everything exactly.** Title, labels, inputs and button share one left edge. Inputs in one form share one width. Near-misses of a few pixels are the tell.
- **Group related things.** Spacing shows structure: tight between a label and its input (about 8px), loose between groups (about 48px). Uniform gaps everywhere hide the grouping.
- **Line up your numbers.** Numeric columns are right-aligned, use tabular figures, and share the same decimal places so digits stack.
- **Use fewer font sizes.** Three or four sizes per screen, not seven. Build hierarchy from weight and color before adding a size.
- **Don't squeeze text.** If a label or description wraps into a narrow column because a wide control sits beside it, shrink the control (a select instead of a three-way segmented control) and give the text the width.
- **Keep every page the same width.** Switching tabs or pages must not change the content width, padding or left edge.
- **Make it feel like one app.** Across screens, the same title style and position, same alignment, same time format, same button size, position and label casing. Compare screens side by side.
- **No layout shift.** Reserve space for images and late-loading content so nothing jumps when it arrives. Content that may never arrive takes no space at all.
- **Study real apps.** Before inventing a layout for a common flow (checkout, sign-in, settings), look at how shipped apps place things. Example: the order total sits directly above the Place order button.

## 5. Components and interaction

- **Reuse components.** One control per job. If four boolean settings use a toggle, a checkbox, a Yes/No select and an On/Off segmented control, make them all toggles.
- **Make the full row clickable.** No small "View" link at the end of a list row. The whole row is the target, with a chevron as the affordance. Other controls inside the row keep working on their own.
- **Highlight rows on hover.** Clickable rows get a hover background so the target is visible.
- **Put controls next to what they change.** No detached "Quick actions" box. The Change button sits on the Plan row, Replace on the Payment row.
- **Never nest modals.** A modal does not open another modal. Do the sub-task inline (a chip input for guests inside the same dialog) or navigate.
- **Fix your scrollbar.** No default chunky OS scrollbar with arrow buttons inside a card. Use a thin, unobtrusive scrollbar, or let the page scroll instead of the box.
- **Show logos, skip the names.** For well-known integrations, a grid of logos reads faster than a list of names with identical "Connect" links. Keep an accessible name on each (`alt` or `aria-label`).

## 6. States and behavior

- **Use one skeleton.** Loading shows a single skeleton shaped like the final content. Not an empty state ("No messages yet"), then a spinner, then content.
- **No toast for the obvious.** When the control itself shows the new state (a toggle flipped), do not also fire a "Success! Setting updated successfully." toast. Toast only for results the user cannot otherwise see.
- **Keep filters in the URL.** Filter, sort and tab state lives in the query string (`/hikes?dogs=yes&max=10km`) so reload, back and sharing preserve it.

## When a rule does not apply

Each rule targets decoration and filler. The same element is fine when it does a real job:

- **Color, stripes and gradients:** keep color that is the data itself, such as a calendar's own category colors. Keep a fade mask that hints at more content to scroll.
- **Grids and numbers:** a grid stays on a drawing canvas or chart. Numbering stays on steps done in order.
- **Emoji:** keep emoji the user typed.
- **Live dots and badges:** keep a dot tied to real, updating state. Keep per-row status when people scan for that status all day.
- **Borders:** a dense table keeps its rules.
- **Beige, serif, default font:** keep them when they are the brand's own look, or when the app should feel native and uses the system font.
- **Helper text:** keep a line that answers something people really get wrong.
- **Button labels:** Cancel and Close already name their action.
- **Unusual characters and separators:** ranges (34–36), minus signs, breadcrumbs, dates and fractions are normal punctuation.
- **Technical words:** keep the term when the readers are experts and it is their word.
- **Unknown errors:** when the cause is unknown, say what is safe: "Not saved. Your text is still here."
- **Numbers:** a stat backed by data you can point to stays. A number that is a name (phone, order number) is not right-aligned.
- **Font sizes:** phone inputs stay at 16px or more whatever the scale says.
- **Visual anchor:** lists, settings and forms need none; people scan them for one row.
- **Quick actions:** a control that acts on the whole page, or on several selected items, may sit apart.
- **Logos:** a logo that is not widely known shows its name too.
- **Nested corners:** when the gap is wider than the outer radius, use one small radius inside.
- **Toasts:** keep one when the result is out of sight, can be undone, or failed.
- **Motion:** keep motion that answers something the person just did.
- **Filters in the URL:** a native app has no address; remember the last view instead. Never put private text in a URL.

## Guardrails

These rules remove noise. They do not remove function. Do not cut:

- Text or labels needed for accessibility (keep `alt`, `aria-label`, visible focus states, sufficient contrast).
- Error messages, confirmation of destructive or invisible actions, or validation.
- Anything the user explicitly asked for, even if a rule would remove it. Mention the rule and let them decide.
- Wiring. Every link, field, handler, id and test hook present before the change exists after it. Rename or restyle a control, never drop it.
- Existing claims. A customer count, rating or testimonial already in the code may be real. Flag it for the owner instead of deleting it.

After deleting an element, remove what it left behind: the empty wrapper, unused import, prop, state and query. Before finishing, check the result at desktop and phone widths, including loading and empty states; if you cannot render it, say so.

Respect the project's existing design system: if the house style defines a font, palette or component, use it rather than substituting your own.

## Review output format

```
src/components/OrderRow.tsx:14  No colored left borders  remove border-l-4 and per-row color
src/pages/Billing.tsx:52        Buttons name the action  "Submit" -> "Save card"
```

Finish with the count of hits per section, anything left unfixed with the reason, and what you could not check (real devices, states you could not reach).
