# Quick Spec (small change)

**Target skill:** `bmad-spec`
**Typical output:** a short spec doc for the change

## Prompt template

```
Necesito un quick spec para un cambio pequeno en {project_name}: {change_description}

Genera un doc breve con: contexto, cambios propuestos, impacto en la
arquitectura actual, pasos de implementacion y riesgos.

No pases por PRD completo, esto es una mejora incremental.
```

## Placeholders to fill in

- `{project_name}` — the project's name.
- `{change_description}` — the actual small change being requested, in the user's words.

## Notes

Use this instead of the full PRD/architecture/epics flow when the change is small and
self-contained. Follow with `quick-dev` to implement it.
