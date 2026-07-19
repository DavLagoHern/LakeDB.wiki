# Solución de problemas

## LakeDB no abre en macOS

Si la versión todavía no está notarizada:

1. Busca `LakeDB.app` en Finder.
2. Haz clic derecho → **Abrir**.
3. Confirma el diálogo de macOS.

Comprueba también que has descargado la versión para Apple Silicon desde las releases oficiales.

## No se puede conectar

Revisa:

- Host, puerto y usuario.
- Que el servidor acepte conexiones desde tu red.
- VPN o túneles corporativos necesarios.
- Permisos del usuario MySQL/MariaDB.
- Configuración SSL y CA.
- Host, usuario, clave y `ssh-agent` si utilizas SSH.

Abre la conexión y utiliza el bloque de diagnóstico copiable para distinguir errores de DNS, timeout, autenticación, SSL o permisos.

## La tabla no permite editar

La edición requiere una clave primaria o un índice `UNIQUE` completo sin valores nulos. También queda deshabilitada para vistas no actualizables, columnas generadas o conexiones en modo solo lectura.

## Una consulta se ha truncado

LakeDB limita las filas y bytes conservados por resultado para mantener estable la aplicación. Ajusta el máximo de filas en Preferencias o añade filtros y límites a la consulta.

## No aparece una contraseña importada

DBeaver y otros clientes pueden almacenar credenciales en formatos que no siempre se pueden recuperar. Introduce una contraseña manual o aplica usuario y contraseña globales durante el preview de importación.

## Diagnóstico local

Abre **Ver → Diagnóstico** para consultar eventos de inicio, IPC, conexiones y túneles SSH. Puedes copiar el diagnóstico de una conexión desde su editor.

Antes de crear un issue:

1. Reproduce el error una vez.
2. Copia el mensaje y los eventos relevantes.
3. Elimina datos internos o sensibles.
4. Abre una [incidencia](https://github.com/DavLagoHern/LakeDB/issues/new) con los pasos exactos.
