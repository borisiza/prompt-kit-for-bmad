# PRD (create / update / validate)

**Target skill:** `bmad-prd`
**Typical output:** `_bmad-output/planning-artifacts/prd.md`

<!-- bmad-create-prd / bmad-validate-prd / bmad-edit-prd are deprecated, folded into
     bmad-prd via an `intent` parameter. Always target bmad-prd. -->

`bmad-prd` handles three intents in one skill. Ask the user which one they mean if it
isn't obvious from context, then use the matching template below.

## Create

```
Proyecto: {project_name}. {existing_docs_note}
Objetivo: producir un PRD BMAD-estandar para {project_name} en
_bmad-output/planning-artifacts/prd.md, que:

- Integre requisitos funcionales (FR) y no funcionales (NFR) alineados al
  modelo/estrategia del proyecto.
- Incluya epics de alto nivel y criterios de aceptacion.
- Sea coherente con la vision y KPIs del product brief (si existe).

Respeta el conocimiento previo: incorpora, corrige y organiza, pero no borres
decisiones clave sin marcarlas como cambiadas. Al final, incluye una seccion de
"Decisiones nuevas vs existentes".
```

## Update

```
Proyecto: {project_name}. PRD actual en _bmad-output/planning-artifacts/prd.md.
Cambio a incorporar: {change_signal}.

Aplica el cambio, resalta cualquier conflicto con decisiones previas, y mantiene
el resto del documento intacto salvo lo que el cambio realmente afecta.
```

## Validate

```
Toma el PRD actual de {project_name} (_bmad-output/planning-artifacts/prd.md) y
ejecuta una validacion estricta:

- Cubre FR, NFR, casos de uso principales y estados excepcionales?
- Tiene trazabilidad con estrategia, modelo economico y UX esperada?
- Esta lean (sin ruido) pero suficientemente completo para arquitectura?

Marca claramente: hallazgos (gaps, incoherencias, ambiguedades) y recomendaciones
concretas de mejora.

Output: prd-validation-report.md, mas una lista priorizada de cambios si aplica.
```

## Placeholders to fill in

- `{project_name}` — the project's name.
- `{existing_docs_note}` — one line naming any prior PRD/architecture/strategy docs
  to use as source material (e.g. "Ya existe docs/prd-borrador.md como base"), or
  omit the line entirely if there's nothing prior.
- `{change_signal}` (update only) — what to change and why, in the user's own words.
