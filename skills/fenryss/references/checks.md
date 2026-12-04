# Check catalog

Run every row, or name it not applicable. Order matters: automated first, then what it cannot see, then visual.

## Who covers what

| Covered by `design.audit` (cite, don't redo) | Invisible to it (manual, always) |
|---|---|
| whatever `byRule` shows fired in **this** file — spacing on grid, radius, contrast, font-size count, emoji, hype copy, auto-naming are candidates, never assumptions | sibling overlap, label centering, container containment, hybrid theme modes |

If a defect is visible in the render but absent from the audit's findings, that is not a contradiction — it is the audit's blind spot. Say so in the report. Read the report's `byRule` and `unchecked` to see which rules actually ran; on a file whose preset carries no radius rule, "no radius findings" means nothing, and you count `cornerRadius` yourself.

## Catalog

| # | Check | How | Pass | Severity if fail |
|---|---|---|---|---|
| 1 | Scope | `page.list`, `inspect_document {depth:2}` | screen id, size, child count recorded | — |
| 2 | Rule audit | `design.audit {ids:[<frameId>], preset:"strict"}` (frame brief) or `{scope:"page", preset:"strict"}` (page brief); with `ids` the tool answers `"scope":"selection"` | counts + score quoted, and `byRule` named | — |
| 3 | Gate | `design.assert {ids:[<frameId>], preset:"strict", failOn:"medium", minScore:80}` — it **throws** on failure, so catch it | ok:true, or catch the throw as evidence | never a finding; the verdict comes from the ladder |
| 4 | Sibling overlap | bounds walker below (its no-layout pass covers absolute siblings) | 0 text-on-text overlaps | `BLOCKER` |
| 5 | Containment | compare child `absoluteBounds` with parent's box (padding box when the parent has `padding`) | nothing overhangs its card/panel | `BLOCKER`, unless the brief names it a deliberate overlay (`MEDIUM`) |
| 6 | Auto-layout | frame `layout` present? | root frame has `layout`, no absolute siblings | `HIGH` |
| 7 | Text boxes | `sizingH`/`textAutoResize` per text layer | auto-layout text, or fixed width with no sibling below it in the same parent that a taller box would push | `HIGH` |
| 8 | Centering | label box center vs container box center | within 1px, or centered by `mainAlign`/`crossAlign` | `HIGH` |
| 9 | Button rows | heights and widths per instance | equal height; widths equal (fixed) or within 2px (`fill`) | `MEDIUM` |
| 10 | Components | `component.list`, `node.find {type:"INSTANCE"}` | repeated UI is instances | `MEDIUM` |
| 11 | Tokens | `variable.list`, fills/strokes/text per layer | all bound, no invented hex | `MEDIUM` |
| 12 | Style usage | `style.list` vs text layer styles | text styles used | `MEDIUM` |
| 13 | Theme mode | canvas vs card values | one mode, not a mix | `MEDIUM` |
| 14 | Type budget | distinct font sizes in the frame's subtree | ≤ 5; two sizes within 2px still count toward the five | `MEDIUM` |
| 15 | Contrast | compute ratio per real pair | 4.5:1 body, 3:1 large | `HIGH` if unreadable |
| 16 | Copy tells | read the characters, not the name | no hand-spaced literals, no italic-as-hierarchy | `LOW` |
| 17 | Naming | layer names | semantic, no `Frame 12` | `LOW` |
| 18 | Radius | count `cornerRadius` from `inspect_document`; only cite the audit if its `byRule` shows a radius rule fired | radius scale used | `LOW` |
| 19 | Render | one `screenshot` | matches the numbers | — |
| 20 | Clean exit | no write tool called; `dirty` and undo-history length unchanged | document untouched | — |
| 21 | Stacking evidence | `select.layersAt {x, y}` at an overlap midpoint | names the layer in front, or n/a when no overlap | — |

## Bounds walker (read-only)

```js
// Root the walk at the frame the brief names; at the page when it names the page.
const doc = await tools.figcraft.inspect_document({ depth: 6 });
const root = <frameId ? doc.pages.find(p => p.id === doc.currentPage).children.find(c => c.id === <frameId>) : doc.pages.find(p => p.id === doc.currentPage);
const problems = [];

const modeOf = n => (typeof n.layout === "string" ? n.layout : n.layout?.mode);
const box = n => n.absoluteBounds;
const inter = (a, b) => {
  const ox = Math.min(a.x + a.width, b.x + b.width) - Math.max(a.x, b.x);
  const oy = Math.min(a.y + a.height, b.y + b.height) - Math.max(a.y, b.y);
  return { ox, oy };
};
const contains = (outer, inner, tol = 1) =>
  inner.x >= outer.x - tol && inner.y >= outer.y - tol &&
  inner.x + inner.width <= outer.x + outer.width + tol &&
  inner.y + inner.height <= outer.y + outer.height + tol;

function walk(node) {
  const kids = node.children || [];
  const mode = modeOf(node);
  const hasBox = !!box(node) && node.type !== "PAGE";

  if (kids.length > 0 && !mode && hasBox) {
    // No-layout parent: every child must stay inside the parent's box.
    for (const k of kids) {
      if (!contains(box(node), box(k))) {
        problems.push({ kind: "child-outside-parent", sev: "BLOCKER", parent: node.name, child: k.id });
      }
    }
  }

  if (kids.length > 1 && mode) {
    // Auto-layout parent: siblings must be disjoint.
    for (let i = 0; i < kids.length; i++) {
      for (let j = i + 1; j < kids.length; j++) {
        const { ox, oy } = inter(box(kids[i]), box(kids[j]));
        if (ox > 1 && oy > 1) {
          problems.push({ kind: "overlap-in-layout", sev: "BLOCKER", parent: node.name, a: kids[i].id, b: kids[j].id });
        }
      }
    }
  }

  if (kids.length > 1 && !mode) {
    // Absolute siblings: the case a layout guard would silently skip.
    const texts = kids.filter(k => k.type === "TEXT");
    const rects = kids.filter(k => k.type !== "TEXT");
    const area = b => b.width * b.height;

    // Each text is compared with the smallest sibling rect that contains it,
    // so copy sitting on a card is not mistaken for an uncentered label.
    for (const t of texts) {
      const owners = rects
        .filter(r => contains(box(r), box(t)))
        .sort((a, b) => area(box(a)) - area(box(b)));
      const owner = owners[0];
      if (owner && box(t).height >= 0.3 * box(owner).height) {
        problems.push({ kind: "label-sibling-of-its-box", sev: "HIGH", parent: node.name, text: t.id, box: owner.id, fill: Math.round((box(t).height / box(owner).height) * 100) + "%" });
      }
      const partial = rects.find(r => {
        const { ox, oy } = inter(box(r), box(t));
        return ox > 1 && oy > 1 && !contains(box(r), box(t));
      });
      if (partial) {
        problems.push({ kind: "text-partly-over-rect", sev: "BLOCKER", parent: node.name, text: t.id, other: partial.id });
      }
    }

    for (let i = 0; i < texts.length; i++) {
      for (let j = i + 1; j < texts.length; j++) {
        const { ox, oy } = inter(box(texts[i]), box(texts[j]));
        if (ox > 1 && oy > 1) {
          problems.push({ kind: "text-overlap", sev: "BLOCKER", parent: node.name, a: texts[i].id, b: texts[j].id, overlap: Math.round(Math.min(ox, oy)) });
        }
      }
    }

    for (let i = 0; i < rects.length; i++) {
      for (let j = i + 1; j < rects.length; j++) {
        const A = rects[i], B = rects[j];
        if (contains(box(A), box(B)) || contains(box(B), box(A))) continue;
        const { ox, oy } = inter(box(A), box(B));
        if (ox > 12 && oy > 12) {
          problems.push({ kind: "shape-overhang", sev: "BLOCKER", parent: node.name, a: A.id, b: B.id, overlap: Math.round(Math.min(ox, oy)) });
        }
      }
    }
  }

  kids.forEach(walk);
}

walk(root);
return problems;
```

`layout` is an object (`{mode:"horizontal"}`), not a string. A parent with no `layout` is not skipped — that is the pass that catches generated work.

The five kinds mean different things:

| Kind | Fires when | Severity |
|---|---|---|
| `overlap-in-layout` | two siblings intersect inside an auto-layout parent | `BLOCKER` |
| `text-overlap` | two text boxes intersect — one is unreadable | `BLOCKER` |
| `label-sibling-of-its-box` | a label whose height is ≥30% of the smallest sibling rect containing it, so that rect is its box and no layout centers the label | `HIGH` |
| `text-partly-over-rect` | text crosses a shape's edge without being contained by it | `BLOCKER` |
| `shape-overhang` | element hangs off its container by more than 12px on both axes | `BLOCKER` |
| `child-outside-parent` | a child of a no-layout parent leaves the parent's box | `BLOCKER` |

Route the walker at `root`: the frame the brief names, or the page when it names the page.

Copy that simply sits on a card (`fill` far below 30%) is ignored on purpose: the walker must not report every paragraph on a background.

## Containment

For every child of a card/panel:

```text
padding box = parent.x + padLeft, parent.y + padTop,
               parent.x + parent.width - padRight, parent.y + parent.height - padBottom
```

If the parent has an auto-layout, `padding` exists and this is the boundary. A parent with **no** layout has no padding, so its own box is the boundary — say which you used in the finding. A child whose `absoluteBounds` crosses that box on any side is `BLOCKER`; a child hanging off the edge by fewer than 2px is rounding, not a finding.

## Contrast (compute, don't assume)

```text
L = 0.2126·R + 0.7152·G + 0.0722·B   (each channel linearised, sRGB)
ratio = (Llight + 0.05) / (Ldark + 0.05)
```

Compute it for every text-on-surface pair that appears, including large type against the accent fill. The rule samples a subset; do the pairs you can see.

## Report budget

| Section | Lines |
|---|---|
| Verdict + trigger | 1 |
| Scope | 1 |
| Automated numbers | 1 |
| `FINDINGS` header | 1 |
| Findings | ≤ 12 |
| `CHECKED OK` header | 1 |
| Checked OK | ≤ 8 |
| `FIX` header | 1 |
| FIX | ≤ 10 |
| **Total** | **≤ 40** |

Check results are not a third section: each catalog row is answered by a finding line or a `CHECKED OK` line, and one line may answer several adjacent rows (one LOW line can cover copy tells, naming, and radius). Twelve findings plus eight OK lines plus ten fixes is 32 — the cap holds.