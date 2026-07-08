# Architecture

**Target skill:** `bmad-architecture`
**Typical output:** `_bmad-output/planning-artifacts/architecture.md`

<!-- bmad-create-architecture is deprecated, folded into bmad-architecture. -->

## Prompt template

```
Proyecto: {project_name}, con PRD ya definido (_bmad-output/planning-artifacts/prd.md)
{ux_and_research_note}.

Stack objetivo: {stack_summary}

Objetivo del workflow: producir architecture.md que documente:

- Componentes logicos, limites de bounded contexts y servicios.
- Flujos de datos y contratos API.
- Topologia de despliegue y gestion de entornos (incluido manejo de secrets,
  observabilidad, seguridad).

Usa el PRD, product brief y cualquier doc de research existente como input, y
marca claramente donde difieres de decisiones anteriores.
```

## Placeholders to fill in

- `{project_name}` — the project's name.
- `{ux_and_research_note}` — mention of UX design doc and/or domain/technical research
  docs to use as additional input, if they exist.
- `{stack_summary}` — the actual target stack (languages, frameworks, cloud provider,
  IaC tooling, CI/CD). Infer from the repo (package manifests, existing IaC files, CI
  config) where possible; ask the user for the rest — never invent a stack.
