# MediGuía — estructura unificada

Este repositorio será el punto central del proyecto. La rama `consolidacion-monorepo`
prepara la integración sin alterar los repositorios ni los despliegues actuales.

## Estructura

- `index.html`, `cuenta.html`, `admin.html`, `invitacion.html` y demás archivos en la raíz:
  interfaz web actualmente publicada por GitHub Pages. Se mantienen en su ubicación
  para no romper las rutas existentes.
- `worker/`: Cloudflare Worker y configuración Wrangler.
- `examenes/`: simuladores, bancos y recursos del repositorio Ex-menes-virtuales.
- `respaldo/`: espacio reservado para documentación o respaldos adicionales; los
  respaldos de exámenes ya existentes se conservan dentro de su estructura original.

## Sincronización

En GitHub Actions se puede ejecutar manualmente **Sincronizar fuentes de MediGuía**.
El flujo copia las versiones actuales de los repositorios públicos
`Emanuel2881/mediguia-activation-api` y `Emanuel2881/Ex-menes-virtuales`
a las carpetas `worker/` y `examenes/`.

Los repositorios de origen no se modifican ni se eliminan. La sincronización no
despliega automáticamente el Worker ni cambia la configuración de GitHub Pages.

## Despliegues

- GitHub Pages sigue publicando la raíz para conservar las URLs actuales.
- Cloudflare Workers se despliega desde `worker/wrangler.toml`.
- R2 sigue siendo privado; no se deben publicar los exámenes protegidos directamente
  desde GitHub Pages ni cambiar sus rutas de acceso sin probar el Worker.

## Próxima etapa: interfaz unificada por rol

La interfaz estudiantil y el panel administrativo deben compartir la misma sesión y
la misma entrada. El servidor seguirá siendo la autoridad: ocultar controles en HTML
no concede ni revoca permisos. OWNER, CO-OWNER y estudiantes deben recibir únicamente
las funciones permitidas por el Worker.

No se debe fusionar ni reemplazar todavía `index.html` y `admin.html`: primero hay
que integrar y probar la sesión Firebase, la lectura del rol y cada ruta administrativa.
