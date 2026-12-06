# UI Design Rulebook

Each rule: the principle, why it matters, do / don't, concrete values, platform notes, and what to look for when auditing. Rules marked *(complement)* go beyond the original source material.

Platform tags: **[Web]** **[iOS]** **[Android]** **[RN]** (React Native). Untagged guidance applies everywhere. Apply only what fits the platform you're working on; skip items that need backend work you can't do, and say so.

## Contents
1. Clarity & feedback
   - 1.1 Be specific with errors
   - 1.2 Validate inline, at the right moment
   - 1.3 Helpful errors (no dead ends)
   - 1.4 Live password strength
   - 1.5 One-time-code autofill
   - 1.6 Show that it's working
2. Decisions & flow
   - 2.1 One primary action per screen
   - 2.2 Group related fields
   - 2.3 Progress steps
   - 2.4 Undo for reversible actions
   - 2.5 Make destructive actions obvious
   - 2.6 No guilt-trip dark patterns
3. States & guidance
   - 3.1 Design every state
   - 3.2 Empty states
   - 3.3 Skeleton screens
   - 3.4 Don't make people guess your icons
   - 3.5 Tooltips
   - 3.6 Autocomplete
   - 3.7 Command menu & shortcut hints
4. Visual craft
   - 4.1 Keep text readable
   - 4.2 Spacing on an 8pt grid
   - 4.3 Shadows, not borders
   - 4.4 Concentric & continuous corners
   - 4.5 Balance headlines
   - 4.6 Tabular numbers
   - 4.7 Semantic colours for status badges
5. Touch & navigation
   - 5.1 Make them easy to tap
   - 5.2 Safe-area insets
   - 5.3 Swipe-to-dismiss sheets
   - 5.4 Predictive back
   - 5.5 Safe triangle for hover menus
   - 5.6 Visible focus & labels
6. Motion
   - 6.1 Ease out, not linear
   - 6.2 Interruptible animations
   - 6.3 View transitions
   - 6.4 Reduced motion
7. Perceived speed & reliability
   - 7.1 Optimistic updates
   - 7.2 Stale-while-revalidate
   - 7.3 Prerendering
   - 7.4 Image placeholders (BlurHash / ThumbHash)
   - 7.5 Idempotency keys
8. Microcopy
   - 8.1 Cut the filler words
9. Quick audit checklist

---

## 1. Clarity & feedback

### 1.1 Be specific with errors
**Principle:** Don't blame the whole form. Point to the exact field and say how to fix it.
**Why:** "Something went wrong" forces the user to guess which field failed and what's wrong with it. A field-level message turns a guessing game into a single correction.

- **Don't:** a banner under the form: "Something went wrong. Please try again."
- **Do:** red border on the Password field + message directly beneath it: "Use at least 8 characters."

**Details**
- Message sits directly under the field, linked with `aria-describedby`; set `aria-invalid="true"` on the field.
- Don't rely on red alone — add an icon or text (≈8% of men have some colour-vision deficiency). *(complement)*
- Copy formula: *what to do*, not *what's wrong*: "Use at least 8 characters", "Enter an email like name@example.com".
- Every error states the **exact condition plus the fix or constraint**. Vague or user-blaming words ("invalid", "not allowed", "You uploaded an invalid file") leave the person guessing what to change, and the "you did it wrong" framing adds friction on top.

| Vague / blaming | Exact condition + fix |
|---|---|
| You uploaded an invalid file | File exceeds the 10 MB limit |
| File type not allowed | File must be PDF, SVG, or JPG |
- Preserve what the user typed. Never clear a form on error.
- On submit with several errors, move focus to the first invalid field. *(complement)*
- Only server/system failures with no field to point at get a form-level message — and even then say what happened and what to do.

**Audit:** generic or user-blaming error copy ("invalid", "not allowed") with no stated limit or fix, form-level banners for field problems, colour-only error signalling, cleared inputs.

### 1.2 Validate inline, at the right moment
**Principle:** Catch mistakes as people type, not after submit.
**Why:** Instant, specific feedback fixes errors early and saves a frustrating resubmit.

- **Do:** `alex@` → red outline + "Enter a valid email address." `alex@example.com` → green outline + check + "Looks good!"
- **Timing** *(complement)*: validate on **blur** the first time; once a field has shown an error, re-validate on **input** so the error clears the moment it's fixed. Don't yell at someone who has typed one character.
- Success indicators are optional — use them for fields with real rules (email, username availability, password), not for every name field.

**Audit:** validation only on submit; errors firing on first keystroke; errors that don't clear once fixed.

### 1.3 Helpful errors (no dead ends)
**Principle:** Turn dead ends into a way forward.
**Why:** Explaining what went wrong and what to try next keeps people from leaving.

- **Do:** "No results for "portfolo"" → "Did you mean **portfolio**?" + primary "Search again" + secondary "Browse popular topics".
- Every error, empty-search and 404 state needs: (1) what happened in plain words, (2) at least one action.
- No error codes as the headline; put technical IDs in small text for support if needed.

**Audit:** screens whose only action is "OK" or browser-back; zero-result pages with no suggestion.

### 1.4 Live password strength
**Principle:** Guide people to a strong password live.
**Why:** Clear rules and live checks remove guesswork and failed attempts.

- **Do:** strength meter (e.g. 4 segments, "Weak / Fair / Good / Strong") + checklist that ticks as requirements are met. Show/hide toggle.
- Show requirements **before** the user types, not only after failure.
- *(complement)* Prefer length over composition rules where you control policy (NIST SP 800-63B). Allow paste so password managers work. Use `autocomplete="new-password"`.

**Audit:** hidden rules revealed only on error; no show-password toggle; paste blocked.

### 1.5 One-time-code autofill
**Principle:** Let the OS fill the SMS code so nobody switches apps to copy six digits.

- **[Web]** One input, not six boxes: `<input autocomplete="one-time-code" inputmode="numeric">`.
- **[iOS]** `textContentType = .oneTimeCode`. **[Android]** SMS Retriever / SMS User Consent API.
- The SMS ends with a domain-bound line like `@yourdomain.com #123456` so the browser can match it to the site (WebOTP).
- If you must show separate boxes visually, back them with a single real input so paste and autofill work.

**Audit:** split OTP inputs that break paste; missing `one-time-code` hint.

### 1.6 Show that it's working
**Principle:** Silence feels broken. Acknowledge every tap immediately.
**Why:** With no feedback, people tap again — and end up with duplicate orders, payments or messages.

- **Don't:** "Place order" button that stays the same after tapping → "click click click" → 3 orders placed.
- **Do:** swap the label for a spinner + progressive verb ("Placing order…"), disable the button while the request runs → 1 order placed.

**Details**
- Feedback within ~100ms (pressed state), loading state if the action takes >~300ms.
- Keep the button's width fixed when the label changes so the layout doesn't jump.
- Set `aria-busy="true"` / announce status for screen readers. *(complement)*
- Disabling the button is the UI half; idempotency keys (7.5) are the server half — do both for anything that creates a record or charges money.
- The loading state is one of six states every button needs (3.1).

**Audit (High severity if it creates records or charges money):** submit buttons with no loading state; buttons that stay enabled during requests.

---

## 2. Decisions & flow

### 2.1 One primary action per screen
**Principle:** Style shows importance. Only the main action gets the strongest style.
**Why:** Two or three buttons with the same weight make people stop and think. Hierarchy makes the expected path obvious while keeping alternatives available.

- **Don't:** "Cancel", "Preview" and "Publish" as three filled blue buttons; "Buy now" and "Add to cart" as identical filled buttons.
- **Do:** three tiers — **filled** primary ("Publish"), **outlined** secondary ("Preview"), **text-only** tertiary ("Cancel").

**Details**
- One filled primary per view/card/dialog.
- Primary is larger or wider, and placed where the eye ends (right side of a desktop dialog, full-width bottom on mobile).
- Labels are **verb + object** and name the outcome ("Publish", "Send invoice"), not "OK"/"Yes"/"Next"/"Send". A button should still make sense read on its own, without the heading above it (screen-reader button lists, quick scanning, a tired user at checkout).

| Context | Vague | Verb + object |
|---|---|---|
| Delete dialog | OK | Delete project (danger style, see 2.5) |
| Password reset | Send | Reset password |
| Cart checkout | Next | Pay $56.99 (include the amount when money moves) |
| Subscription cancellation | Yes | Cancel subscription |

- Steps inside a multi-step flow may keep "Continue" when the step is obviously part of a larger flow (2.3); the final commit button always gets the full verb + object.

**Audit:** two+ filled buttons side by side; vague labels (OK, Yes, Next, Submit, Send) on buttons that commit something; primary action below the fold.

### 2.2 Group related fields
**Principle:** Long forms feel shorter when fields are grouped the way people think about them.
**Why:** Random order (name, pincode, phone, city, email) forces context switching. Grouping (CONTACT: name, phone, email / ADDRESS: pincode + city) lets people answer in chunks.

**Details**
- Small uppercase group labels or `<fieldset>` + `<legend>`.
- Spacing: ~16px between fields inside a group, ~32px between groups — proximity communicates grouping before labels do.
- Short related fields can share a row on wider screens; stack on mobile.
- *(complement)* Follow local field order conventions. Use correct `autocomplete` and `inputmode` attributes. Ask only what you need.

**Audit:** ungrouped forms >5 fields; equal spacing everywhere; unrelated fields interleaved; missing autocomplete hints.

### 2.3 Progress steps
**Principle:** Show where people are and what comes next.
**Why:** Knowing how much is left makes long flows feel shorter and easier to finish.

- **Do:** stepper "Details ✓ — 2 Verify — 3 Finish" with completed / current / upcoming styled distinctly, a step title + one-line reason, and Back (secondary) + Continue (primary).
- Use for 3–7 steps. Keep entered data when going Back. *(complement)* `aria-current="step"`.

**Audit:** multi-step flows with no position indicator; Back that loses data.

### 2.4 Undo for reversible actions
**Principle:** For anything reversible, do it right away and offer Undo instead of asking first.
**Why:** Undo is faster than a dialog and still keeps people safe. Confirm dialogs on every action train people to click "Yes" without reading.

- **Do:** "✓ Message archived — Undo ✕", with a visible countdown bar.
- Duration **5–10 s**; pause the timer on hover/focus; `role="status"` so screen readers announce it.
- Behind it: a **soft delete** (flag + restore) or a **delayed request** (send the delete only after the toast expires).

**Audit:** confirm dialogs on reversible actions (archive, hide, remove from list); undo that doesn't actually restore.

### 2.5 Make destructive actions obvious
**Principle:** Make the scary button look scary. Then nobody clicks it by accident.
**Why:** "Are you sure? This action will be performed." with OK/Cancel hides what will be lost, so people click OK on autopilot.

- **Don't:** "Are you sure?" + blue "Cancel" + blue "OK".
- **Do:** "Delete "Q4 Report"?" + "This can't be undone." + outlined "Cancel" + **red "Delete file"**.

**Details**
- Use a confirm dialog only for **irreversible, high-cost** actions; otherwise use undo (2.4).
- Name the object in the title and the consequence in the body.
- The confirm button repeats the verb + object ("Delete file"), in the danger colour.
- *(complement)* Default focus on Cancel. For very destructive actions (deleting an account or workspace), require typing the name.

**Audit:** irreversible actions with no confirm; generic "Are you sure?"; destructive button styled like a normal one.

### 2.6 No guilt-trip dark patterns
**Principle:** When someone wants to leave, let them. Shaming them costs more trust than it saves.

- **Don't:** "Leaving already? Guess you don't want to grow as a designer." + big "Keep me subscribed" + tiny grey "no thanks, unsubscribe".
- **Do:** "You're unsubscribed. You won't get any more emails from us. Changed your mind? You can rejoin anytime." + outlined "Resubscribe".

**Also flag** *(complement)*: pre-checked consent boxes, hidden cancel paths, fake urgency timers, cancel buttons styled to look disabled, easy-in-hard-out flows, cookie banners where "Reject" takes more clicks than "Accept". Several are illegal under privacy and consumer-protection laws in many jurisdictions (e.g. GDPR, LGPD, FTC rules).

**Audit:** shaming copy, asymmetric button styling on exit/consent, extra steps to cancel.

---

## 3. States & guidance

### 3.1 Design every state
**Principle:** A button is a conversation. Every tap deserves a reply.
**Why:** One static button gives no feedback — people wonder whether their tap worked.

- **Do:** define **six states** for every interactive element: **default, hover, pressed, focused, loading and disabled** (focus ring details in 5.6). Example: "Pay $49" → darker on hover → darker still when pressed → visible ring when focused → spinner + "Paying…" when loading → greyed when disabled.
- **Loading is the one people skip.** Without it nothing tells the user the tap registered, so they tap again and trigger the action twice. See 1.6 for timing and idempotency (7.5).
- Keep the button's size stable across states so the layout doesn't jump when the label changes to "Loading…".
- At screen level, design **empty, loading, error, success and partial** states, not just the happy path.
- Hover doesn't exist on touch screens — pressed state carries the feedback there.

**Audit:** components missing any of the six states (loading and focused most often); screens with only the happy path.

### 3.2 Empty states
**Principle:** Turn "nothing here" into a clear next step.
**Why:** It removes confusion and points people to the one action that gets them started.

- **Do:** illustration/icon + "No saved items yet" + "Items you save will show up here." + one primary CTA "Explore products →".
- Three kinds *(complement)*: **first use** (explain value + start action), **user-cleared** ("Inbox zero"), **no results** (see 1.3).
- Keep page chrome (nav, filters) visible.

**Audit:** blank areas, bare "No data", empty tables with headers only.

### 3.3 Skeleton screens
**Principle:** Show the layout before the content arrives.
**Why:** Loading feels faster because people see the page taking shape — and nothing jumps when content arrives.

- Build the skeleton **from the same component** as the loaded state (a `loading` prop that swaps content for grey blocks), so sizes match and nothing shifts.
- Only show it if loading takes longer than **~300 ms**; under that, show nothing. Over ~10 s, add text progress.
- Subtle shimmer (1.5–2 s loop) or pulse; respect reduced motion.
- Spinners are for small in-place actions (a button submitting), not whole pages.

```css
.skeleton { background: linear-gradient(90deg, #ececec 25%, #f5f5f5 50%, #ececec 75%);
  background-size: 200% 100%; animation: shimmer 1.6s infinite; border-radius: 6px; }
@keyframes shimmer { to { background-position: -200% 0; } }
@media (prefers-reduced-motion: reduce) { .skeleton { animation: none; } }
```

**Audit:** full-page spinners; blank screens while loading; content that jumps when loaded; skeleton that flashes on fast loads.

### 3.4 Don't make people guess your icons
**Principle:** If it needs a tooltip to explain it, it needs a label.
**Why:** Icon-only buttons look clean, but people guess what they do and often guess wrong.

- **Don't:** a row of icon-only buttons (archive box, flag, share nodes).
- **Do:** icon + short label: "Archive", "Report", "Share".
- Keep icon-only for truly universal ones: close (×), search, back, menu — and still give them an `aria-label`.
- When space forces icon-only (dense toolbars), add a tooltip *and* make sure the action is labelled elsewhere (menu, command menu).

**Audit:** icon-only actions with ambiguous glyphs; missing accessible names.

### 3.5 Tooltips
**Principle:** Explain tricky terms right where they appear.
**Why:** Help on demand keeps the screen clean while answering questions in context.

- **Do:** "Conversion rate ⓘ" → "**Conversion rate** — The share of visitors who completed checkout this month."
- *(complement)*: supplementary info only — never hide requirements, errors or prices in a tooltip. Works on hover **and** keyboard focus; on touch, use a tap-to-open toggletip. One or two sentences. Hover delay ~300–500 ms, instant on focus; Esc dismisses. Show the action's keyboard shortcut in the tooltip when it has one (3.7).

**Audit:** unexplained jargon/metrics; essential info only in tooltips; hover-only triggers on mobile.

### 3.6 Autocomplete
**Principle:** Predict what people want while they type.
**Why:** Less typing, fewer spelling errors, faster paths to the right result.

- **Do:** suggestion list under the input, matched portion in **bold**, highlighted active row.
- *(complement)*: start after 1–2 characters; debounce ~150–300 ms; 5–8 suggestions; ↑↓ / Enter / Esc; ARIA combobox pattern; recent searches on focus when empty. Never overwrite what the user is typing.

**Audit:** search with no suggestions; suggestions not keyboard-navigable.

### 3.7 Command menu & shortcut hints
**Principle:** Power users shouldn't have to hunt with the mouse.

- **Command menu** **[Web]**: ⌘K / Ctrl+K opens a search over every page and action, fully usable with the keyboard alone. Only worth it in apps people use daily (dashboards, editors, internal tools) — skip for marketing sites or occasional-use flows.
- **Shortcut hints**: show each action's shortcut in menus, tooltips and the command menu. Show **⌘** on Mac and **Ctrl** elsewhere (detect via `navigator.userAgentData?.platform` or `navigator.platform`).
- Shortcuts must **not fire while focus is in a text field** (`input`, `textarea`, `[contenteditable]`), except the command-menu opener.

**Audit:** daily-use apps without keyboard access to actions; shortcuts that hijack typing; hints showing ⌘ on Windows.

---

## 4. Visual craft

### 4.1 Keep text readable
**Principle:** If it fails a contrast check, it isn't a design choice. It's a bug.
**Why:** Light grey on white and pale fills with white text look soft on a designer's monitor and disappear in sunlight or for people with low vision.

- **Don't:** wallet balance in pale grey; white "Continue" on a pale blue fill (~1.3:1).
- **Do:** near-black balance; white "Continue" on a deep blue fill (~5.7:1).

**Values (WCAG 2.2 AA)**
- Body text and button labels: ≥ **4.5:1**. Large text (≥24px, or ≥18.66px bold): ≥ **3:1**. UI components and focus indicators: ≥ **3:1**.
- On white, the lightest grey that passes 4.5:1 is about **#767676**.
- **Skip pure black** for text: use a soft near-black (`#1E1E1E`, `#111`, `#1a1a1a`). Pure `#000` on pure white is harsh and creates halation, especially in dark mode (use `#121212`-ish backgrounds there, not `#000`).
- **Left-align body text.** Centered paragraphs have a ragged left edge, so the eye can't find the next line. Centre only short headings or one-line captions.
- **Line height 1.4–1.6** for body text (headings tighter, ~1.1–1.3). Body ≥16px on mobile (also prevents iOS input zoom). Line length 45–75 characters.
- Disabled states are exempt from contrast rules but must look intentional — and the main CTA should never *look* disabled when it isn't.

**Audit:** measure or estimate contrast for secondary text, placeholders, labels on coloured buttons, text over images; centered paragraphs; cramped line height.

### 4.2 Spacing on an 8pt grid
**Principle:** Even gaps of 8, 16, 24 feel calm. Random gaps (6, 22) feel off even when people can't say why.

- Spacing scale: **4, 8, 12, 16, 24, 32, 48, 64**. Use 4 only for tight internal gaps (icon-to-label).
- Same relationship → same gap. Larger gaps separate groups (see 2.2).
- Define the scale as tokens and use them everywhere instead of ad-hoc pixel values.

```css
:root { --space-1: 4px; --space-2: 8px; --space-3: 12px; --space-4: 16px;
        --space-6: 24px; --space-8: 32px; --space-12: 48px; --space-16: 64px; }
```

**Audit:** off-grid values (5, 7, 13, 22px); inconsistent gaps between equivalent elements.

### 4.3 Shadows, not borders
**Principle:** A layered shadow adds depth and works on any background.
**Why:** A 1px `#e4e4e7` border looks fine on white and muddy on grey or tinted backgrounds. Several soft shadows read as elevation everywhere.

```css
--shadow-sm: 0 0 0 1px rgb(0 0 0 / 0.04), 0 1px 2px rgb(0 0 0 / 0.06), 0 2px 4px rgb(0 0 0 / 0.04);
--shadow-md: 0 0 0 1px rgb(0 0 0 / 0.04), 0 2px 4px rgb(0 0 0 / 0.05), 0 8px 16px rgb(0 0 0 / 0.06);
```
- *(complement)* In dark mode, use a lighter surface or a faint `rgb(255 255 255 / 0.08)` ring instead. Keep borders for inputs and table dividers.

**Audit:** hairline borders on cards over tinted backgrounds; single harsh shadows.

### 4.4 Concentric & continuous corners
**Principle:** Outer radius = inner radius + padding. Same radius on both looks off.
**Why:** With equal radii the gap between the two curves is uneven — thick at the corners, thin on the sides.

- **Examples:** inner 16 + padding 8 → outer **24**. Inner 22 + padding 22 → outer **44**. (A design that "rounds everything 16" breaks this whenever surfaces nest.)
```css
.card { --pad: 8px; --inner: 16px; padding: var(--pad); border-radius: calc(var(--inner) + var(--pad)); }
.card > .media { border-radius: var(--inner); }
```
- Cap the outer radius when padding is large, so it doesn't become a pill.

**Continuous corners (squircles):** a smoother curve with no visible point where the straight edge meets the arc.
- **[iOS]** `RoundedRectangle(cornerRadius: r, style: .continuous)`; UIKit `layer.cornerCurve = .continuous`.
- **[Web]** add `corner-shape: squircle;` next to the existing `border-radius`. Only Chromium draws it; other browsers ignore it and keep the normal radius, so it's safe progressive enhancement.
- **[Android/RN]** no native equivalent everywhere; use a squircle shape library only if the design system calls for it.

**Audit:** nested rounded elements (image in card, button in input, card in sheet) with matching radii.

### 4.5 Balance headlines
**Principle:** `text-wrap: balance` on titles, `pretty` on paragraphs. No lone words.
```css
h1, h2, h3, .title { text-wrap: balance; }
p, li, figcaption  { text-wrap: pretty; }
```
- `balance` evens out line lengths in short blocks (~6 lines max); `pretty` avoids a single orphan word on the last line.

**Audit:** headlines with one word on the last line; ragged two-line titles.

### 4.6 Tabular numbers
**Principle:** Numbers that change or line up in columns should use equal-width digits.
**Why:** Proportional digits make timers wiggle as they tick and price columns misalign.

- **[Web]** `font-variant-numeric: tabular-nums;` on timers, prices, counters, balances and table columns. Right-align numeric columns.
- **[iOS]** `.monospacedDigit()`. **[Android]** `fontFeatureSettings = "tnum"`. **[RN]** `fontVariant: ['tabular-nums']`.

**Audit:** countdowns or counters that jitter; misaligned figures in tables.

### 4.7 Semantic colours for status badges
**Principle:** A status badge's colour should tell the status before the label is read. Use clear, semantic colours, not random or all-neutral ones.
**Why:** A table where "Active", "On hold" and "Expired" are all the same grey forces people to read every row. Colour is the fastest signal in a dense list, but only if it means the same thing everywhere.

- **Don't:** grey badges for every status; arbitrary hues picked for variety; red for something that isn't a problem.
- **Do:** one fixed mapping, used across the whole product:

| Meaning | Colour | Typical statuses |
|---|---|---|
| Positive / running | Green | Active, Paid, Complete, Approved |
| Needs attention | Amber / orange | On hold, Pending, Expiring soon |
| Negative / failed | Red | Expired, Failed, Overdue, Rejected |
| Informational / in progress | Blue | New, In review, Syncing |
| Neutral / inactive | Grey | Draft, Archived, Inactive |

**Details**
- Style: tinted background + darker text of the same hue, with the text label always present. Colour supports the label, never replaces it (colour-vision deficiency, 1.1); a small dot or icon helps further.
- Text on the tint must meet 4.5:1 (4.1). These pairs do (verified): green `#166534` on `#DCFCE7` (6.5:1), amber `#92400E` on `#FEF3C7` (6.4:1), red `#B91C1C` on `#FEE2E2` (5.3:1), blue `#1D4ED8` on `#DBEAFE` (5.5:1), grey `#3F3F46` on `#F4F4F5` (9.5:1). Adapt the hues to the brand, but re-check the ratio.
- Same status → same colour on every screen, in tables, cards, filters and charts. Don't reuse the brand colour for a status.
- Keep the palette small (4–5 meanings). Categories with no inherent meaning (tags, projects) shouldn't borrow status colours.

```css
.badge { padding: 2px 8px; border-radius: 999px; font-size: 12px; font-weight: 500; }
.badge--success { background: #DCFCE7; color: #166534; }
.badge--warning { background: #FEF3C7; color: #92400E; }
.badge--danger  { background: #FEE2E2; color: #B91C1C; }
.badge--info    { background: #DBEAFE; color: #1D4ED8; }
.badge--neutral { background: #F4F4F5; color: #3F3F46; }
```

**Audit:** status columns where every badge looks the same; random colours per status; the same status in different colours on different screens; colour as the only signal; low-contrast badge text.

---

## 5. Touch & navigation

### 5.1 Make them easy to tap
**Principle:** Design for thumbs, not cursors.
**Why:** A 24px button is smaller than a fingertip. People miss it and tap twice — or hit its neighbour.

- **Do:** tap targets at least **44×44 pt (iOS)** / **48×48 dp (Android)**; WCAG 2.2 absolute minimum 24×24 CSS px. Leave **≥ 8px** between adjacent targets.
- The *visual* icon can be smaller; extend the *hit area*:
  - **[Web]** padding, or a `::before` pseudo-element with negative inset.
  - **[RN]** `hitSlop={{ top: 10, bottom: 10, left: 10, right: 10 }}` or padding.
  - **[iOS/Android]** `contentShape` / `minimumInteractiveComponentSize`.
- Hit areas must not overlap neighbours.
- Put frequent actions in the thumb zone (bottom half on phones).

**Audit:** small icon buttons (close, kebab, chevrons) with tiny hit areas; tightly packed links.

### 5.2 Safe-area insets
**Principle:** Nothing tappable sits under the notch, the Dynamic Island or the home indicator.

- **[Web]** `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">` then pad edges with `env(safe-area-inset-top|right|bottom|left)` — e.g. `padding-bottom: calc(16px + env(safe-area-inset-bottom));` on bottom bars.
- **[RN]** `react-native-safe-area-context` (`SafeAreaView` / `useSafeAreaInsets`).
- **[iOS]** respect `safeAreaInsets`; let backgrounds bleed but not controls. **[Android]** edge-to-edge with `WindowInsets` handling.

**Audit:** bottom bars or FABs touching the home indicator; headers under the notch in landscape.

### 5.3 Swipe-to-dismiss sheets
**Principle:** Bottom sheets follow the finger and close on distance or a quick flick.

- Close when dragged past ~25–30% of the sheet height **or** released with enough downward velocity, otherwise spring back.
- Always keep a visible **close button** too — not everyone can or will swipe, and screen-reader users need it.
- **[iOS]** `.presentationDetents([.medium, .large])`. **[RN]** `@gorhom/bottom-sheet`. **[Web]** Vaul (or equivalent). **[Android]** Material `ModalBottomSheet`.

**Audit:** sheets that can only close via button, or only via swipe; sheets that don't track the finger.

### 5.4 Predictive back
**Principle:** **[Android]** The back swipe should preview the previous screen before committing.

- Move custom back handling to `OnBackPressedCallback` (Views) or `PredictiveBackHandler` (Compose); remove `onBackPressed()` overrides.
- Enabled by default when targeting Android 16; earlier, opt in with `android:enableOnBackInvokedCallback="true"`.

**Audit:** deprecated `onBackPressed` overrides; custom back logic that breaks the system animation.

### 5.5 Safe triangle for hover menus
**Principle:** **[Web/desktop]** A hover menu shouldn't switch submenus while the cursor travels diagonally toward the one that's open.

- Use Floating UI's `safePolygon()` or the menu library's built-in equivalent (Radix, React Aria and Headless UI handle this).
- Add a short close delay (~100–300 ms) as a fallback.

**Audit:** nested hover menus that close or swap when crossing a neighbouring item.

### 5.6 Visible focus & labels *(complement)*
- Never `outline: none` without a replacement. Use `:focus-visible` with a ≥2px ring at ≥3:1 contrast.
- Every input has a visible label; placeholders are examples, not labels.

---

## 6. Motion

All motion respects reduced motion (6.4).

### 6.1 Ease out, not linear
**Principle:** Things that enter should start fast and settle. Linear motion feels mechanical.
```css
--ease-out: cubic-bezier(0.22, 1, 0.36, 1);
--ease-in:  cubic-bezier(0.55, 0, 1, 0.45);
--ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
```
- **Entering**: ease-out. **Exiting**: ease-in, faster (~70% of enter). **Moving on screen**: ease-in-out.
- Durations: micro-interactions 100–200 ms, small elements 150–250 ms, modals/sheets 250–350 ms. Rarely above 400 ms.
- Animate `transform` and `opacity`, not layout properties.
- Linear is fine for progress bars, shimmer and spinners.

### 6.2 Interruptible animations
**Principle:** If the user can interrupt it, it should turn around from where it is, at the speed it's going.

- Use **springs** for anything the user can drag, toggle or reverse mid-way (sheets, drawers, toggles, cards). **[iOS]** SwiftUI springs / `UIViewPropertyAnimator`. **[RN]** Reanimated `withSpring`. **[Web]** Motion (Framer Motion), react-spring, or CSS transitions (which retarget) — **not CSS `@keyframes`**, which restart from the beginning.
- **Never block input** while something animates.

**Audit:** keyframe animations on interactive elements; UI that ignores taps during transitions.

### 6.3 View transitions
**Principle:** **[Web]** Let elements visibly move between states instead of cutting.

- Same-page state changes: `document.startViewTransition(() => updateDOM())`.
- Between pages (MPA): `@view-transition { navigation: auto; }`.
- Give elements that persist across views the same `view-transition-name` (unique per page).
- Keep them under **300 ms**; feature-detect and fall back to an instant change.

### 6.4 Reduced motion
- **[Web]** `@media (prefers-reduced-motion: reduce)` — replace movement with a short fade or nothing. **[iOS]** `accessibilityReduceMotion`. **[Android]** check animator duration scale. **[RN]** `AccessibilityInfo.isReduceMotionEnabled()` / Reanimated `useReducedMotion`.
- Disable view transitions, parallax, autoplaying motion and shimmer under reduced motion.

---

## 7. Perceived speed & reliability

### 7.1 Optimistic updates
**Principle:** Small, low-risk actions update the screen immediately and roll back if the request fails.

- Good for likes, checkboxes, toggles, renames, reordering.
- On failure: revert the UI and show a specific error with retry.
- **[Web/React 19]** `useOptimistic`; TanStack Query / SWR have `onMutate` + rollback patterns.
- **Never** for payments, orders, or anything where a false "done" costs money or trust.

### 7.2 Stale-while-revalidate
**Principle:** Show cached data instantly, refetch in the background.

- Revalidate on mount, on window focus and on network reconnect (SWR, TanStack Query do this by default).
- **Not** for balances, stock counts, prices at checkout, or anything where old data costs money — show fresh data or a loading state there.

### 7.3 Prerendering
**Principle:** **[Web]** Load likely next pages before the click.

- Speculation Rules with `"eagerness": "moderate"` for same-site links.
- **Exclude** logout and any link that changes data (GET links with side effects).
- First check what the router already prefetches (Next.js `<Link>`, Remix, Astro) to avoid doubling up.

```html
<script type="speculationrules">
{ "prerender": [{ "where": { "and": [
    { "href_matches": "/*" },
    { "not": { "href_matches": "/logout" } },
    { "not": { "selector_matches": "[data-no-prerender]" } } ] },
  "eagerness": "moderate" }] }
</script>
```

### 7.4 Image placeholders (BlurHash / ThumbHash)
**Principle:** Show a blurred preview at the image's exact size while the real image loads.

- Generate and store a BlurHash or ThumbHash (plus width/height) with each uploaded image — this needs backend work at upload time.
- Render the placeholder at the final aspect ratio (`aspect-ratio` or explicit width/height) so nothing shifts; fade the real image in.

### 7.5 Idempotency keys
**Principle:** A retry must never create a second order or charge.

- Generate a UUID when the user **starts** a payment or any record-creating action; send it as the `Idempotency-Key` header on every retry of that action.
- Make your own API honour it (store key → result; return the stored result on repeats).
- Disable the button while the request runs (1.6).
- Needs backend work — if it isn't possible, flag it rather than skip silently.

---

## 8. Microcopy

Words are interface. Related copy rules live where the pattern lives: verb + object button labels (2.1), errors that state the exact condition and fix (1.1, 1.3), confirm dialogs that name the object (2.5), and non-shaming exit copy (2.6).

### 8.1 Cut the filler words
**Principle:** Shorter reads faster and doesn't clutter the screen.
**Why:** Toasts, banners and badges are glanced at, not read. Words like "Your", "has been" and "successfully" add length without adding information, since the check icon and the toast already say it worked.

- **Don't:** "Your file has been successfully uploaded" / "Your form has been successfully submitted and received".
- **Do:** "File uploaded" / "Form submitted".

**Details**
- Pattern: **object + past participle** ("File uploaded", "Message archived", "Invoice sent"). Drop "Your", "has been", "successfully", "please", "Oops!", "Just".
- Success toasts: aim for 2–4 words. Keep the detail that changes meaning or helps verification ("Invoice sent to ana@example.com"), cut the rest.
- Brevity has limits: **errors and destructive confirmations need their full explanation** (1.1, 2.5). Never trade the fix or the consequence for fewer words.
- Use the same phrasing for the same event everywhere ("uploaded", not "uploaded" in one place and "added" in another).

**Audit:** toasts or banners longer than one line for a routine success; "successfully", "has been" or "Your … has been" in status messages; inconsistent wording for the same event.

---

## 9. Quick audit checklist

Clarity & feedback
- [ ] Errors are field-level, actionable, not colour-only
- [ ] Error copy states the exact condition + fix ("File must be PDF, SVG, or JPG"), never "invalid" or "not allowed"
- [ ] Validation on blur, re-validates on input after error
- [ ] Every error / zero-result state has a next action
- [ ] Password rules visible up front, checked live, paste allowed
- [ ] OTP: single input with `one-time-code`
- [ ] Every submit shows loading and blocks repeat taps

Decisions & flow
- [ ] One filled primary per view; outlined secondary; text tertiary; verb + object labels ("Reset password", "Pay $56.99"), not OK/Yes/Next
- [ ] Long forms grouped; spacing reflects groups
- [ ] Multi-step flows show position; Back keeps data
- [ ] Undo (5–10 s, `role="status"`) for reversible; confirm only for irreversible
- [ ] Destructive confirms name the object, the consequence, and use a red verb button
- [ ] Exits and consent are as easy as entry; no shaming copy

States & guidance
- [ ] All six button states defined: default / hover / pressed / focused / loading / disabled
- [ ] Empty, loading, error states designed
- [ ] Skeletons from the same component, only after ~300 ms
- [ ] Icons have labels (except universal ones)
- [ ] Jargon explained via tooltip; nothing essential hidden in one
- [ ] Daily-use app: ⌘K menu, shortcut hints with correct modifier, no firing while typing

Visual craft
- [ ] Text and button labels ≥ 4.5:1 (large ≥ 3:1); no pure black
- [ ] Body text left-aligned, line-height 1.4–1.6, ≥ 16px on mobile
- [ ] Spacing on the 8pt scale
- [ ] Elevation via layered shadows (dark mode handled)
- [ ] Nested radii concentric; continuous corners where supported
- [ ] Headings balanced, paragraphs pretty
- [ ] Changing numbers use tabular figures
- [ ] Status badges use one semantic colour mapping (green / amber / red / blue / grey) with a text label and ≥ 4.5:1 text

Microcopy
- [ ] Routine success messages are short ("File uploaded"), no "Your … has been successfully …"

Touch & navigation
- [ ] Targets ≥ 44pt / 48dp with ≥ 8px spacing
- [ ] Safe-area insets respected
- [ ] Sheets swipe to dismiss and keep a close button
- [ ] Android predictive back supported
- [ ] Hover submenus use a safe triangle
- [ ] Visible focus rings

Motion
- [ ] Entering motion ease-out, sensible durations
- [ ] Interruptible elements use springs, never block input
- [ ] View transitions < 300 ms with fallback
- [ ] Reduced motion respected everywhere

Perceived speed & reliability
- [ ] Optimistic updates for small actions (never payments)
- [ ] Stale-while-revalidate for non-critical data
- [ ] Prerendering configured, excluding logout and mutating links
- [ ] Image placeholders at exact size
- [ ] Idempotency keys on payments and record creation
