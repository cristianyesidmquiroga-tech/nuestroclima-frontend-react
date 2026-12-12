# AGENTS.md

Frontend de **Nuestro Clima**: el dashboard de la finca en React, que consume la
API del backend. Conserva el diseño del dashboard del sistema anterior (los CSS
`base`, `header-current` y `tabs-charts` se trajeron tal cual).

## Bases de datos (regla número uno, por encima de todas)

- Jamás se borra una base de datos: ni producción, ni staging, ni local, ni la de pruebas. Nada de `DROP DATABASE`, `DROP TABLE`, `TRUNCATE`, `DELETE` sin `WHERE`, `docker compose down -v`, `docker volume rm`, `supabase db reset`, `flyway clean`, borrar un archivo `.sqlite` ni migraciones que eliminen tablas o columnas con datos. Si una tarea parece necesitarlo, se para y se le pregunta al dueño del repo; nada más lo autoriza.
- Migraciones, datos nuevos y CRUD completo se prueban solo en una base de pruebas aparte: mismo esquema (aplicando las migraciones) y llena solo con datos inventados. Nada de datos reales, ni copias de ellos, ni datos parecidos. Si algo falla ahí, a la base original no le pasa nada.
- Las pruebas nunca se conectan a la base real: usan una base en memoria o su propia variable de conexión de pruebas, y fallan si esa variable falta.
- Antes de cualquier cambio de esquema en una base real, respaldo verificado.

## Stack

- React 18, Vite. Sin framework de UI: CSS propio con clases `gw-*`.
- La API se configura con `VITE_API_URL`.

## Estructura

- `src/components/` vistas y componentes.
- `src/api/` cliente HTTP hacia el backend.
- `src/styles/` CSS del dashboard (conservado del sistema anterior).
- `public/static/img/` imágenes del dashboard.

## Reglas

- Una contribución por funcionalidad; commits en español `tipo: descripcion`.
- Todo cambio entra por Pull Request; se fusiona solo con `pruebas` y `codeql`
  en verde (squash y borrar rama). Nada de push directo a `main`.
- Nada de `git push --force` ni reescribir historial publicado.
- Sin emojis en la interfaz ni en los entregables.
- Cambios visuales: verificar en navegador (móvil y escritorio) antes de dar por
  terminado. No inventar datos; si un dato no existe, se oculta o muestra vacío.
- El `.env` real nunca se sube; solo `.env.example`.
