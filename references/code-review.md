# Code Review

**Target skill:** `bmad-code-review`
**Typical output:** review findings, triaged, plus a sprint-status update

## Prompt template

```
Realiza code review de la implementacion de la story {story_id} en {project_name}:

- Calidad de codigo, seguridad, performance, mantenibilidad.
- Alineamiento con arquitectura y NFR.
- Correcciones y mejoras concretas propuestas.

Si detectas issues severos, reencamina a otro ciclo de bmad-dev-story; si esta
aceptable, marca la story como done en sprint-status.
```

## Placeholders to fill in

- `{project_name}` — the project's name.
- `{story_id}` — which story's implementation to review.
