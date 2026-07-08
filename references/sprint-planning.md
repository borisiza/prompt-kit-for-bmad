# Sprint Planning

**Target skill:** `bmad-sprint-planning`
**Typical output:** `_bmad-output/implementation-artifacts/sprint-status.yaml`

## Prompt template

```
Usa epics y stories de {project_name} para generar el plan del proximo sprint.

Constraints:
- Equipo: {team_note}
- Capacidad estimada: {capacity_note}

Output: sprint-status.yaml con:
- Stories seleccionadas, orden, dependencias.
- Definicion de "Definition of Done" (incluyendo despliegue/pipeline si aplica).

Considera siempre NFR criticos y tareas de arquitectura/infra como parte del
plan, no como "extra".
```

## Placeholders to fill in

- `{project_name}` — the project's name.
- `{team_note}` — who's actually building this (solo, solo + AI agents, a small team).
- `{capacity_note}` — estimated capacity for the sprint (points, hours, or "best effort"
  if the user doesn't track capacity formally).
