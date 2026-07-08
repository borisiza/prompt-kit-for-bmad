# Epics and Stories

**Target skill:** `bmad-create-epics-and-stories`
**Typical output:** `_bmad-output/planning-artifacts/epics/`, `_bmad-output/planning-artifacts/stories/`

## Prompt template

```
Genera epics y user stories para {project_name} a partir de:

- prd.md como fuente de requisitos.
- architecture.md para decisiones tecnicas y limites de componentes.
- {constraints_note}

Output:
- Epics con descripcion, objetivo, metricas, dependencias.
- Stories por epic con criterios de aceptacion, notas tecnicas (segun el stack
  descrito en architecture.md), flags de NFR relevantes (seguridad, performance,
  costo, observabilidad, compliance).

Organiza los artefactos en _bmad-output/planning-artifacts/epics/ y
_bmad-output/planning-artifacts/stories/.
```

## Placeholders to fill in

- `{project_name}` — the project's name.
- `{constraints_note}` — any hard constraints that must gate story breakdown (economic
  model, compliance requirements, NFRs called out in the PRD). Ask if unclear rather than
  assuming none exist.

## Prerequisites

Requires `prd.md` and `architecture.md` to already exist under
`_bmad-output/planning-artifacts/`. If either is missing, point the user at the
`prd` or `architecture` prompt-kit templates first instead of generating this one.
