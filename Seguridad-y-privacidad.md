# Seguridad y privacidad

## Datos locales

LakeDB funciona localmente. Actualmente no incluye telemetría, anuncios ni sincronización Cloud, y no envía tus conexiones o consultas a un servicio de LakeDB.

La configuración reside en el directorio `userData` de Electron. Los resultados grandes se conservan temporalmente en memoria y no forman parte del snapshot de sesión.

## Credenciales

Las contraseñas guardadas se cifran con AES-256-GCM en una tabla separada de SQLite. La clave local se guarda en `credentials.local.key` con permisos restringidos.

Este diseño protege frente a una lectura casual de SQLite, pero una persona con control completo de tu sesión de macOS y acceso simultáneo a la base y a la clave local podría recuperar los secretos. Protege tu usuario, disco y copias de seguridad del sistema.

## Frontera de la aplicación

La interfaz no tiene acceso directo a Node.js, SQLite, credenciales, filesystem o sockets MySQL. Las operaciones pasan por una API limitada y validada en el proceso principal de Electron.

LakeDB también bloquea navegación externa, nuevas ventanas y permisos no solicitados.

## Consultas peligrosas

La aplicación analiza conservadoramente el SQL y solicita confirmación para operaciones como:

- `DELETE` o `UPDATE` sin `WHERE`.
- `DROP` y `TRUNCATE`.
- Cambios destructivos mediante `ALTER`.

En producción, las operaciones peligrosas requieren escribir `PRODUCCION`.

Estas barreras reducen errores accidentales, pero no sustituyen usuarios MySQL con permisos mínimos, backups ni procedimientos de revisión.

## Diagnóstico

El log local intenta sanear errores y secretos. Antes de adjuntarlo a una incidencia, revísalo y elimina cualquier host, usuario, nombre interno o dato que no quieras compartir públicamente.
