# Create Story

**Target skill:** `bmad-create-story`
**Typical output:** `_bmad-output/implementation-artifacts/stories/story-<id>-*.md`

## Prompt template

```
Toma la siguiente story de {project_name} segun sprint-status.yaml y preparala
para desarrollo:

- Reafirma contexto (epic, PRD, arquitectura).
- Detalla subtareas tecnicas concretas.
- Ajusta criterios de aceptacion para incluir tests automatizados y
  validaciones necesarias.

Output: story lista con todo lo necesario para ejecutar bmad-dev-story.
```

## Placeholders to fill in

- `{project_name}` — the project's name. If the user named a specific story id, include
  it directly in the first line instead of "la siguiente story"; otherwise let the skill
  pick the next one from `sprint-status.yaml`.
