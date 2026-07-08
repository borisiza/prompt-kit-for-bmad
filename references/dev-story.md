# Dev Story

**Target skill:** `bmad-dev-story`
**Typical output:** code changes + a dev log for the story

## Prompt template

```
Implementa la story {story_id} de {project_name} siguiendo su archivo de story,
architecture.md y prd.md.

- Haz los cambios de codigo/infraestructura que correspondan.
- Incluye pruebas unitarias/integracion relevantes.
- Documenta brevemente decisiones y puntos de atencion.
```

## Placeholders to fill in

- `{project_name}` — the project's name.
- `{story_id}` — which story to implement. If the user doesn't name one, ask, or
  point them at `bmad-sprint-status` to see what's next.
