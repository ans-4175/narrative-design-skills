# Visual metaphor — the framework's shape, made visible

Every framework has a **shape**: a descent, a wave, a staircase, a cycle. Translating that shape into colour, layout and progression lets the audience *feel* where they are in the story without being told. This is how the framework stays invisible on the slides (core rule 3) yet still guides the experience.

The basis is conceptual metaphor (Lakoff & Johnson, *Metaphors We Live By*): people read space and light as meaning. Up and light read as better or clearer, down and dark as deeper or harder, rightward as forward in time.

## Framework → shape → visual translation

| Framework | Shape | Visual translation |
|---|---|---|
| Theory U + Iceberg | Descent, then ascent | Background light → dark → light again; an implied waterline where cases turn into patterns; the darkest slide is the unlearn beat |
| Duarte Sparkline | Wave | Alternate two tonal states (*what is* vs *what could be*); end in the "could be" state |
| SCQA / Minto Pyramid | Top-down | The answer slide is the boldest and darkest; supporting slides get progressively lighter; appendix in a neutral tone |
| Gradual Release | Handover | The presenter's colour gradually gives way to the participants' colour (I do → we do → you do) |
| Gagné / Merrill | Staircase | Stepped progress marker; each step is a harder problem with fewer visual aids and scaffolds |
| Kolb / 4MAT | Four-part cycle | Four quadrant colours, with a small cycle marker showing the current position |
| Made to Stick | none (checklist) | No shape; it shapes lines, not the deck |

## Rules
1. **One metaphor per deck**, taken from the primary framework.
2. **Carry it through system elements**: background tone, a progress marker, accent intensity, layout density. Never clipart (Mayer coherence): no literal icebergs, ladders, or U-shaped arrows.
3. **Keep it implicit.** Don't explain the metaphor or name it on a slide.
4. **Readability first.** Text contrast must stay at WCAG AA or better at every point of the gradient; switch text colour (dark on light, light on dark) at a planned threshold, not slide by slide.
5. **Thread colours survive the metaphor.** Case or theme accents must stay distinguishable on both the lightest and darkest backgrounds; test them on both ends.
6. **Map it explicitly in the plan**: every slide in the spec gets a metaphor token (depth step, wave state, stair step, quadrant).
7. **Peaks get emphasis.** The deepest point (Theory U), the biggest gap (Sparkline), or the answer (SCQA) gets the strongest visual treatment; don't spend it elsewhere.

## Worked example — Theory U, 22-slide lecture on AI ethics
| Slides | Beat | Background |
|---|---|---|
| 1–6 | Title, "you've learned the theory", three cases (downloading → seeing) | Paper `#F6F4EE` and white |
| 7–9 | Suspend judgement, patterns across cases (seeing → sensing) | Pale blue steps `#EFF3F8` → `#DCE4EF` |
| 10–14 | Ethics and governance: who gets harmed, explainable, before and in operation (sensing) | Darkening blue `#D2DCEA` → `#A2B5D3` |
| 15–17 | Cynicism and fear, unlearn, field stories (presencing) | Deep navy `#2A4778` → `#1A3160` → `#0D1C38`, the darkest |
| 18 | The real choice: which error do we accept, who bears it (crystallising) | Back up to `#2A4778` |
| 19–21 | Practical principles, reflection (prototyping) | Light again `#C8D4E6` → `#EFF3F8` |
| 22 | Closing line (performing) | Paper, a callback to slide 1 |

Text switches from dark to light on the navy slides only. Case accents (amber, green, purple) and group accents (red for ethics, teal for governance) were checked on both paper and navy.
