# Cómo trabajamos en El Pueblo

Personas y agentes de IA escriben en este repositorio. Esto es lo que hay que saber para no pisarse. Los agentes siguen además [`AGENTS.md`](AGENTS.md): Claude orquesta desde T3 Code y DeepSeek (`programador`) hace las tareas.

## Ramas

- **`main`**: lo desplegado o listo para desplegar. Solo llega aquí por PR desde `developer`.
- **`developer`**: integración. Cada cosa nueva entra por PR desde su rama.
- **`feature/`, `fix/`, `refactor/`, `docs/`, `chore/`**: una rama por cada cosa, creada desde `developer`.

```
feature/x ──┐
            ├─▶ developer ──▶ main
fix/y ──────┘
```

No se hace push directo a `main` ni a `developer`. GitHub no lo impide en este repositorio: la norma la cumplimos nosotros.

## Preparar el entorno

Hace falta Node 22 y pnpm 12.

```bash
pnpm install
pnpm check
```

Para levantarlo entero, «Probar en local» en `docs/DEPLOY.md`.

## Flujo del día a día

Nombre de la rama: `feature/<nº issue>-algo-corto` (o `fix/`, `refactor/`). Lo que no cierra una issue va como `docs/algo-corto` o `chore/algo-corto`.

```bash
git fetch origin
git switch -c feature/12-algo origin/developer
# cambios y commits
git push -u origin feature/12-algo
```

Los commits siguen [Conventional Commits](https://www.conventionalcommits.org/es/) en español, `tipo(alcance): descripción`, en minúscula y sin punto final: `fix(motor): descripción (#12)`. Tipos: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`.

Si `developer` ha avanzado, tráelo a tu rama con `git merge origin/developer`. Nunca rebase ni force-push en una rama compartida.

## Pull requests

- Siempre por PR a `developer`, aunque el cambio sea pequeño, con la plantilla rellena y `Closes #<n>`.
- El **título de la PR es el commit final**: se mergea con **squash** y con el CI en verde.
- Apunta el cambio en [`docs/CHANGELOG.md`](docs/CHANGELOG.md).
- GitHub solo cierra la issue al llegar a `main`: al mergear en `developer`, ciérrala a mano con el enlace a la PR.
- Las PR que abre un agente las mergea un agente, después de leer el diff y con el CI en verde, sin esperar otra revisión. Si se habla directamente con el `programador`, este pregunta antes.

## Pruebas y CI

`pnpm check` pasa tipos y tests. Una regla nueva del juego lleva su test en `packages/engine/test/`. Cada PR ejecuta el check `test`: en rojo no se mergea.

Lo que solo se puede probar a mano se apunta en [`docs/planificacion/TAREAS.md`](docs/planificacion/TAREAS.md).

## Issues y etiquetas

El trabajo abierto vive en las issues, con su plantilla. El repositorio es público: no pongas contraseñas, correos ni datos personales.

- **Tipo**: `bug` o `enhancement`.
- **Prioridad**: `P1` (lo siguiente), `P2` (después) y `P3` (algún día).
- **Tamaño**: `esfuerzo-S`, `esfuerzo-M` y `esfuerzo-L`.

## Releases y versiones

Cada PR `developer → main` es una release y va con **merge commit**, cuando el dueño del proyecto lo pide. No despliega: es un paso aparte (`docs/DEPLOY.md`).

- Versión `vMAYOR.MENOR.PARCHE`: MAYOR si rompe datos, configuración o algo que se usa; MENOR si hay algún `feat`; PARCHE para el resto.
- El tag y la Release de GitHub se crean al terminar, con las notas sacadas de los títulos de las PR. El procedimiento está en la skill `release`.
