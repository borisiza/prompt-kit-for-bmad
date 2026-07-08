# Implementation Readiness Check

**Target skill:** `bmad-check-implementation-readiness`
**Typical output:** `_bmad-output/planning-artifacts/implementation-readiness-report.md`

## Prompt template

```
Valida si {project_name} esta listo para implementacion:

- Consistencia entre PRD, UX, arquitectura y epics/stories.
- Claridad de criterios de aceptacion y NFR en cada story critica.
- Identificacion de riesgos que requieran spikes adicionales.

Entregable: implementation-readiness-report.md con:
- Checklist de elementos OK / pendientes.
- Recomendaciones concretas antes de empezar el sprint (ej. completar docs,
  refinar stories, anadir plan de pruebas).
```

## Placeholders to fill in

- `{project_name}` — the project's name.

## Prerequisites

Best run after `epics-and-stories` — it checks PRD, UX, architecture, and epics/stories
together, so run those phases first if any are missing.
