# CLAUDE.md — claude-harness (repo de las reglas, skills y mods de Nacho)
Las reglas generales están en `plugins/harness-nacho/reglas.md` (las carga el plugin en todo proyecto; tope 21 KB,
lo mide el tablero). Historial de mejoras: `docs/AUTOMEJORA.md`. Guía para Nacho: `GUIA.md`.

## Al tocar una skill o un mod
- `claude plugin validate plugins/<plugin>` siempre (2026-11-01: dos skills tenían el YAML roto por un «: » en el
  texto y no cargaban); descripciones largas como `description: >-`.
- Subir `version` en `plugins/<plugin>/.claude-plugin/plugin.json`; tests: `claude plugin test plugins/<plugin>`.
- Commit + push: las demás PCs lo reciben solas al arrancar.
