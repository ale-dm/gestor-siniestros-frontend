# Changelog — Gestor de Siniestros (web)

Cambios por fecha, lo más nuevo arriba.

## 2026-12-25 (skills comunes)

- Las siete skills del proyecto pasan a ser enlaces a una copia común del servidor de trabajo. Lo propio del proyecto (dónde mirar si algo falla, la release y qué es delicado) está en `AGENTS.md`.
- Las skills no llegaban a GitHub porque `.gitignore` excluía `.claude/`: en un hilo nuevo no había ninguna. Ahora solo se excluye lo demás de esa carpeta.

## 2026-12-23 (sistema de agentes y guías)

- `AGENTS.md`, skills y agente `programador`: Claude orquesta desde T3 Code y DeepSeek programa.
- `CONTRIBUTING.md`, plantillas de issues y PR, y la rama `developer` para integrar.
- `docs/SIGUIENTES_PASOS.md` y `docs/planificacion/`: estado, errores, deuda y tareas a mano.
- El CI también se pasa en `developer`.
