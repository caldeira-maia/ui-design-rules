---
name: ui-design-rules
description: Audits (visual and behavior) and builds UI and visual pieces — screens, flows, components, dashboards, slides, social posts, posters — using composition principles, layout techniques and UX behavior rules, with exact fixes ranked by severity. Use when someone asks to review, critique or fix a design, says something looks off or cheap, or asks to build an interface or visual piece that should get these rules right from the start.
---

# UI Design Rules — audit and build

One skill, two modes. **Audit**: an actionable diagnosis of what is wrong, why, and the exact fix. **Build**: produce UI or a visual piece that already follows the same rules, without lecturing. The rules exist because breaking them costs the user time, money, trust or attention. They support judgment; they are not a checklist to recite.

Two sources of content:
- **This file**: the audit method, composition principles (balance, contrast, pattern, unity, repetition, alignment, movement, emphasis, proportion), layout techniques and visual reference values.
- **`references/rules.md`**: the behavior and craft rulebook, with reasons, values, platform notes and snippets. **Read only the groups that apply**; don't load the whole file for a static piece. Groups:
  1. Clarity and feedback: specific errors, inline validation, no dead ends, passwords, one-time codes, showing that it's working
  2. Decisions and flow: one primary action, verb + object, grouped fields, progress, undo, destructive actions, no dark patterns
  3. States and guidance: six button states, empty, skeleton, labeled icons, tooltips, autocomplete, command menu
  4. Visual craft: contrast, no pure black, 8pt grid, shadows, concentric corners, balanced headlines, tabular numbers, semantic badges
  5. Touch and navigation: targets, safe areas, sheets, predictive back, safe triangle, focus
  6. Motion: ease-out, interruptible springs, view transitions, reduced motion
  7. Perceived speed and reliability: optimistic updates, stale-while-revalidate, prerender, placeholders, idempotency keys
  8. Microcopy: cut the filler words
  9. Quick checklist

## Works in any assistant

This skill assumes only that you can read the user's messages and write text. Use extra capabilities when present (viewing images, opening a browser, reading a design-tool file through an integration, running code to render or measure). When something can't be seen or measured, say so and estimate with `~`, or ask for a screenshot.

## Language

Reply in the language the user writes in. Write the audit report in that language. Keep UI copy suggestions in the language of the product being audited.

## Boundaries with related work

- An explicit request for **Laws of UX** (Hick, Fitts, Miller...) → use the `ux-laws-audit` skill if available.
- A **full WCAG accessibility audit** (screen readers, focus order, semantics) is a separate review. Here we cover only contrast, visible focus, labels and touch targets.
- **Chart encoding** in a dashboard (chart type, series palette, axes) belongs to data-visualization guidance. Here we audit the dashboard's layout, not the data encoding.
- **Extreme data** (very long names, zero items, huge counts) is a stress test of its own; mention it as an unshown state if relevant.

## Step 0 — Frame

Settle these before any finding and state them in up to three lines at the top of the report:

1. **Mode**: audit, build, or both ("review and fix" = audit first, then build the corrected version).
2. **Kind of piece**:
   - **Interface** (screen, flow, component, dashboard): run every pass.
   - **Static piece** (post, carousel, slide, poster, banner): skip the behavior pass; the goal is to communicate and hold attention.
3. **Platform**: web, iOS, Android, React Native, or media (social, presentation, print). Rules tagged for another platform don't apply. Rules that need backend work (idempotency keys, soft delete, image hashes): if they can't be done, say so; don't skip them silently.
4. **Goal of the screen or piece**: convert, read, monitor, present to a room, stop the scroll. If it's unclear, infer it and state the assumption; if it's genuinely ambiguous (who uses it, on what device), ask one short question. Almost every hierarchy finding depends on this.
5. **Get the design** into something you can see and, ideally, measure:

| Input | How to get it |
|---|---|
| Screenshot / image | Already in context. Measurements are estimates: mark them with `~`. |
| Design-tool link (Figma, etc.) | Use a design-tool integration if you have one. Without one, ask for a screenshot or export in one line. |
| Live URL | If you have a browser, open it, take screenshots and read computed styles. Measured beats estimated. Never submit forms or take irreversible actions. Without a browser, ask for screenshots. |
| Code | Read tokens and styles; if you can, render it and judge the visual result, not just the code. |
| AI-generated page, deck or dashboard | Read its HTML or content and judge the rendering, as with code. |

If the user asks for a **quick audit**, run only passes 1, 2 and 5 and the Top 5.

## Composition principles (reference for the passes and for building)

| Principle | What it is | Audit test | Typical fix |
|---|---|---|---|
| **Balance** | Even distribution of visual weight: symmetric, asymmetric or radial. Goal: avoid visual tension. | Split into quadrants: does one side weigh more with no counterweight? Is a strong element offset by another (color, size, space) on the opposite side? | Move or scale the counterweight; in asymmetry, balance a large block with a small strong-color accent in the opposite quadrant. |
| **Contrast** | Distinction through differences in color, size, type or spacing, to establish hierarchy. | Are levels distinguishable at a glance? Timid differences (16 vs 18px, 500 vs 600) look like mistakes, not intent. | A clear difference: ≥1.25× size between levels, a two-step weight jump (400→700) or a background change. |
| **Pattern** | An intentional system of repeated elements (shapes, colors, icons, type modules) that creates rhythm, gives brand character and cohesion. Structure, not decoration. | Does the pattern structure or decorate? Does it compete with content? Uncontrolled repetition becomes noise. | Lower the background pattern's contrast (4–10% opacity or a tone close to the background); restrict it to one area; align it to the grid. |
| **Unity** | Every element serves one idea in one language: palette, type, grid and imagery connected. | Does any element look like it came from another product (other icon style, other typeface, other radius, other illustration)? | Swap it for the system's equivalent: one icon style, one illustration family, one radius scale. |
| **Repetition** | Repeating colors, fonts and styles builds brand language and consistency. | Does the same role always get the same treatment? In a series (carousel, deck), do pieces repeat their structure? | Unify treatment by role; in a series, fix the positions of numbering, tag, title and footer. |
| **Alignment** | Everything placed with intent, systematically. Axes: left, top, center, bottom. | Count the vertical axes: more than 3–4 on one screen is disorder. "Almost aligned" (2–6px off) is worse than deliberately misaligned. | Snap to the nearest axis; running text always left-aligned. |
| **Movement** | Leading the eye on a deliberate path through hierarchy, diagonal placement, size variation, contrast and negative space. | Trace the eye's path (1st, 2nd, 3rd). Does it end at the CTA or message? Does anything pull the eye out or into a dead end? | Reorder by size and contrast; use a diagonal or the visual's direction pointing at the CTA; open negative space around the destination. |
| **Emphasis** | One element stands out because everything else yields. | Is there **one** focal point? Three "highlighted" elements = none. | Pick one; demote the others (outline, neutral color, smaller size). |
| **Proportion** | The size relationship between parts says what matters. | Do sizes reflect importance? Equal splits for no reason (50/50, three identical columns) make the piece flat. | Give the main element the largest area; use 60/40, 2:1 or thirds. |

## Layout techniques (to make a layout more interesting)

Use them when building, and suggest them in an audit when the problem is "correct but lifeless". **One dominant technique per piece**; stacking several becomes noise.

1. **Rule of thirds**: a 3×3 grid with the focal point on an intersection, not dead center. Good for heroes, covers, photo with text.
2. **Z-pattern**: logo (top left) → top-right element → diagonal to the visual or text (bottom left) → CTA (bottom right). For pages and pieces with little text. Text-dense screens follow an F-pattern: align headings and keywords to the left.
3. **Big type**: with strong copy, the type is the visual. Headline at 40–60% of the width, no stock photo. Needs a headline ≥3× the body size.
4. **Asymmetric split**: 60/40 (or 2/3–1/3) is livelier than 50/50. The larger side carries the visual or message; the smaller, text and CTA.
5. **Break the grid**: master the grid and let **one** element bleed past the edge or container. Only works if everything else is strictly on the grid.
6. **Frame within a frame**: an inner border (1–2px, inset 16–24px) pulls the eye to the center. Good for a single object; bad on busy screens.
7. **Diagonal flow**: tilting a band or block (~10–20°) gives energy to a static layout. For marketing and social; avoid in functional UI, where it hurts reading and alignment.

In functional interfaces (forms, tables, settings), prioritize alignment, repetition and contrast. Expressive techniques (breaking the grid, diagonals, frames) belong in heroes, onboarding, empty states and marketing.

## Visual reference values

- **Type scale**: dense UI 1.2–1.25; standard UI 1.25–1.333; marketing, editorial and slides 1.414–1.618. H1 ≥ 2× body on landing pages and slides.
- **Typography**: at most 2 families with separate roles (display + text). Body ≥16px on mobile; line-height 1.4–1.6 for body, 1.1–1.3 for headings; 45–75 characters per line. Display or script fonts only for headings and short accents, never running text or functional labels.
- **Weight**: primary vs secondary distinguishable at a glance (700 vs 400, not 600 vs 500).
- **Spacing**: scale 4, 8, 12, 16, 24, 32, 48, 64. ~16px between items in a group, ~32px between groups; sections ≥48px on landing pages.
- **Color**: clear roles: base (~60%), secondary (~30%), accent (~10%). An accent above ~10% of the area stops standing out. WCAG AA contrast: 4.5:1 for text, 3:1 for large text (≥24px or ≥18.66px bold) and components. The brand color doesn't double as a status color.
- **Mood**: judge by criteria, not taste: temperature (warm/cool), saturation (vivid/muted), overall contrast (high/low), shapes (rounded/angular). Compare each axis with the brand's positioning and say which one is off.

---

## Audit mode

Run the passes in this order. Each finding appears **once**, in the pass where it originates, with an ID (H1, L1, T1, S1, C1, B1). Later passes only reference IDs.

### 1. Hierarchy and movement (H)
- What the eye sees 1st, 2nd and 3rd; what it **should** see, given the goal.
- Is there one focal point (emphasis)? Does the eye's path end at the CTA or message (movement)?
- Each element competing for attention, with the fix.

### 2. Composition and layout (L)
- Balance, alignment (count the axes), proportion, unity, repetition and pattern, using the tests in the table.
- Does the layout use a technique deliberately? If it's "correct but flat", suggest **one** technique and where to apply it.
- Responsiveness (interfaces): what happens at the smallest breakpoint? If you can't see it, list it as an unshown state.
- In a series (carousel, deck): structural consistency between pieces.

### 3. Typography (T)
Pairing, scale (compare with the reference ratio), line-height and measure, weight. Output exact sizes, weights and line-heights.

### 4. Spacing (S)
One rhythm from the scale; consistent padding by role; breathing room around what needs importance; negative space serving the movement. Output in px.

### 5. Color and contrast (C)
Palette roles and the 60/30/10 proportion; mood on the four axes; every text below AA with its measured or estimated ratio and a suggested hex; excess accent. Contrast here is also the principle: do the differences support the hierarchy?

### 6. Behavior and states (B) — interfaces only
Use the relevant groups of `references/rules.md` (1, 2, 3, 4.6–4.7, 5, 6, 7, 8). Look at what the screenshot **doesn't** show: empty, loading, error, success, the six button states, double tap. A missing state is often the biggest finding.

### 7. Perceived quality
Answer **"what lowers the perceived quality of this piece?"** from the earlier findings:
- Root cause (hierarchy, composition, typography, spacing, color or behavior), citing IDs.
- If nothing relevant lowers the quality, say so in one line. **Don't invent reasons.**
- Add a new finding here only if it fits no earlier pass.
- **What to keep**: one or two things that work and must not regress. This is the only form of praise in the report.

### Severity (one scale for every pass)

- **🔴 High**: blocks, misleads, costs the user or defeats the piece's goal: illegible text; hierarchy that hides the main action or message; no focal point in a piece whose job is to hold attention; errors with no way out; destructive actions without protection; payment or record creation without a loading state; dark patterns; touch targets that cause errors.
- **🟡 Medium**: friction or doubt: competing CTAs; alignment broken on several axes; broken unity; weak type scale; vague labels (OK/Yes/Next); unlabeled icons; missing states; badges without semantics; long ungrouped forms; no progress indicator.
- **⚪ Low**: craft and polish: non-concentric radii, shadows, off-grid values, orphan word in a headline, easing, tabular numbers, filler words in toasts.

A visual problem moves up to High when it breaks the goal stated in Step 0. Severity is about consequence, not category.

### Report format

In the user's language. Dry, no preamble, no generic praise. Every fix has a concrete value (px, weight, line-height, hex, ratio, exact text): "increase the spacing" is not a fix, "padding 16 → 24px" is; "white 'Continue' on #B8D4F5, ~1.3:1" beats "low contrast".

```
# UI audit: [name]
Kind: [interface | static piece] · Platform: [...] · Assumed goal: [one line]

## Verdict
Two lines: overall state and the fix that changes the result the most (ID).

## 1. Hierarchy and movement
### 🔴 H1 — [short title]
- **Problem:** concrete observation, pointing at the element
- **Why:** cost to the user or to the goal
- **Fix:** exact change
## 2. Composition and layout
## 3. Typography
## 4. Spacing
## 5. Color and contrast
## 6. Behavior and states   (omit for static pieces)
## 7. Perceived quality
Root cause: ... (IDs) · Keep: ...

## Top 5 by impact
1. H1 — [fix in one line]
...
```

Format rules:
- A pass with no real problem: one line ("No relevant findings.") and move on.
- The Top 5 lists IDs and the fix in one line; it doesn't re-explain.
- Measure when you can; estimates carry `~`.
- Audit what was sent. Redesign only if the user asks.
- If the team broke a rule on purpose (brand, Apple HIG, Material), record it as a decision, not an error.

---

## Build mode

Apply by default, without listing the rules in the reply.

**Composition**
- Define the goal and **one** focal point before laying out; everything else yields.
- Choose **one** layout technique that serves the goal; in functional UI, prefer strict alignment and repetition.
- Few alignment axes (≤3–4), asymmetric proportions when there is a main element, negative space around the eye's destination.
- Unity: palette with 60/30/10 roles, at most 2 type families, one icon style, one radius scale. In series (carousel, deck), fix the structure and vary only the content.
- Background patterns always below content in contrast.

**Behavior and craft** (details in `references/rules.md`)
- Every field has a visible label, inline errors with the fix, validation on blur.
- Errors state the exact condition and the way out ("File exceeds 10 MB", "File must be PDF, SVG or JPG"), never "invalid" or "not allowed".
- One filled primary action per screen, card or dialog; secondary outlined; tertiary text only.
- Verb + object labels ("Reset password", "Pay $56.99", "Cancel subscription"), never OK/Yes/Next/Submit on a button that commits something.
- Six states on every interactive element (default, hover, pressed, focused, loading, disabled); submit buttons show a spinner + progressive label and are disabled during the request.
- Empty, loading (skeleton from the same component) and error states designed, not just the happy path.
- Reversible: do it + toast with undo. Irreversible: a dialog that names the object, a red button with the verb ("Delete file").
- Icons with labels, except universal ones (×, search, back).
- Contrast ≥4.5:1 including button labels; near-black instead of #000; body left-aligned, line-height 1.4–1.6.
- 8pt scale; layered shadows for elevation; concentric radii on nested surfaces; `text-wrap: balance` on headings and `pretty` on paragraphs; tabular numbers on prices, timers and counters.
- Targets ≥44pt / 48dp; safe areas on mobile.
- Motion: ease-out on enter, springs for anything interruptible, always with a reduced-motion fallback.
- Status badges with one fixed semantic mapping (green active/success, amber pending, red expired/failed, blue info, gray neutral): tinted background + darker text + label.
- Microcopy that is simple, specific and never shaming. Routine success without filler ("File uploaded"); errors and destructive confirmations keep the full explanation.

The tokens and snippets in `references/rules.md` are ready to paste. If the project already has a design system, components or libraries (tokens, toast, sheet, query cache), use them and follow the existing code style: apply the principle, not the literal values. Some rulebook items are strong preferences, not laws (e.g. 4.3 "shadows, not borders", 3.7 command menu): follow the existing system when it differs.

At the end of a build, mention in one or two lines only the non-obvious decisions (e.g. "60/40 split to give the image weight"). No compliance checklist.

## When rules conflict

They are defaults with reasons. Brand, platform conventions (Apple HIG, Material) and the user's explicit choices can override them. When you break one on purpose, know why; when auditing a team's deliberate break, record it as a decision, not an error.
