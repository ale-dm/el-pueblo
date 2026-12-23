# El Pueblo — instrucciones del proyecto

Juego de roles ocultos al estilo Town of Salem, para partidas en persona con amigos, cada uno con su móvil. Uso privado: no se publica. Monorepo con pnpm 12, Node >= 22.12 y TypeScript: motor puro, servidor con Socket.IO y PostgreSQL 17, y web con Vite. Todo en español: textos, documentación y commits.

- `packages/engine/`: reglas del juego. Puro, sin red ni base de datos.
- `apps/server/`: casos de uso (`application/`) y adaptadores (`adapters/`). `apps/web/`: la web, por funcionalidad.
- `data/`: catálogo de roles y textos sacados de la wiki. `deploy/`: despliegue.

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
4. **Espera el aviso de T3**, sin consultar el estado. Al terminar, lee el diff una vez: entero si toca lo que ve cada jugador, el orden de la noche o las migraciones; si es enorme, las partes delicadas. No repitas sus pruebas si el CI está verde.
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
| Release, versión, tag, subir a `main` | `release` |

Crea una skill técnica cuando un tema tenga reglas que se repiten o un fallo que ya ha pasado dos veces, no antes. Añade aquí su fila.

## Dónde mirar

- `docs/SIGUIENTES_PASOS.md`: estado, prioridades y decisiones abiertas. `docs/planificacion/ERRORES.md` y `DEUDA_TECNICA.md`: problemas conocidos. `TAREAS.md`: lo que hay que hacer o probar a mano.
- `docs/CHANGELOG.md`: qué ha cambiado. `CONTRIBUTING.md`: ramas, PR y releases.
- `docs/ARCHITECTURE.md` y `docs/ENGINE.md`: capas, dependencias y motor. Mandan sobre este resumen.
- `docs/ROLES_STATUS.md`: qué hace ya cada rol y qué falta. `docs/roles/` y `docs/wiki/`: la regla original.
- `docs/DATABASE.md`, `docs/DEPLOY.md`, `docs/GDD.md`. `docs/CHANGELOG.md`: qué ha cambiado.
- `ROLES_STATUS.md` y `CHECKLIST.md` son muy largos: busca el rol, no los leas enteros.

Si un dato importa, compruébalo en el código: la documentación puede ir por detrás.

## Reglas

- El motor no importa nada de red, base de datos ni reloj. `application/` no importa de `adapters/`.
- La web solo enseña lo que el servidor le manda a ese jugador: **nadie recibe información que su rol no debe saber**.
- Los comandos de una partida se procesan en serie, por su cola.
- Antes de cambiar un rol, compara con su página en `docs/wiki/`. Si la wiki tiene una errata, apúntala en `ROLES_STATUS.md`.
- Cambio de esquema = migración nueva en `apps/server/drizzle/`; nunca se edita una aplicada.

## Comprobar

`nice -n 19 pnpm check`: tipos y tests de motor, servidor y web (cerca de un minuto). Si `pnpm` no es la versión 12, usa `npx -y pnpm@12.10.1`.

Hay pruebas de partida completa en el navegador en `apps/web/e2e/` (necesitan servidor y PostgreSQL).

## Antes de dar un cambio por terminado

- ¿Puede alguien deducir un rol por algo que ahora recibe o deja de recibir?
- ¿Y si el jugador está muerto, encarcelado, bloqueado o se reconecta?
- ¿Una partida ya empezada sigue funcionando?
- Un test en el motor del caso que puede romperlo, `pnpm check` en verde y el cambio en `docs/CHANGELOG.md`.
- El cambio, en `docs/CHANGELOG.md`.
- En la PR, una línea por cada punto que aplique.

## Seguridad

- No toques los contenedores `elpueblo-*` ni `/compose/el-pueblo`: son los datos reales.
- Las imágenes y textos de la wiki son de sus autores: no añadas más sin preguntar.
- No leas, imprimas ni subas secretos: `.env` no, `.env.example` sí.
- Nada de `git reset --hard`, `git clean`, borrados recursivos ni publicar paquetes sin permiso explícito.
- Nunca push directo a `main` ni a `developer`. No despliegues si no te lo piden.
