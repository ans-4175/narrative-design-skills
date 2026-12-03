# Slide design — turning the flow into a slide spec

## Mayer's multimedia principles (Richard Mayer, *Multimedia Learning*)
The evidence base for slides that don't overload working memory. The ones that matter most for decks:

| Principle | Rule for slides |
|---|---|
| Coherence | Cut decoration, background facts, and clipart that don't serve the point |
| Signaling | Highlight what matters: one emphasis per slide, consistent accent colours |
| Redundancy | Don't put the full script on the slide while saying it aloud; slides carry the claim and evidence, the voice carries the explanation |
| Spatial contiguity | Labels sit next to what they label, not in a legend |
| Temporal contiguity | Show the visual while it's being talked about, not a slide later |
| Segmenting | One idea per slide; split a dense slide into a sequence |
| Pre-training | Introduce key terms before the complex explanation that uses them |
| Multimedia | Words plus a relevant picture or diagram beat words alone |
| Personalization | Conversational language beats formal language |

## Assertion-evidence slides (Michael Alley)
- **Headline = a full-sentence claim**, not a topic ("Errors fall on the people who can least appeal", not "Error analysis").
- **Body = evidence for that claim**: a number, a chart, a diagram, a case. Bullets only when the content is genuinely a list.
- Test: reading only the headlines in order should tell the whole story.

## Slide spec format
```
### <n> · <working title>
Kicker:     <small label, optional; never a framework stage name>
Headline:   <assertion>
Body:       <evidence: number + comparison, diagram, short list>
Punchline:  <optional, one line>
Visual:     <diagram / chart / layout note>
Metaphor:   <position in the framework shape: depth, colour state, step>
Note:       <speaker cue, sensitivity flag, source>
```
Also produce a one-line-per-slide overview table (`# | kicker | headline | metaphor token | min`) before the detailed spec.

## Copy rules
- **Register:** match the audience. Formal look, conversational words is a good default for classes and internal training.
- **Language mixing:** where the local language sounds stiff, use the familiar English technical term or phrase (*labeled high risk, but didn't reoffend*, *governance beyond the checklist*). Don't translate terms the audience uses in English at work.
- **Pronouns:** follow the presenter's real role (see SKILL.md, core rules).
- **Quotes and punchlines:** each one must match the slide's specific point. A good line on the wrong slide is a bad line; check what "explainable" or "fair" means in that exact beat.
- **No stage labels:** kickers name topics, never framework stages.
- **Recurring structures:** if a structure appears several times (e.g. Tools / We assume / Reality), keep it identical so the audience learns to read it, and call back to it later.
- **Threads:** give each recurring case or theme one accent colour and keep it throughout.
