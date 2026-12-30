# Extended rules

Rules beyond the core 50 in `SKILL.md`. They were gathered by reading eight public anti-slop design skills (listed at the end), keeping only what the core rules do not already say, merging duplicates, and rewriting each in new words. Rules that several sources agree on come first in each section.

Read this file when doing a full review, when the core pass is clean but the screen still feels generated, or when the work touches a topic below (motion, charts, forms, accessibility, right-to-left or CJK text).

## Copy

- **One term per concept.** The same object is not "project" on one screen and "workspace" on another. Use the term the product already uses most, everywhere.
- **Say each fact once.** A price, date, count or status printed in several places on one screen is padding. Keep it where it does work and delete the rest.
- **No contrast formulas.** "Insights, not dashboards", "It's not just X, it's Y", "Not a feature. A platform." State the thing directly.
- **No staccato slogans.** "Plan. Track. Ship." fits any product. Replace with one literal sentence about what this product does.
- **No reassurance footnotes.** "No credit card required", "Cancel anytime", "No spam" under every button is filler. Keep one only where it states a real policy at the point of decision.
- **Do not narrate the interface.** "Click the button below", "This card shows your recent activity", "Hover a bar to see the value". Delete, and put the meaning in the control's label.
- **No leaked design notes.** Parentheticals such as "(updates in real time)" or "(powered by AI)" are implementation notes, not copy.
- **A change names its baseline.** "+12%" alone is unreadable. Write "+12% vs last month", or drop it.
- **No exclamation marks** in interface text, and no trailing period on headlines, labels, buttons or captions.
- **Short placeholders.** "Search", not "Search anything...". A placeholder never repeats the label.
- **Links name their destination.** "Pricing", "API docs", not "Click here" or "Learn more".
- **Short in-app headings.** Section and card titles inside an app stay around five words or fewer. Heroes, empty states and errors are exempt.
- **No placeholder content ships.** Lorem ipsum, John Doe, Acme Inc, "20XX", generated avatars beside quotes. Use real content or mark the slot visibly as unfilled.
- **Never fabricate proof.** Testimonials, customer logos, ratings and compliance badges come only from the user or existing content. An empty proof slot is removed or left visibly blank and reported.
- **Mark missing facts as blanks.** An unknown venue, date, price or URL is not filled with a plausible guess. Show a visible gap and list what is needed.
- **Remove generator leftovers.** "Built with ..." badges, the scaffold's default favicon and title, "a passionate team building the future of X".
- **Secondary help goes in a tooltip.** Explanation that only some users need sits behind a keyboard-reachable tooltip, not on the page.

## Decoration

- **Border or shadow, not both.** A hairline border plus a wide soft shadow on the same card is the stock component look. Pick one. In dark themes, show elevation with a lighter surface instead of a shadow.
- **No icon in a tinted tile.** The rounded colored square behind an icon, repeated above every card heading or at the start of every row, goes. Put the icon inline in the text color, or drop it.
- **No decorative icons.** An icon stays only when it is the control, identifies the item, or says what the text does not.
- **No blobs, orbs or glass.** Blurred color circles behind a hero, radial washes, and `backdrop-blur` cards over a plain background. Keep blur only where content scrolls under a bar or sheet.
- **No accented word in a heading.** One word in italic, accent color or a highlight band is template emphasis. Set the whole heading one way; use a line break for stress.
- **Radius follows element size.** Not one large radius on everything, and not everything a pill. Small on tags, medium on inputs and buttons, larger on cards and panels, from a scale of about three values.
- **One icon set, one size, one stroke.** No mixed libraries, no off-grid sizes like 19px, no per-icon colors.
- **No drawn device chrome.** Hand-built browser bars with traffic-light dots, phone notches and laptop frames go. Show a real screenshot in a plain frame.
- **No fake product UI.** A hero "dashboard" built from styled divs with invented figures, when the real product exists, is imitation. Use real screenshots.
- **No fake terminal or blinking cursor** on a product that is not a developer tool.
- **No AI cliche imagery.** 3D blobs, nebulas, liquid chrome, glowing brains, robots, rockets. Show the product or its output.
- **No fake charts as filler.** Sparklines, progress rings and mini bars with no real data behind them.
- **No empty placeholder frames.** A gray or gradient box where a picture should be reads as a wireframe. Use a real image or set the content as text.
- **No decorative text.** Rotated side labels, scroll cues, "01 / 4" counters, version pills in the hero.
- **Flat logo.** No gradient wordmark, glossy orb or sparkle tile. Never draw a third-party logo from memory; use the project's assets or flag that they are missing.
- **Badges and dots must be real.** Keep a badge, dot or "New" pill only if the code renders it from data (a flag, a date, a query result). Fixed markup that always shows the same text is decoration.
- **Shadows are neutral and offset.** A zero-offset colored halo is a glow, not elevation.
- **Blend image edges.** An image whose background is a different black from the page, ending in a hard rectangle, is a tell. Match the color or fade the edge.

## Color and emphasis

- **Replace framework default accents.** Tailwind indigo or violet, Material purple, and the purple gradient or cyan-on-black palette mean nobody chose a color. Use the product's own accent.
- **Route colors and fonts through tokens.** Declare them once by role and use only the variables. Hex literals scattered through components are a tell.
- **One neutral ramp, three text roles.** Surfaces, borders and text come from one tinted neutral ramp, with exactly three text colors: primary, secondary, muted.
- **Quiet borders.** Hairlines at low opacity of the text color, not high-contrast or colored lines.
- **Meet contrast in both themes.** Body text 4.5:1, large text and meaningful icons 3:1. Never gray text on a colored surface; use a darker shade of that hue or near-white.
- **Pair every fill with its text color** in the same rule, so a dark panel never inherits dark text.
- **Color is never the only signal.** Pair a status hue with a word or a distinct shape.
- **Text over photos needs a scrim** or a solid plate, placed over the calm part of the image.

## Typography

- **Monospace only for machine text.** Code, commands, IDs, tabular figures. Not labels, headings, menus or body copy for a technical look.
- **No tracked uppercase labels.** Small capitals with wide letter-spacing on section labels, table headers, tags and nav links become sentence case at normal tracking. No sentence-length runs of capitals.
- **Cap the weights.** Regular and medium, with semibold for rare emphasis. No 800 or 900 in app UI. Two or three weights in total.
- **At most two families.** One for the interface plus at most one partner (a mono or a display face). A display serif never appears in labels or buttons.
- **No oversized italic serif hero** on a product that is not editorial.
- **Readable measure.** Body text at 16px or more, line-height about 1.5 to 1.7, lines held to roughly 45 to 75 characters. No running text under 12px.
- **Phone inputs at 16px or more**, or iOS Safari zooms the page on focus.
- **No orphans.** A heading ending on a one-word line gets `text-wrap: balance`; body gets `text-wrap: pretty`, or the copy is edited.
- **Tracking in range.** Zero below 16px. Tight tracking only at display sizes, about -0.02em to -0.03em.

## Layout and alignment

- **Spacing from a short scale.** Every gap is a step of 4 (4, 8, 12, 16, 24, 32, 48). Values like `mt-[13px]` or `gap: 7px` move to the nearest step. The same relationship gets the same gap everywhere.
- **Main content in the first screen.** At about 1280 to 1440 wide by 800 tall, the thing the screen exists for is visible without scrolling. A hero shows headline, one sentence and the main action above the fold. Shrink what sits above rather than pushing content down.
- **Hold from 320 to 1920.** No horizontal scroll at phone width, content capped and centered on wide screens, nothing clipped at 200% zoom. Use `width: 100%` not `100vw`, and `min-width: 0` on flex and grid children.
- **Padding on the parent.** Set it once on the container and let children sit flush. Fix misalignment in the shared container, never with a one-off margin on one item.
- **More space above a heading than below**, about twice as much, so it belongs to its own content.
- **Pad text inside boxes.** At least 8px from a box edge, and a 16px gutter at the phone edge.
- **Same element, same size.** Rows in one list share one height; sibling cards share one padding; items in a toolbar share one center line.
- **One alignment per section.** Left-align any headline that wraps past two lines.
- **Break the stock hero.** Centered badge, giant headline, one-line subhead, filled plus ghost button over a blurred orb. Change the structure: show the product, align left, or use one action.
- **Do not force three equal cards.** Let the content set the count and shape: a list, a table, two unequal blocks. No lone item left on a last grid row.
- **Limit hero and nav actions.** One primary and at most one secondary. In the nav, "Log in" is a text link beside a single button.
- **Control labels never wrap.** Shorten the label, then let the row reflow.
- **Give apps app proportions.** A dashboard fills the viewport with a sidebar and fluid content. Do not shrink an app into a narrow centered column.
- **Simplify on mobile, do not scale down.** A dense preview shows fewer rows and columns on a phone.
- **No stacked sticky bars** sliding under each other; offset the second by the first one's height.

## Components and interaction

- **Every control has all its states.** Default, hover, focus-visible, active, disabled, loading, error. A control styled only at rest is unfinished.
- **Real buttons and links.** `<button>` for actions and `<a href>` for navigation, never a `div` with a click handler.
- **Label every field.** A visible label above the input; a placeholder is not a label. Set the right `type` and `autocomplete`, put the error in words beside the field, and keep entered data after an error. Validate on blur, not on the first keystroke.
- **One cue per field.** Label, plus at most a format example or an error. No permanent helper line repeating the label.
- **Minimum targets.** 44px for touch, 24px as the web floor. Enlarge the hit area even when the visible mark stays small.
- **No hover-only function.** Anything revealed only on hover does not exist on touch or keyboard. Gate hover styles with `@media (hover: hover)`.
- **One hover signal, on interactive things only.** A color or surface step. No lift-and-scale on every card, and no hover reaction on things that cannot be clicked.
- **Inner controls keep working in a clickable row.** Buttons, menus and checkboxes inside it act on their own and do not trigger the row.
- **Inputs do not shift between states.** Constant border width, focus shown with `outline`, input and adjacent button the same height, and a reserved line for the error message.
- **One control shape per container.** All rounded rectangles or all pills.
- **Cap long lists.** Show a summary or the first few items, with the rest behind "Show more".
- **Overlays are not clipped.** Dropdowns and popovers render through the popover API, `dialog` or a portal, not inside an `overflow: hidden` ancestor.
- **Tables use rules, not boxes.** Horizontal lines only, sentence-case headers that do not wrap, and on a phone the name and action columns stay visible.
- **Mobile apps use native navigation.** Tabs, push navigation and sheets, with swipe-back working. A hamburger, breadcrumbs and centered modals read as a website.

## States and behavior

- **Four data states.** Every region that loads data has loading, empty, error and populated views.
- **A failed load is not an empty state.** "No orders yet" when the request failed misreports the data. The error names the failure and offers retry.
- **Unknown is not zero.** A value that could not be loaded shows a dash or "Unknown", never 0.
- **Empty states are plain and useful.** What is empty and the one action that fills it; for no results, offer to clear filters. Show it only after loading finishes.
- **Hide sections that do not apply.** A section with nothing for this user and nothing they can add is hidden, not shown empty.
- **Reserve space for hover and selected states.** Selection never changes font weight (it changes width and shifts neighbours); use color or background. Hover never moves the hit target.
- **Stable scrollbar.** `scrollbar-gutter: stable` so an appearing scrollbar does not push content sideways.
- **Never remove the focus ring.** Every control has a visible `:focus-visible` outline, about 2px with offset, shown instantly.
- **Do not disable zoom.** No `maximum-scale=1` or `user-scalable=no`.
- **Prefer undo to confirm.** A reversible action gets a timed Undo, not a dialog. A destructive action with neither undo nor confirmation is a defect.
- **Actionable errors stay inline.** An error the user must fix sits next to the thing that failed until resolved, not in a disappearing toast.
- **Prevent double submit.** Disable the button and show progress during the request; keep the user's input if it fails.
- **Never fake a success.** "Sent" appears only from a real server response.
- **Explain disabled controls.** A greyed-out button near the user's attention says why.
- **Respect safe areas, the keyboard and text scaling** on mobile.

## Motion

- **Name transitioned properties.** Replace `transition: all` with an explicit list. Animate only `transform` and `opacity`; never width, height, top, left, margin or padding (use `grid-template-rows: 0fr` to `1fr` for height).
- **Hover changes color, not size.** No grow-on-hover cards. A press may scale to about 0.97.
- **No bounce or elastic easing.** One ease-out curve across the product.
- **Short durations.** About 100 to 150ms for feedback, 150 to 300ms for state changes, 300 to 500ms for overlays and sheets. Exits run faster than entrances.
- **No ambient loops.** Shimmering headings, breathing glows, floating elements, parallax, cursor followers, auto-scrolling marquees.
- **No count-up numbers** or charts that redraw from zero on load. A value moving from old to new is fine.
- **Honor reduced motion.** Every animation has a `prefers-reduced-motion` path that drops movement but keeps state feedback.
- **Content is visible without scripts.** Nothing starts at `opacity: 0` waiting for JavaScript. When removing an entrance animation, remove its hidden start state too.
- **Moving content can be paused.** Carousels and looping video stop on hover, focus and off-screen.

## Charts and data

- **Pick the plain form.** A stat for one value, horizontal bars for a few, a line for time, a table past about seven categories. No donuts, gauges, 3D, dual axes or one-bar charts.
- **One accent per chart.** Only the series that matters gets color; the rest is neutral. No rainbow bars in one series.
- **Stat cards are just numbers.** Label, figure, and one line of context. No filler sparkline, icon or progress bar.
- **Strip chart scaffolding.** No frame box, heavy gridlines, shadows or plot background. A gridline that stays is a light hairline.
- **Straight lines and plain marks.** Smoothed curves and rounded bar ends imply data that was not measured. Always render an isolated point.
- **Label series directly** with four or fewer series, and drop the legend.
- **Chart title names the measure.** "Monthly revenue", not "Bar chart of monthly revenue". No reading instructions.

## Document and accessibility basics

- **Headings in order.** No skipped levels; style with CSS.
- **Every content image has alt text**; decoration carries `alt=""`. Images have a working source and set dimensions.
- **Document basics.** `lang`, `title`, meta description, `type` on buttons, a skip link past the navigation.

## Right-to-left and CJK text

- **Set `dir` and `lang`, and use logical properties.** `margin-inline-start`, `text-align: start`, not left and right.
- **Mirror the layout and only directional icons.** Arrows, chevrons and send flip; play, clocks, checkmarks and logos do not.
- **Isolate mixed-direction text** in `<bdi>`; email, URL and code inputs stay left-to-right.
- **Letter-spacing is zero on Arabic script**, with no italic and a taller line-height.
- **CJK screens load a font drawn for the script**, with the correct `lang`, no italic, and proper line-breaking (`word-break: keep-all` for Korean, `line-break: strict` for Japanese and Chinese).

## Process

- **Triage first.** Heavy slop gets a full pass. Light slop gets only the hits fixed, keeping palette, type and layout. A good screen is left alone; never redesign just to make it different.
- **Keep content and wiring.** Every link, field, handler, id and test hook present before a restyle exists after it. Never move a heavily used control without asking. Diff before and after.
- **Flag existing claims, do not delete them.** A customer count, rating or testimonial already in the code may be real. List it for the owner to confirm.
- **Edit copy at its source.** Change the string in the data or i18n file, not by hard-coding in the component.
- **Clean up after every deletion.** Remove the empty wrapper, orphan margin, unused import, prop, state, query and translation key the element left behind.
- **Apply each fix to sibling pages** in the same pass.
- **Measure, do not eyeball.** Read edges with `getBoundingClientRect`; values that should match differ by zero. List corner radii the same way.
- **Know the usual causes of a stray gap.** An empty wrapper still counted by a flex or grid `gap`, a `min-height` kept for something now hidden, padding from two parents adding up, and an optical inset on one element.
- **Do a delete-only second pass.** After the first fixes, ask of each remaining element whether anyone would miss it. Remove what no one would.
- **Compare screens side by side.** Some faults only show between screens: a title that moves, a different row height, another button shape.
- **Check the states nobody screenshots.** Empty, loading, filtered to nothing, one item, very long name, failed save, form error; at desktop and phone widths, in light and dark. If you cannot render it, say so.
- **Offer options for a big redesign.** Sketch about three structurally different layouts and let the user choose before writing code.
- **Promotional UI is an exception.** Upsell surfaces may use color and repeat an action. Do not hide locked features when cleaning up.

## Code searches

Starting points for a review, not proof. Check every hit on the rendered screen.

| Pattern | Search the code for |
| --- | --- |
| Colored left stripes | `border-left`, `border-inline-start`, `border-l-` |
| Gradients and glows | `linear-gradient`, `radial-gradient`, `bg-gradient`, `background-clip: text`, large `blur-` utilities |
| Grid backgrounds | a gradient with `1px, transparent 1px` beside `background-size` |
| Default look | cream hex values, a serif used on headings only, `Inter`, `lucide` |
| Too many font sizes | every distinct `font-size` or `text-` size; count them |
| Unrelated corners | every distinct `border-radius` or `rounded-`; compare parent with child |
| Eyebrow capitals | `text-transform: uppercase`, wide `letter-spacing`, `tracking-wide` |
| Characters as icons | check marks, crosses, stars, arrows, sparkles or bullets typed into markup or strings |
| Separator characters | middle dots, bullets, spaced pipes or slashes in strings; `.join(' · ')` |
| False step numbers | `01`, `02`, or `padStart(2` near a list index |
| Vague buttons | `Submit`, `OK`, `Confirm` as a whole label |
| Vague errors | `Something went wrong`, `Oops`, `try again later` |
| Greetings | `Good morning`, `Welcome back` |
| Needless toasts | `toast.success(`, `Success!`, `successfully` |
| Scroll fade-ins | `whileInView`, `IntersectionObserver`, `data-aos`, `fade-in` |
| Loose number columns | amounts in tables without `tabular-nums` and right alignment |
| Nested dialogs | each place that opens a dialog, and what may already be open there |
| Missing hover | clickable elements with no `:hover` rule inside `@media (hover: hover)` |
| Lost filters | filter state that never reaches `URLSearchParams`, `history.replaceState` or the router |
| Mixed formats | `yd` beside `yards`, `min` beside `minutes`, differing `toLocaleDateString` options |

## Sources

Ideas in this file come from these projects. The wording here is independent; go to the originals for their full text, tooling and detectors.

- [gwevans/skills](https://github.com/gwevans/skills) by Grant Evans (MIT)
- [impeccable](https://github.com/pbakaus/impeccable) by Paul Bakaus (Apache-2.0)
- [heydamir/unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky (CC BY 4.0)
- [Hallmark](https://usehallmark.com) by Hassan El Mghari and contributors (MIT)
- [unslop-anything](https://unslop-anything.dev) by Erkam Yaman (MIT)
- [una/unslop-ui](https://github.com/una/unslop-ui) by Una Kravets (MIT)
- [felipebasurto/unslop-ui](https://github.com/felipebasurto/unslop-ui) by Felipe Basurto (MIT)
- [febbhav/signs-of-ai-design](https://github.com/febbhav/signs-of-ai-design) by Febian (CC BY-SA 4.0)
