# narrative-design

> *"Let me just walk you through these 47 slides."* — every training that nobody remembers

An agent skill that turns your research, draft, or half-formed idea into a talk, lecture, training or briefing with a structure built on purpose. Every beat it proposes names the framework stage behind it.

You give it a research folder, a messy outline, or a deck that "feels long". It tells you what the audience should be able to see, decide or do afterwards, which framework gets them there, and what to cut. Less "add more content", more "Gagné 6, there's no practice yet, here's the exercise."

## What it's for

- **Lectures and talks** that need to shift how people see a problem: ethics, governance, culture, safety
- **Training and workshops** where people must be able to *do* something afterwards
- **Briefings** for decision makers who want the answer on slide 1, not slide 18
- **Decks that need a visual idea**: it translates the framework's shape into colour, layout and progression

## Three modes

| Mode | When you're thinking… | You get |
|---|---|---|
| **BUILD** | "Here's my research, make it a session" | A brief, an action map, a beat-by-beat flow tagged with framework stages, a talking script, and a slide spec when you need one |
| **AUDIT** | "This deck feels off" | Findings ranked from **N4** (the audience leaves unchanged) to **N1** (polish). Each one gives principle, location, problem and fix, with before → after beat sequences |
| **CHOOSE** | "Workshop or lecture? Pyramid or story?" | A shortlist, the trade-offs, **one** recommendation, its first five beats, and what would change its mind |

```
/narrative-design build: 90-minute lecture on AI ethics from ./research, audience = master's students
/narrative-design audit this onboarding deck (PDF attached), goal = new hires can file a ticket correctly
/narrative-design choose: 20 minutes with the board to get budget for a data platform
/narrative-design build: half-day workshop teaching PMs to write acceptance criteria
```

## The usual suspects

**Change how people see:** Theory U · Iceberg Model · Duarte Sparkline
**Teach people to do:** Gagné's Nine Events · Gradual Release (I do / We do / You do) · Merrill's First Principles · Kolb's cycle
**Brief and cover the bases:** SCQA / Minto Pyramid · 4MAT
**Make it stick:** Made to Stick (SUCCESs)
**Decide what goes in:** Action Mapping · Backward Design · Bloom · Kirkpatrick
**Make the slides:** Mayer's multimedia principles · assertion-evidence

It picks **one** primary framework and a couple of companions. Stacking five frameworks into one session would be a lecture about frameworks, and nobody asked for one.

## Rules it lives by

- **Action Mapping first.** Your research bank is always bigger than the session. Cut before you arrange.
- **One spine per block.** One primary framework; the others only support it. A full-day training gets one spine per block, with a bridge between them.
- **The framework stays backstage.** No theory names, no "Stage 3: Presencing" labels on slides. The audience should feel the movement, not read it. Activity steps people must follow are the exception: those stay on screen.
- **"You already learned X" must be true.** It checks prior-knowledge claims against the actual syllabus.
- **Visual metaphor, not clipart.** Theory U becomes light → dark → light. A Sparkline becomes a wave between two tones. No literal icebergs, and it bends to your brand template and the projector, not the other way around.

## Install

**Lazy mode: let your agent do it.** Paste this into Claude Code, Codex, pi, or whatever agent you're using:

```text
Install the narrative-design skill from https://github.com/ans-4175/narrative-design-skills.
Read its README first. Use `npx skills add ans-4175/narrative-design-skills` if Node is available,
otherwise run the curl one-liner from the README. Don't overwrite any existing skill folder.
Afterwards, confirm where SKILL.md landed and tell me to restart the session and run /narrative-design.
```

Or pick your speed yourself:

**One command, via [skills.sh](https://skills.sh)** (needs Node)
```bash
npx skills add ans-4175/narrative-design-skills
```

**One command, no Node, no clone**
```bash
curl -fsSL https://raw.githubusercontent.com/ans-4175/narrative-design-skills/main/install.sh | bash
# changed your mind:
curl -fsSL https://raw.githubusercontent.com/ans-4175/narrative-design-skills/main/install.sh | bash -s -- --uninstall
```

**Clone it if you plan to tinker**
```bash
git clone https://github.com/ans-4175/narrative-design-skills ~/workspaces/narrative-design
cd ~/workspaces/narrative-design
./install.sh             # symlink: edit the repo, the agent sees it immediately
./install.sh --copy      # copy, for machines where the repo won't stay
./install.sh --uninstall # remove what it installed
```

`install.sh` installs into `~/.agents/skills`, `~/.claude/skills` and `$CLAUDE_CONFIG_DIR/skills` (if set). It never overwrites a folder it didn't create. Re-run the curl line to update.

**It speaks only when spoken to.** The skill sets `disable-model-invocation: true`, so it stays out of your context until you type `/narrative-design`. To let your agent call it on its own, delete that line from `SKILL.md`.

## What's inside

```
skills/narrative-design/
  SKILL.md                          modes, how to pick a framework, core rules, finding format
  references/
    training-design.md              Action Mapping, Backward Design, Bloom, Kirkpatrick
    perspective.md                  Theory U, Iceberg, Duarte Sparkline
    skill-teaching.md               Gagné, Gradual Release, Merrill, Kolb
    briefing.md                     SCQA / Minto Pyramid, 4MAT
    stickiness.md                   Made to Stick (SUCCESs) as a line-level checklist
    slide-design.md                 Mayer, assertion-evidence, slide spec format, copy rules
    visual-metaphor.md              framework shape → colour, layout, progression
```

`SKILL.md` stays small, and the agent opens a reference file only when the task needs it (progressive disclosure).

## Credits

Written from the standard literature on instructional design, presentation and systems thinking. The full list is in [`SOURCES.md`](skills/narrative-design/references/SOURCES.md). The core rules and the worked metaphor example come from building a real university lecture on AI ethics and governance.

## License

MIT. Use it, fork it, and please don't open with a generic agenda slide. See [LICENSE](LICENSE).
