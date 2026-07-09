# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This repo *is* a single Claude Code skill, not an application. There is no build,
lint, or test tooling — the "source code" is the skill's Markdown instructions and
prompt templates, and the "product" is the rendered prompt the skill hands back to
the user. Changes here are evaluated by reading the Markdown, not by running a
command.

The skill (`bmad-prompt-kit`) generates a ready-to-paste, filled-in prompt for a
requested [BMad Method](https://github.com/bmad-code-org/BMAD-METHOD) workflow phase
(product brief, PRD, UX, architecture, epics/stories, sprint planning, story
creation, dev, code review, retrospective, project context, quick spec/dev). It
deliberately only **produces the prompt** — it never runs the target BMad workflow
itself, so that BMad's "one phase per fresh context window" convention stays intact.

## Structure

- `SKILL.md` — the skill definition (frontmatter `name`/`description` + instructions
  read by Claude Code when the skill is invoked). This is the entry point; read it
  first when changing behavior.
- `references/*.md` — one file per BMad phase, each following the same shape:
  `# Title` → `**Target skill:**` / `**Typical output:**` → `## Prompt template`
  (a single fenced code block with `{placeholder}` tokens) → `## Placeholders to
  fill in` (what each placeholder means and how to infer it) → optional `## Notes`.
  `prd.md` also branches into Create/Update/Validate sub-templates selected by
  intent instead of a single template.
- `README.md` — user-facing install/usage docs and the phase → target-skill table.
- `LICENSE` — MIT, covering the original prompt templates/instructions only (not
  BMad Method's own trademarks).

## Editing conventions

- **Phase table parity**: `SKILL.md`'s phase table, `README.md`'s phase table, and
  the set of files in `references/` must all stay in sync. Adding/renaming a phase
  means updating all three.
- **Deprecated BMad skills**: some `references/*.md` files carry an HTML comment
  noting a deprecated upstream BMad skill name folded into the current one (e.g.
  `bmad-create-architecture` → `bmad-architecture`, `bmad-create-prd` /
  `bmad-validate-prd` / `bmad-edit-prd` → `bmad-prd` via an `intent` param). These
  comments are intentional — they're why `SKILL.md` says to always target the
  current name even if a reference file mentions an old one. Keep pointing at
  current (non-deprecated) skill names as of BMad v6.10; don't remove the
  deprecation comments, they document why.
- **Never fabricate project details**: prompt templates must only be filled from
  what's inferable from the current project (directory name, package manifests,
  existing `_bmad-output/`/`docs/` artifacts) or from the user directly. If a
  reference file's placeholder can't be inferred, the instruction is to ask the
  user or leave a marked placeholder — not invent a stack, metric, or business
  detail. Preserve this constraint when editing any reference file.
- **Language**: prompt template bodies in `references/` are written in Spanish
  (the target audience's working language), while surrounding docs (`SKILL.md`
  instructions, `README.md`, this file) are in English. `SKILL.md` also says to
  respond in the project's configured `communication_language` from
  `_bmad/config.user.toml`, asking the user if it's unset — don't hardcode a
  language into the skill's own instructions.
- **Typical output paths**: reference files document where the *target* BMad skill
  is expected to write its output (e.g. `_bmad-output/planning-artifacts/prd.md`).
  This repo doesn't write those files itself; keep the paths accurate to BMad
  Method's own conventions so users can find the results after running the
  suggested skill elsewhere.

## Testing changes

There's no automated test suite. To verify a change, simulate the skill manually:
pick a phase, read the matching `references/<phase>.md` as `SKILL.md` instructs,
and check that the filled-in template reads correctly and every placeholder is
either inferable or flagged for the user — i.e. dry-run the instructions the same
way a fresh Claude Code session would follow them.
