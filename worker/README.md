# Worker de MediGuía

El Worker de producción se mantiene dentro de este repositorio, separado del frontend.

## Configuración

- Archivo principal: `worker/worker.js`
- Configuración Wrangler: `worker/wrangler.toml`
- Nombre del Worker: `mediguia-activation-api`
- Proyecto Firebase: `mediguia-access`
- Bucket R2: `mediguia-exams-private`

El archivo `worker.js` de la raíz y el `wrangler.toml` de la raíz se conservan por compatibilidad histórica. **No son el origen del Worker integrado**.

## Despliegue manual

Desde la raíz del repositorio:

```bash
npx wrangler deploy --config worker/wrangler.toml
```

Antes de desplegar, inicia sesión con la cuenta de Cloudflare que administra el Worker. No ejecutes el despliegue desde una copia local antigua.

## Cloudflare Workers Builds

Para que Cloudflare despliegue desde este repositorio:

- Repositorio: `DocMichi2026/mediguia`
- Rama de producción: `main`
- Directorio raíz: `/`
- Comando de despliegue: `npx wrangler deploy --config worker/wrangler.toml`

Si el panel separa el comando de compilación del comando de despliegue, deja el de compilación vacío cuando no se requiera compilación y coloca el comando anterior en despliegue. No configures `worker/` como directorio raíz porque el repositorio contiene también el frontend.

## Recursos que permanecen en Cloudflare

Wrangler configura el binding R2 `EXAMS_BUCKET` con el bucket `mediguia-exams-private`. Los secretos no se guardan en Git:

- `WHATSAPP_SECONDARY` debe permanecer configurado como secreto en Cloudflare.
- `FIREBASE_SERVICE_ACCOUNT_JSON` debe permanecer configurado como secreto en Cloudflare; el Worker lo necesita para autenticar las operaciones administrativas y de Firestore.

No reemplaces ni elimines secretos, bindings o recursos existentes durante el cambio de repositorio.

## Verificación posterior

1. Ejecuta el despliegue desde Cloudflare Builds o con el comando manual.
2. Comprueba `https://mediguia-activation-api.victoryurememanuel.workers.dev/health`.
3. Comprueba después, desde la cuenta OWNER, las funciones administrativas, Firestore y el acceso a contenido privado.
4. Confirma que R2 sigue vinculado y que el secreto de WhatsApp secundario sigue presente.

El repositorio independiente `Emanuel2881/mediguia-activation-api` se conserva como respaldo y no se elimina.
