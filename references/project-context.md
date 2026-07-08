# Project Context

**Target skill:** `bmad-generate-project-context`
**Typical output:** `_bmad-output/project-context.md`

## Prompt template

```
Escanea el repo actual de {project_name} (codigo + docs/) y genera un
project-context.md lean optimizado para LLMs, que incluya:

- Stack tecnico.
- Convenciones de arquitectura, testing, branching, deployment.
- Avisos sobre deuda tecnica conocida, restricciones y NFR criticos.

Mantén el archivo corto y estructurado (maximo ~3-4 pantallas). Este archivo
sera el "contrato" que deben seguir los agentes BMAD en este proyecto.
```

## Placeholders to fill in

- `{project_name}` — the project's name.

## Notes

Best run once architecture exists, so the context file can point at real decisions
instead of guessing at conventions.
