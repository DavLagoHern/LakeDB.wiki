# Preguntas frecuentes

## ¿LakeDB Free tendrá límites de conexiones o pestañas?

No. El plan Free está pensado como cliente de base de datos plenamente utilizable, sin límites artificiales de conexiones, pestañas o edición.

## ¿Pro será otra aplicación?

No. LakeDB será una única aplicación. En el futuro, una suscripción permitirá iniciar sesión y desbloquear las capacidades Pro sin instalar otro programa.

## ¿Se enviarán mis credenciales a la nube?

En la versión Free actual, no. Las credenciales se almacenan cifradas localmente y las conexiones se realizan desde tu equipo.

## ¿Qué motores admite?

El objetivo actual es MySQL y MariaDB. Las importaciones pueden mostrar conexiones de otros motores como incompatibles, pero no permiten utilizarlas.

## ¿Funciona en Windows o Intel?

La primera distribución pública está centrada en macOS con Apple Silicon. Windows e Intel requieren builds y validación específicos y no deben considerarse soportados todavía.

## ¿Tiene actualización automática?

Todavía no. Las nuevas versiones se publican en GitHub Releases y se instalan sustituyendo `LakeDB.app`.

## ¿Dónde están mis datos?

En el directorio local `userData` de Electron. Sustituir la aplicación no debería eliminar esos datos. Un backup de configuración no incluye contraseñas.

## ¿Puedo usar LakeDB en producción?

Sí, pero utiliza un usuario con permisos mínimos, activa el modo solo lectura cuando corresponda y conserva backups verificados. Las confirmaciones de LakeDB reducen accidentes, pero no sustituyen una política de acceso segura.

## ¿Dónde solicito una función?

Abre un [issue](https://github.com/DavLagoHern/LakeDB/issues/new) y describe el problema real que quieres resolver, el flujo esperado y por qué sería útil.
