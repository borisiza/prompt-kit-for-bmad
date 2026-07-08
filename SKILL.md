---
name: bmad-prompt-kit
description: 'Generates a ready-to-paste prompt for a specific BMAD workflow phase (product brief, PRD, UX, architecture, epics/stories, sprint planning, story creation, dev, code review, retrospective, project context, quick spec/dev), filled in with the current project. Use when the user asks for "el prompt para X", "dame el prompt de bmad para...", "como armo el prompt de...", or does not remember how to phrase a BMAD workflow invocation.'
---

# BMad Prompt Kit

## Purpose

The real BMAD workflow skills (`bmad-prd`, `bmad-architecture`, `bmad-create-epics-and-stories`,
etc.) each expect a well-structured invocation prompt to work from. Remembering the right
shape of that prompt for every phase, every time, is the friction this skill removes: given
a phase name, it produces a filled-in, ready-to-paste prompt for that phase's target skill,
using the current project's own details.

This skill only **produces a prompt**. It never runs the target workflow itself.

## How to use

1. **Identify the requested phase** from the user's message using the table below. Ask if
   ambiguous — do not guess between e.g. "PRD" and "product brief".
2. **Load the matching reference file** under `references/`.
3. **Fill in the template's placeholders** using what you can infer from the current
   project — project name (directory name, `package.json`/`pyproject.toml`, or existing
   `docs/`/`_bmad-output/` content), existing planning artifacts, stack details visible in
   the repo. **Never fabricate** a detail you can't find or infer — ask the user for it
   instead, or leave a clearly marked placeholder for them to fill in themselves.
4. **Output the completed prompt** in a single fenced code block, clearly labeled with which
   skill it's meant for.
5. **Tell the user explicitly**: start a **fresh chat**, invoke the named skill, and paste
   this prompt as the first message. Do **not** execute the workflow yourself in the current
   conversation — BMAD's own convention is one phase per fresh context window, so a prior
   phase's conversation doesn't pollute the next one.

## Phase table

| User is asking about... | Reference file | Target skill | Notes |
|---|---|---|---|
| Product brief | `references/product-brief.md` | `bmad-product-brief` | Analysis phase, optional |
| PRD (create, update, or validate) | `references/prd.md` | `bmad-prd` | Ask which intent if unclear |
| UX design | `references/ux-design.md` | `bmad-ux` | |
| Architecture | `references/architecture.md` | `bmad-architecture` | |
| Epics and stories | `references/epics-and-stories.md` | `bmad-create-epics-and-stories` | Needs PRD + architecture to exist |
| Implementation readiness check | `references/implementation-readiness.md` | `bmad-check-implementation-readiness` | |
| Sprint planning | `references/sprint-planning.md` | `bmad-sprint-planning` | |
| Create (next) story | `references/create-story.md` | `bmad-create-story` | |
| Dev / implement a story | `references/dev-story.md` | `bmad-dev-story` | |
| Code review | `references/code-review.md` | `bmad-code-review` | |
| Retrospective | `references/retrospective.md` | `bmad-retrospective` | |
| Project context file | `references/project-context.md` | `bmad-generate-project-context` | |
| Quick spec (small change, skip full PRD) | `references/quick-spec.md` | `bmad-spec` | |
| Quick dev (implement that quick spec) | `references/quick-dev.md` | `bmad-quick-dev` | |

## Constraints

- Never fabricate project-specific detail (business model, stack, metrics) — ask instead.
- Always respond in the project's configured `communication_language` (from
  `_bmad/config.user.toml`), or ask the user which language to use if it's unset.
- If a reference file mentions a **deprecated** skill name in a comment, use the current
  name given in the phase table instead — the deprecated skills still work today but will
  be removed in BMAD v7.
