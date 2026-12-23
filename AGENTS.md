# Gestor de Siniestros (web) — instrucciones del proyecto

Web para gestionar siniestros de seguros. Proyecto de portfolio, con la API en `gestor-siniestros-backend`. Angular 18 con NgModules, PrimeNG 18 y Chart.js. Todo en español.

- `src/app/core/`: servicios, modelos, guards e interceptores. `src/app/features/`: una carpeta por área. `src/app/shared/`: piezas comunes.
- `src/environments/`: dirección de la API.

## Quién hace qué

Se trabaja desde T3 Code con dos papeles:

- **Claude, orquestador**: habla con el usuario, decide y encarga. No escribe código.
- **DeepSeek, `programador`** (`.opencode/agents/programador.md`, en OpenCode Go): hace la tarea entera, de buscar a abrir la PR. Si eres tú, salta a [Skills](#skills).

Para un cambio evidente, el usuario puede hablar directamente con el `programador`, sin Claude.

### Si eres Claude

Para hacer una tarea o elegir la siguiente, carga la skill `tarea` (`/tarea`): trae el orden y la plantilla del encargo.

1. **Gasta poco contexto.** Abre como mucho 2 o 3 ficheros; si hace falta buscar más, que lo haga el `programador`.
2. **Encarga con `delegate_task`**, con `target`: `{ "providerInstanceId": "opencode", "model": "opencode-go/deepseek-v4.1-flash", "options": { "variant": "high" } }`. Una tarea, un encargo; en paralelo solo si son independientes y con `isolation: "worktree"`. No uses subagentes de Claude salvo que el usuario los pida.
3. **El encargo se entiende solo**: el `programador` no ve la conversación. T3 ya lo arranca con su rol (`default_agent` en `opencode.json`), pero en `full-access` no cuentes con los permisos de su cabecera.
4. **Espera el aviso de T3**, sin consultar el estado. Al terminar, lee el diff una vez: entero si toca sesión, permisos o interceptores; si es enorme, las partes delicadas. No repitas sus pruebas si el CI está verde.
5. **Si hay fallos, una ronda de correcciones** con la lista completa. Si sigue mal, replantea el encargo.
6. Si OpenCode Go falla o se queda sin cuota, dilo y pregunta; no cambies de modelo ni programes tú.

## Skills

Viven en `.claude/skills/` y las leen Claude Code y OpenCode. Quien hace el trabajo carga las que toquen antes de editar, y solo esas.

| Tema | Skill |
|---|---|
| Encargar una tarea de principio a fin (solo Claude) | `tarea` |
| Investigar un fallo (solo Claude) | `fallo` |
| Apuntar una idea como issue (solo Claude) | `idea` |
| Pruebas manuales pendientes (solo Claude) | `probar` |
| Documentación (y al cerrar cualquier cambio) | `docs-proyecto` |
| Rama, commit y PR | `git-pr` |
| Release, versión, tag, subir a `master` | `release` |

Crea una skill técnica cuando un tema tenga reglas que se repiten o un fallo que ya ha pasado dos veces, no antes. Añade aquí su fila.

## Dónde mirar

- `docs/SIGUIENTES_PASOS.md`: estado, prioridades y decisiones abiertas. `docs/planificacion/ERRORES.md` y `DEUDA_TECNICA.md`: problemas conocidos. `TAREAS.md`: lo que hay que hacer o probar a mano.
- `docs/CHANGELOG.md`: qué ha cambiado. `CONTRIBUTING.md`: ramas, PR y releases.
- `README.md`: estructura, pantallas, variables, pruebas y decisiones técnicas.

Si un dato importa, compruébalo en el código: la documentación puede ir por detrás.

## Reglas

- Las llamadas a la API van en `core/services/`, con su modelo en `core/models/`. Los componentes no usan `HttpClient`.
- NgModules, no componentes sueltos: es una decisión del proyecto.
- Sesión y errores se tratan en los interceptores.
- Primero, componentes de PrimeNG y utilidades de PrimeFlex.

## Comprobar

`nice -n 19 npx ng build --configuration production`. Los tests (`ng test`) necesitan Chrome y los pasa el CI de la PR.

Instala con `npm ci --legacy-peer-deps`.

## Antes de dar un cambio por terminado

- ¿Qué se ve mientras carga, sin datos y con error?
- ¿Qué ve cada rol?
- ¿Coincide con lo que devuelve la API?
- Compilación en verde aquí y tests en verde en el CI.
- El cambio, en `docs/CHANGELOG.md`.
- En la PR, una línea por cada punto que aplique.

## Seguridad

- Lo que va en `environments/` es público: ninguna clave ahí.
- No leas, imprimas ni subas secretos: `.env` no, `.env.example` sí.
- Nada de `git reset --hard`, `git clean`, borrados recursivos ni publicar paquetes sin permiso explícito.
- Nunca push directo a `master` ni a `developer`. Subir a `master` puede publicar en Vercel: solo si se pide.
