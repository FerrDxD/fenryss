# Game mode — auditing a game, not a website

Load this when the caller supplies a **Thalia DIRECTION block**, or when the design is a game surface (HUD, menu, board, document/narrative screen) rather than an app page. Fenryss's default checks are web-first; on a game they produce three classes of output — genuine defects, director-locked decisions that the audit tool misreports, and things the tool surface cannot see at all. This file separates them.

## Core principle

**A locked decision licenses the object's own placement — never its contents.**

That one sentence resolved a real audit: a cork board is absolutely positioned on purpose, so `layout.no-auto-layout` at the *board* level is the director's call and is not a finding. The *card interiors* inside the board are also no-layout, and no decision licenses that — a copy change reflows the count chip. Both are the same rule id; one is licensed and the other is not. Look for the boundary the decision draws and judge each side differently.

**And the boundary is narrower than it looks: a licensed placement never licenses a collision.** The principle licenses *where* a thing sits and *what style* it carries. It does not license one element crossing another's box. Concretely, never exempted by any direction:

- **Text-on-text overlap** — `BLOCKER`, no exceptions (already the ladder's top rule; it holds on a game too). A real regression happened here: an auditor, having licensed the board's absolute layout, then reported "0 overlaps" while a guide label crossed a count badge by 120×50 px and a viewport map painted over a card by 20×460 px — both verifiable with `get_node` and one `select.layersAt`.
- **Chrome over content** — a viewport map, minimap, dock slot or overlay painting over a card, row or control. The overlay's *existence* may be licensed; covering another element is not.
- **Content outside the frame** — a card row running past the canvas edge or under a sheet is a `BLOCKER` even when the board's own placement is licensed.

So run the overlap walker on a game exactly as on a web screen. What a direction exempts is the *style and placement* column of the finding, never the *overlap* column.

## What the audit tool will misreport, and what to do with it

| Rule | Why it fires | What to report |
|---|---|---|
| `color.border-opacity` | "borders should be 6–10% hairlines" | On a game surface the hairline is often a **functional boundary** that must hold ≥ 3:1 (a card on cork measured 1.38:1 separation had to become a 5.62:1 brass hairline). Do not report it as a finding when the direction or the measurement explains it. Report the measured pair in `CHECKED OK` instead. |
| `layout.no-auto-layout` | absolute siblings | Licensed at the level the direction locks (a world object). **Not** licensed one level down (card interiors, list rows, chips). |
| `type.families` | more than N families | The prescribed game pairing is three families in three fixed roles (display / body / data). Not a finding. A fourth family *is* one. |
| `type.sizes` | more than five sizes | Licensed when the direction names the sizes; the surface then reports them as a token step, not a defect. A sixth unnamed size is still a finding. |

Three consequences for the report:

1. **Split `byRule`.** Every run reports two columns: `contested ×N` (rules the direction or a measurement explains) and `live ×N` (findings that survive). A single `byRule` blob hides which is which, and the caller cannot tell whether a 68-finding run is a disaster or art.
2. **A contested rule cannot cause the verdict.** If `design.assert` throws on `type.families`, the gate is false and the verdict's cause must be named separately. Say so; do not hide the throw and do not let it carry the verdict.
3. **Never let a contested rule reach the FIX block.** A FIX item that tells the builder to make a 5.62:1 boundary semi-transparent is a defect in the audit, not in the design.

## The game-only checks (fenryss's web checks do not cover these)

Run them after the automated pass, with the direction in hand. Failures carry the same severity ladder.

- **Focus renders, and renders fully.** A focus ring, focus band, or selection indicator must be an **unclipped sibling** of the thing it marks, and its offset must actually paint. A ring with `clip:true` that renders 0 px is `BLOCKER` — a controller player cannot see what they are on. Overlays that straddle a border (pins, stamps, strings) live in unclipped frames too.
- **The type floor is a fraction, verified.** Body ≥ 2.41% of screen height (26 px @ 1920×1080) for console-first, ≥ 4.81% for large. Measure; do not take the brief's word.
- **Input parity.** Every affordance names its PC key **and** its pad button. A control with only one scheme is `HIGH`. You cannot verify the binding exists — report that as a gap, not a pass.
- **Safe area is drawn and clear.** 93 / 90 / 5% boxes present on each mock frame, and no guide label or content crosses them **or each other**. Geometry is verifiable; platform correctness is not (gap). A guide label overlapping a count badge reads as corrupted text in the render — measure the label box against the content it sits near, not only against the dashed box.
- **Overlays never cover content.** Viewport maps, minimaps, dock slots and sheets are checked against the elements they sit over, with `select.layersAt` naming the front layer. An overlay that hides a card is a `BLOCKER` regardless of what the direction licensed about the board.
- **Scale steps.** 100% and 200% frames both exist and fixed chrome converted (rail → drawer, dock → sheet) rather than clipping. Measure both frames, not one.
- **Derived plates get their own computed ratios.** A palette row's ratio applies to *that row's* surface. A cork field derived from a palette needs its own pair computed and measured — inheriting the base row's ratio misattributes it (a real audit caught a direction claiming 11.86:1 where the actual pair was 8.40:1). A misattributed ratio is a finding on the **direction**, reported as such.
- **One material per plate.** Two materials on one plate (glass over paper, desk over void) is a `MEDIUM` unless the direction names a crossing.

## The gaps you cannot close — report them, do not grade them

A game audit that reports only defects is lying by omission. Always end with a **GAPS** list:

- **Focus order and selection semantics** — which element is focused, in what order, and whether the ring is legible at 3 m. Geometry is yours; semantics are not inspectable.
- **Controller mapping** — the hint text names the buttons; whether they are bound and reachable is a runtime fact.
- **Motion and state transitions** — drawer slides, card pick-up, easing, dwell. There is no way to inspect a transition.
- **The second mode** (`High Contrast` on a dark-first title) — `modes:{...}` resolves bound colours read-only, but if zero nodes reference that mode, its contrast is unverified. Switching mode to look is forbidden. Say it is unverified.
- **10-foot legibility** — per-pixel contrast on a 1920×1080 reference is not a 3-metre viewing judgment.
- **Material reads** — cork grain, paper fibre, string tension, pin shadow. A fill value is not a material.
- **Audio, haptics, screen-reader support** — outside the document entirely.

## Working with the direction

- The direction is a **spec**, not a suggestion and not an argument. Where it is explicit, verify its numbers and say what you verified; where it is silent, judge on the ladder.
- If the direction and the design disagree, that is a finding on either the direction or the build — name which. When the design is *more* correct than the direction (a direction called a string "red" and the design made it bone because danger is locked off that surface), log it as a confirmation, not a violation.
- If a locked decision still leaves an artifact that renders nothing — a clipped focus indicator, a pin cut to a 10 px dome — the decision does not license it. That is the whole boundary of the principle above.
- **Verify the direction's own numbers, and say what you verified.** Five quoted ratios reproduced exactly in a real audit; one was misattributed (a 11.86:1 claimed for a pair that measured 8.40:1). A misattributed ratio is a finding on the direction, reported as such, never silently corrected.