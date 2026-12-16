# ui-craft

An agent skill that stops coding agents from shipping generic, AI-default interfaces.

Ask any LLM for a dashboard and you get the average dashboard: Inter, a purple gradient,
twelve identical rounded cards, a "Supercharge your workflow" headline, and no empty or
error states. `ui-craft` makes the agent choose a direction before it writes UI, follow
a short set of build rules while it writes, and review the rendered result for slop
before it says it is done.

It is a single `SKILL.md` file in the open Agent Skills format, so the same file works in
Claude Code, Codex, Antigravity and any other agent that loads `SKILL.md` skills.

## How it works

The skill runs in three phases.

**1. Direction, before any code.** The agent writes four lines: who the user is and in
what situation, a concrete tone reference that fits the domain, a display and body
typeface with a reason, and a palette of neutrals plus one accent where every color has a
role. If the project already has a design system, the agent uses it instead.

**2. Build rules, while writing.** Hierarchy over uniformity. Structure with space and
type, not nested cards. Empty, loading, error and invalid states are part of done.
Progressive disclosure. Motion only for state changes. Literal copy with no marketing
verbs and no leaked implementation details. Badges only for exceptional states. No emoji
in headings or buttons. Baseline accessibility.

**3. Slop review, before saying done.** The agent looks at the rendered result, not only
the code, and checks it against a ten-row table (motivation, hierarchy, states, copy,
leakage, telemetry, containers, icons, palette, domain fit). It then answers three
questions: does this feel like it came from somewhere specific, does it have a voice, and
would the user notice if it disappeared?

There is also a review-only mode. Ask the agent to review existing UI and it reports one
line per problem as `file:line - smell - fix`, without changing anything.

## Install

Clone the repository once, then link the skill folder into each agent you use. A link
keeps one source of truth, so `git pull` updates every agent.

```bash
git clone https://github.com/HenriqueCostaSI/ui-craft.git
cd ui-craft
```

| Agent | Global skills folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |
| Antigravity | `~/.gemini/antigravity/skills/` |

### macOS and Linux

```bash
mkdir -p ~/.claude/skills ~/.agents/skills ~/.gemini/antigravity/skills
ln -s "$PWD/skills/ui-craft" ~/.claude/skills/ui-craft
ln -s "$PWD/skills/ui-craft" ~/.agents/skills/ui-craft
ln -s "$PWD/skills/ui-craft" ~/.gemini/antigravity/skills/ui-craft
```

### Windows (PowerShell)

Symbolic links need Developer Mode or an elevated shell. Otherwise use `Copy-Item -Recurse`
instead of `New-Item`.

```powershell
foreach ($dir in "$HOME\.claude\skills", "$HOME\.agents\skills", "$HOME\.gemini\antigravity\skills") {
  New-Item -ItemType Directory -Force $dir | Out-Null
  New-Item -ItemType SymbolicLink -Path "$dir\ui-craft" -Target "$PWD\skills\ui-craft"
}
```

### Single project

To use it in one repository only, copy or link `skills/ui-craft` into that repository's
skills folder instead, for example `.claude/skills/ui-craft`.

## Usage

The skill loads on its own when a task involves building, restyling or reviewing a
frontend: a page, a component, a dashboard, a landing page or an HTML artifact. You can
also call it by name:

```text
/ui-craft build the settings page for this app
/ui-craft review src/components/Dashboard.tsx
```

## Design notes

**No list of approved fonts.** A list of "good" fonts becomes the next default. Models
that were told to avoid Inter now converge on Space Grotesk, Fraunces, Playfair and
JetBrains Mono on a cream background, which is its own recognizable look. The skill asks
for a choice justified by the product's domain instead of a name from a list.

**States are part of done.** Empty, loading and error states are invisible in a
screenshot and decide whether an interface survives real use. The skill does not treat
them as polish.

**Look before you ship.** The last step is looking at the rendered page, because passing
tests say nothing about whether a screen has a clear place for the eye to land.

**Existing design systems win.** In a project with its own tokens and components,
consistency with the codebase matters more than novelty.

## Credits

`ui-craft` combines and reconciles ideas from three pieces of writing:

- Kosta Canatselis, [Spot the Slop: a UI designer's guide to fixing AI defaults](https://world.hey.com/kostac/spot-the-slop-a-ui-designer-s-guide-to-fixing-ai-defaults-4c448c9c).
  The seven patterns, the focus on missing states, and the closing three questions.
- Anthropic, [Improving frontend design through Skills](https://claude.com/resources/articles/improving-frontend-design-through-skills).
  The idea of delivering design guidance as a skill, and the typography, color and motion guidance.
- [LLM UI Smells & How to Avoid Them](https://gist.github.com/figassis/4baa0d231396d86981b0d6406ca4e7b8)
  (gist by figassis, forked from birep). The "motivated move" principle, the smell
  taxonomy and the review checklist, including the second-order "tasteful AI" trap.

## License

[MIT](LICENSE)
