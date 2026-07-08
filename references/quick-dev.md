# Quick Dev (implement a quick spec)

**Target skill:** `bmad-quick-dev`
**Typical output:** code changes implementing the quick spec

## Prompt template

```
Implementa el quick spec generado anteriormente para {project_name} respetando
arquitectura y NFR, sin disparar el flujo completo de PRD/epics/sprint.

Documenta cambios y puntos a revisar en futuros sprints.
```

## Placeholders to fill in

- `{project_name}` — the project's name.

## Notes

Pairs with `quick-spec` — run that first if there's no spec yet to implement from.
