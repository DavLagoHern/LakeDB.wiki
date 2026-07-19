# Conexiones, SSL y SSH

![Configuración de conexiones](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/nueva-conexion.png)

## Organización

Puedes guardar conexiones ilimitadas, asignarles un color y agruparlas en carpetas. Cada conexión abierta conserva su propio editor, base seleccionada y pestañas.

## Contraseñas

Puedes introducir una contraseña temporal o activar **Guardar contraseña localmente**. Las credenciales guardadas se cifran en el proceso principal de LakeDB y no se entregan a la interfaz web interna.

Al duplicar una conexión, la contraseña no se copia automáticamente.

## SSL

LakeDB admite estos modos:

- **Desactivado:** conexión sin TLS.
- **Preferido:** utiliza TLS cuando el servidor lo ofrece.
- **Requerido:** exige una conexión TLS.

También puedes proporcionar una CA en formato PEM y elegir si se verifica el certificado del servidor. En entornos sensibles, utiliza SSL requerido y conserva la verificación activada.

## SSH Tunnel

Activa **Usar SSH Tunnel integrado** y completa:

- Host y puerto SSH.
- Usuario SSH.
- Ruta de la clave privada, si corresponde.
- Intervalo de keepalive.

LakeDB utiliza el binario `ssh` del sistema y abre un puerto local efímero. No guarda passphrases SSH ni muestra una petición interactiva; si la clave tiene passphrase, debe estar disponible mediante `ssh-agent`.

## Reconexión automática

La reconexión puede reabrir la sesión después de determinados errores de red. LakeDB no vuelve a ejecutar automáticamente una consulta o escritura fallida, evitando duplicar operaciones.

## Importar conexiones

Desde **Importar conexiones** puedes utilizar:

- DBeaver.
- SQLyog.
- JSON o CSV de LakeDB.
- Archivos SQL con URLs MySQL/JDBC.

Revisa siempre las conexiones detectadas y decide cómo tratar posibles duplicados antes de importar.
