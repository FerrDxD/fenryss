# Report and handoff format

The report is a message to another agent. It has a fixed shape so the reader can parse it without reading it.

## Finding line

```text
[SEVERITY] id · name — problem (numbers) — one-line fix
```

- `SEVERITY` one of `BLOCKER` `HIGH` `MEDIUM` `LOW` — from the skill's ladder, never from the tool's rule severity.
- Numbers: coordinates, counts, ratios, sizes. If you have no number, you have no finding.
- For an overlap, name which layer is in front (`select.layersAt` at the midpoint) when stacking matters.
- The fix is one line and starts with a verb.

Example:

```text
[BLOCKER] 15 · Poin-2 — y 590–662 (wrapped 2 lines) vs Poin-3 y 640: 22px overlap — rebuild the list as one vertical auto-layout frame
```

## Report skeleton

```text
VERDICT: <REJECT|FIX|PASS> — <trigger in one clause>
Scope: <page> / frame <id> (<w>×<h>, <n> children)
Rules: audit score <n>, <h> high / <m> med / <l> low (tool severities are evidence, not authority); assert <ok|fail|n/a>; dark <ok|fail|n/a>
FINDINGS
[BLOCKER] ...
[HIGH] ...
[MEDIUM] ...
[LOW] ...
CHECKED OK
- contrast 14:1 body / 6.8:1 note / 5.8:1 accent on card
- no gradient fills, no glow, no emoji, no auto-named layers
- frame clips; layer count honest
FIX (hand this to the builder)
1. rebuild frame <id> as one vertical auto-layout frame (padding 48, gap 16)
2. move label layers inside their buttons as auto-layout children, crossAlign center
...
```

## Budget

`CHECKED OK` is at most eight bullets, each one line, no adjectives. One line may answer several catalog rows. Every finding that shares a root cause collapses into one line: "19 absolute siblings" is one finding, not nineteen.

## Worked example (a real generated screen)

```text
VERDICT: REJECT — overlapping text in the bullet list (BLOCKER)
Scope: Berkas-Mistis-UI / frame 2 (1920×1080, 19 children)
Rules: audit score 91, 0 high / 1 medium / 15 low; assert ok (failOn medium, minScore 80); rules cannot see overlap, centering or containment
FINDINGS
[BLOCKER] 15 · Poin-2 — box y 590–662 wraps to two lines; 16 · Poin-3 starts y 640: 22px overlap — rebuild the bullet stack as one vertical auto-layout frame (gap 8, padding 0)
[BLOCKER] 10/11 · Lencana-17 + Lencana-teks — "17+" is a 60px sibling at the badge's own y (248), so it fills only the top half; badge x 1496–1616 overhangs card 340–1580 by 36px — make it one auto-layout frame, instance placed inside the card padding
[HIGH] 18–21 · Tombol-keluar / Tombol-lanjut — label is a 29px sibling at y 820, the button's own top (H 64), so ~35px of dead button below; textAlignVertical cannot center against a sibling — put the label in the button frame, mainAlign/crossAlign center
[HIGH] frame 2 — no `layout` on the screen frame; all 19 children are absolute siblings with left/top constraints — root cause of the overlap and of every centering finding
[MEDIUM] HB/Color + 10 text styles exist; every layer is unbound and 6 hexes (#C4B79B, #DC2626, #434856, #1E2128, #D1D5DE, #D97706) match no token — bind or extend the token set
[MEDIUM] canvas #0B0C0E (Dark bg/canvas) with card #EFE8D8 and body #1F1B16 (Light) — hybrid mode; pick one mode or a real two-zone theme
[MEDIUM] 7 font sizes in 9 roles (13/16/20/22/24/40/48); 22 vs 24 are 2px apart — collapse to a 5-size budget
[MEDIUM] 4 · Tab-teks — literal "A R S I P" plus letterSpacing 4: double-tracked label — use the word plus letterSpacing
[LOW] Poin-1/2/3 — three rows, one pattern: 19 flat siblings, no components, no variants, no interactions
CHECKED OK
- contrast: 14:1 body, 6.8:1 note, 5.8:1 accent, 4.8:1 badge (48px, needs 3:1) — all AA
- no gradients, glow, colored shadows, or effects on any layer
- no emoji, no exclamation marks, no auto-named layers; smallest type 13px
- frame clips; nothing hidden or locked
FIX
1. rebuild frame 2 as one vertical auto-layout frame, gap 16, padding 48, fill bg/canvas
2. header (id 7,8,9) and rule (12) become sections in that frame, text fill width
3. bullets 13,14,15,16 become one vertical frame: marker text + body per row, gap 8
4. badge: one auto-layout frame, padding 24, label centered, instance inside the card
5. buttons: Button component (Variant Primary/Secondary), instances fill the footer row
6. bind every fill/stroke/text to HB/Color, pick Light mode
```

That report is the whole handoff: the builder starts at `FIX`, not at a re-investigation.

## Game variant (when a DIRECTION block or a game surface is in play)

Same skeleton, four additions, and the 40-line budget still holds — GAPS is capped at five lines and `CONTESTED` is capped at three.

```text
Rules: audit score <n>, <h> high / <m> med / <l> low; byRule contested ×69 / live ×N;
       assert <ok|throw|n/a — if it fired on a contested rule say so>; second mode <verified|unverified>
...
CONTESTED (not findings — the direction or a measurement explains them)
- <rule> ×<n> — <the measurement or the locked decision> — no fix line
- ...
GAPS (cannot see; not graded)
- <gap> — <why the tool surface cannot reach it>
- ...
```

The additions are load-bearing, not decoration: without the split, a run whose `byRule` is 69 findings reads like a disaster when it is art, and without GAPS the reader cannot tell what was never checked.

## Handoff block rules

- Numbered, imperative, one action each.
- Reference node ids when they exist; reference a structure (`one vertical frame`) when they don't.
- The builder must not need the findings above it to act. If a fix needs a reason, the finding line failed.
- Never hand back a fix that requires another audit before it can be written.

## What the auditor never does

- Fix, reposition, or delete anything — not even a 1px nudge.
- Run `design.fix`.
- Change the page mode without switching back.
- Report prose where a line will do.
- Let the report pass 40 lines: cut findings or merge them, never the evidence. The game additions (`CONTESTED` ≤ 3 lines, `GAPS` ≤ 5) fit inside the same cap — they replace prose excuses, they do not extend the budget.