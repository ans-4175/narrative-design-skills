---
name: narrative-design
description: Turn research, drafts, or raw ideas into a talk, lecture, training, or briefing flow using named narrative and instructional frameworks (Theory U, Iceberg, Duarte Sparkline, Gagné, Gradual Release, Merrill, Kolb, 4MAT, SCQA/Minto, Made to Stick, Action Mapping, Mayer) and translate the chosen framework into a visual metaphor for the deck. Use when building a narrative or slide flow, reviewing an existing deck or script, or choosing which framework fits an audience and goal.
disable-model-invocation: true
---

# Narrative Design

Three modes: **BUILD** (turn material into a flow), **AUDIT** (judge an existing deck, script, or outline) and **CHOOSE** (pick a framework). Pick the mode from the request. If it is ambiguous, say which mode you are using in one line and go on.

Ground every structural choice in a named framework stage **and** in the actual material. "Use Theory U" is not a plan; "slide 7 is the *suspending* beat: show the three cases side by side, no verdict yet" is.

## References (read only what the task needs)

| File | Read when |
|---|---|
| `references/training-design.md` | BUILD for any training or class, before choosing a flow. Action Mapping, Backward Design, Bloom, Kirkpatrick |
| `references/perspective.md` | The goal is to change how people see a problem. Theory U, Iceberg, Duarte Sparkline |
| `references/skill-teaching.md` | The goal is that people can *do* something afterwards. Gagné, Gradual Release, Merrill, Kolb |
| `references/briefing.md` | Decision makers, status updates, mixed audiences. SCQA / Minto Pyramid, 4MAT |
| `references/stickiness.md` | Polishing headlines, punchlines, openings and closings. Made to Stick (SUCCESs) |
| `references/slide-design.md` | Writing the slide spec. Mayer's multimedia principles, assertion-evidence slides, copy rules |
| `references/visual-metaphor.md` | Turning the chosen framework into colour, layout and progression for the deck |

## Choosing the framework

Start from what must be different after the session, not from the list of frameworks.

| Situation | Primary framework | Usual companions |
|---|---|---|
| People must see a problem differently (ethics, culture, safety, "why we keep failing") | Theory U | Iceberg for the diagnosis beats |
| Persuade people to adopt a change, vision, or product | Duarte Sparkline | SUCCESs |
| Structured class that teaches a procedure or tool | Gagné's Nine Events | Bloom for objectives |
| Hands-on workshop | Merrill's First Principles (or Gagné for a fixed procedure) | Gradual Release (I do / We do / You do) inside each practice block |
| Complex, real-world problem solving | Merrill's First Principles | Gradual Release inside each problem, Iceberg for diagnosis |
| Learning from an event, project, or incident (retro, debrief) | Kolb's cycle | Iceberg for the reflection beat |
| Mixed or unknown audience; completeness check | 4MAT | — |
| Executive briefing, decision memo, status update | SCQA / Minto Pyramid | SUCCESs for the answer line |

**Tie-breaker for skill sessions.** Gagné, Merrill and Gradual Release are not alternatives at the same level:
- **Gagné** is the spine when the session teaches a defined procedure or tool and ends with an assessment (structured class, certification, onboarding).
- **Merrill** is the spine when the skill is applied to messy real problems; the session is a sequence of progressively harder problems.
- **Gradual Release** is never the spine of a whole session. Use it *inside* each practice block (Gagné 4–7, Merrill demonstration → application) to hand responsibility to participants.

**Multi-block sessions** (a full-day training: talk → workshop → hands-on): choose one spine *per block*, keep one key message for the whole day, and write an explicit bridge beat between blocks (what the previous block established, what this block will do with it).

Rough fit by length: under 15 minutes favours SCQA or a single Sparkline swing; Theory U needs room for the descent (about 60 minutes or more) or it reads as a lecture with a twist; Gagné and Merrill scale by repeating the practice cycle per skill or problem.

## Core rules

1. **Action Mapping first.** For training, define the behaviour that must change and cut every piece of content that does not support it *before* arranging a flow. Research banks are always bigger than the session.
2. **One primary framework per block.** Companions play supporting roles (SUCCESs to sharpen lines, Iceberg inside one section). Two competing spines in the same block confuse the flow.
3. **The framework is scaffolding, not content.** Do not name the theory on slides or put stage labels ("Cynicism → Fear", "Unlearning") above headlines. The audience should feel the movement, not read it. **Exception:** activity steps the audience must follow ("Share → Write → Cluster", "I'll show, then you try") are instructions, not theory, and belong on the slide.
4. **Concrete before abstract.** Open with a case, a scene, or a problem the audience recognises, not a definition.
5. **Prior-knowledge claims must be true.** Any "you already learned X" beat (Gagné 3, Merrill activation, Kolb's prior experience) must match the actual syllabus or audience background. Verify it against the source; never infer it. When the claim rests on pre-reading or a handbook, check it with a short quiz or pre-test rather than assuming people read it.
6. **Presenter stance.** Pronouns follow the presenter's real role: a guest lecturer says "you've learned", not "we've learned". Inclusive "we" only for things presenter and audience truly share.
7. **Every factual claim is traceable.** Check facts against primary sources, mark claims as verified or to-check in the narrative, and label hypothetical scenarios as hypothetical. Third-party images carry a source and licence credit.
8. **Sensitive material.** No identifying details or images of victims; do not imply an institution does something the evidence does not show.

## BUILD — material to flow

1. **Brief.** Audience (who, prior knowledge, register), goal, duration, setting, and the change wanted afterwards (see / decide / do). Ask only for what blocks the design; otherwise state assumptions.
2. **Action map** (training) or **key message** (talk/briefing). One sentence the audience should be able to repeat. Then sort the material: keep / park as optional speaker note / cut.
3. **Choose the framework** with the table above; one line on why, one line on what was rejected.
4. **Flow.** A beat table. Each beat carries its framework tag:

   | # | Beat | Stage | Claim (one sentence) | Evidence / case | Min |
   |---|---|---|---|---|---|
   | 3 | Three cases, no verdict | `(Theory U: seeing)` | Accurate systems can still harm | COMPAS, bansos, deepfake | 6 |

5. **Narrative.** A talking script per section in the user's language and register, with verification marks on claims and optional notes clearly flagged. Keep the spoken narrative in its own document, separate from the slide copy; the slide spec only references it.
6. **Slide spec** (only if slides are needed). Per slide: kicker, assertion headline, body, punchline, visual and metaphor token (`references/slide-design.md`, `references/visual-metaphor.md`).
7. **Metaphor plan.** The framework's shape, its visual translation and how it maps onto the slide sequence.
8. **Open items.** Claims to verify, decisions for the presenter, things deliberately cut.

Output is Markdown: brief, flow table, narrative, and slide spec when requested.

## AUDIT — review a deck, script, or outline

1. **Infer the intent.** State the audience, goal, and which framework the material is (or seems to be) following. If none, say so; that is often the first finding.
2. **Walk it as the audience.** Slide by slide or section by section: what do they know, feel and do at each point?
3. **Check** against the primary framework's stages (missing, out of order, too thin), the core rules, SUCCESs on key lines, and Mayer on the slides.
4. **Report** findings ranked by severity:

```
[N3] <short title> — <where: slide/section>
Principle: <framework stage or rule>
Problem: <what the audience experiences, concretely>
Fix: <specific change, with rewritten line or restructured beat>
```

Severity: **N4** the audience leaves without the intended change (no practice in a skill class; the answer arrives on slide 18 for executives) · **N3** a stage is missing or misplaced, or a claim is false · **N2** weak beat, unclear line, overloaded slide · **N1** polish. End with one or two lines on strengths to keep. Five real findings beat twenty generic ones.

For N3/N4 structural fixes, show the **before → after** beat sequence as one line each (`case → definition → framework → Q&A` → `case → suspend → pattern → practice → reflect`).

## CHOOSE — pick a framework

1. **Restate** the decision inputs: goal (see / decide / do), audience, prior knowledge, duration, interaction possible, stakes.
2. **Shortlist two or three** frameworks and name the trade-off each makes (e.g. Theory U: deeper shift, slower start; SCQA: fast, little room for doubt to work).
3. **Score** against the inputs in a compact table with reasons.
4. **Recommend one** plus its companions, sketch the first five beats, and state what would change the recommendation.

## Rules for output

- Match the user's language and register in narrative and slide copy. Keep framework names in English. Where the local language sounds stiff or formal, prefer the familiar English technical term.
- Tag beats with stages in the plan, never in the audience-facing copy.
- Do not pad: a flow that fits the time beats a complete one that doesn't.
