# UX Design

**Target skill:** `bmad-ux`
**Typical output:** `_bmad-output/planning-artifacts/ux-design.md`

## Prompt template

```
Genera un documento de UX para {project_name}:

- Flujos clave de usuario (onboarding, tarea principal, gestion de cuenta).
- Patrones de interaccion principales.
- Wireframes textuales por pantalla principal (estructura y jerarquia, no diseno visual).

Debe ser consistente con el PRD (_bmad-output/planning-artifacts/prd.md) y con
{monetization_or_constraints_note}.

Output en _bmad-output/planning-artifacts/ux-design.md.
```

## Placeholders to fill in

- `{project_name}` — the project's name.
- `{monetization_or_constraints_note}` — anything the UX needs to respect: how the
  product monetizes, accessibility requirements, platform constraints. Ask the user if
  not evident from the PRD; omit the clause if there's nothing specific to flag.
