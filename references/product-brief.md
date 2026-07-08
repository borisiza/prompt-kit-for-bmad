# Product Brief

**Target skill:** `bmad-product-brief`
**Typical output:** `_bmad-output/planning-artifacts/product-brief.md`

## Prompt template

```
Con todo el research/contexto previo disponible, genera un product brief para {project_name}:

Secciones minimas: Contexto, Problema, Solucion propuesta, Publico objetivo,
Diferenciadores, KPIs, alcance inicial.

Usa {key_docs} como fuente -- no inventes un producto nuevo; refina y sintetiza
lo que ya existe.

El resultado debe ser un product-brief.md listo para compartir con stakeholders.
```

## Placeholders to fill in

- `{project_name}` — the project's name.
- `{key_docs}` — existing docs to ground the brief in (e.g. `docs/index.md`, prior
  research notes, a one-liner pitch the user gave you). If none exist yet, say so instead
  of inventing sources — the brief will then be built from the conversation alone.
