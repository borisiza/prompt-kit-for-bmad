# Prompt Kit for BMad Method

A [Claude Code](https://claude.com/claude-code) skill that generates a ready-to-paste,
filled-in prompt for any [BMad Method](https://github.com/bmad-code-org/BMAD-METHOD)
workflow phase — product brief, PRD, UX, architecture, epics/stories, sprint planning,
story creation, dev, code review, retrospective, project context, quick spec/dev.

> **BMad Community Module.** Not affiliated with, endorsed by, or officially connected
> to BMad Code, LLC. "BMad" and "BMad Method" are trademarks of BMad Code, LLC — see
> their [trademark notice](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/TRADEMARK.md).
> This is an independent, compatible add-on.

## Why

Each BMad Method workflow skill (`bmad-prd`, `bmad-architecture`,
`bmad-create-epics-and-stories`, etc.) expects a well-structured invocation prompt to
work from. Remembering the right shape of that prompt for every phase, every time, is
real friction. This skill removes it: ask for a phase, get back a filled-in prompt ready
to paste into a fresh chat.

It only **produces the prompt** — it never runs the target workflow itself. BMad's own
convention is one phase per fresh context window, so this respects that instead of
working around it.

## What it covers

| Phase | Target BMad skill |
|---|---|
| Product brief | `bmad-product-brief` |
| PRD (create, update, or validate) | `bmad-prd` |
| UX design | `bmad-ux` |
| Architecture | `bmad-architecture` |
| Epics and stories | `bmad-create-epics-and-stories` |
| Implementation readiness check | `bmad-check-implementation-readiness` |
| Sprint planning | `bmad-sprint-planning` |
| Create (next) story | `bmad-create-story` |
| Dev / implement a story | `bmad-dev-story` |
| Code review | `bmad-code-review` |
| Retrospective | `bmad-retrospective` |
| Project context file | `bmad-generate-project-context` |
| Quick spec (small change, skip full PRD) | `bmad-spec` |
| Quick dev (implement that quick spec) | `bmad-quick-dev` |

Targets BMad Method's current (non-deprecated) skill names as of v6.10 — `bmad-prd` and
`bmad-architecture` each cover what used to be several separate skills, via an `intent`
parameter.

## Install

**Globally** (available in every project, recommended):

```
git clone https://github.com/borisiza/prompt-kit-for-bmad.git
mkdir -p ~/.claude/skills/bmad-prompt-kit
cp -r prompt-kit-for-bmad/SKILL.md prompt-kit-for-bmad/references ~/.claude/skills/bmad-prompt-kit/
```

**Per-project** (this project only):

```
mkdir -p .claude/skills/bmad-prompt-kit
cp -r SKILL.md references .claude/skills/bmad-prompt-kit/
```

Requires BMad Method's `bmm` module already installed in the project you're generating
prompts for (`npx bmad-method install --modules bmm --tools claude-code`) — this skill
only writes prompts, it doesn't install BMad itself.

## Usage

Just ask, e.g.:

> dame el prompt para el PRD de este proyecto
> give me the prompt to create the architecture doc

The skill asks which phase if it's ambiguous, fills in what it can infer from the
current project, asks for anything it can't infer (never fabricates project details),
and hands back the completed prompt in a fenced code block — plus which skill to run it
with, in a fresh chat.

## License

MIT — see [LICENSE](LICENSE). This covers the original prompt templates and skill
instructions in this repo; it does not grant any rights to BMad Method's own trademarks
(see the notice above).
