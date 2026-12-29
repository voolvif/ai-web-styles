# Fuente

Esta carpeta redistribuye skills del repositorio upstream, conservando su licencia original.

- **Upstream:** https://github.com/AgriciDaniel/claude-seo
- **Autor / propietario:** AgriciDaniel (Agrici Daniel)
- **Licencia:** MIT
- **Commit:** `63e1a5905c709e2149f0143d6c29b67892baa140`
- **Fecha del commit:** 2026-12-24T13:20:16+02:00
- **Fecha de obtención:** 2026-12-29
- **Archivos SKILL.md incluidos:** 38

## Qué se copió

- Se conservó el layout de plugin: `skills/`, `scripts/`, `data/`, `schema/`, `extensions/` y `agents/`, porque los SKILL.md invocan `${CLAUDE_PLUGIN_ROOT}/scripts/` y documentan extensiones.
- Hay 30 SKILL.md en `skills/` y 8 en `extensions/` (algunos son espejos de skills ya presentes en `skills/`; `seo-matomo`, `seo-firecrawl` y `seo-unlighthouse` solo viven en extensiones).
- Varias funciones dependen de APIs o MCP de terceros (DataForSEO, Firecrawl, PostHog, etc.).

Los archivos de esta colección siguen sujetos a la licencia del autor original. Esta copia no cambia esa licencia.
