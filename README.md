# El Pueblo

Juego de roles ocultos al estilo Town of Salem, para partidas en persona con amigos, cada uno con su móvil. Uso privado: no se publica. Monorepo con pnpm 12, Node >= 22.12 y TypeScript: motor puro, servidor con Socket.IO y PostgreSQL 17, y web con Vite. Todo en español: textos, documentación y commits.

## Estructura

- `packages/engine/`: reglas del juego. Puro, sin red ni base de datos.
- `apps/server/`: casos de uso (`application/`) y adaptadores (`adapters/`). `apps/web/`: la web, por funcionalidad.
- `data/`: catálogo de roles y textos sacados de la wiki. `deploy/`: despliegue.

## Preparar el entorno

Hace falta Node 22 y pnpm 12.

```bash
pnpm install
pnpm check
```

Para levantarlo entero, «Probar en local» en `docs/DEPLOY.md`.

## Más

[Cómo contribuir](CONTRIBUTING.md) · [Siguientes pasos](docs/SIGUIENTES_PASOS.md) · [Changelog](docs/CHANGELOG.md)
