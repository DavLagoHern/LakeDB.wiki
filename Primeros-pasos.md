# Primeros pasos

![Nueva conexión en LakeDB](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/nueva-conexion.png)

## 1. Crear una conexión

Pulsa **Nueva conexión** y completa como mínimo:

- Nombre.
- Motor: MySQL o MariaDB.
- Host y puerto.
- Usuario.
- Contraseña temporal o guardada localmente.

Usa **Probar** para validar los datos antes de guardar. Con **Conectar** se guarda la configuración y se abre el workspace.

## 2. Elegir el entorno

Marca cada conexión como Local, Desarrollo, Staging o Producción. El entorno y el color ayudan a distinguir servidores y activan protecciones reforzadas cuando trabajas en producción.

Si solo necesitas consultar datos, activa **Modo solo lectura**.

![Conexiones agrupadas y diferenciadas por entorno](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/conexiones.png)

## 3. Explorar la base

Al conectar, LakeDB carga primero la lista de bases. El resto de objetos se obtiene al expandir cada categoría:

- Tables y Views.
- Procedures y Functions.
- Triggers y Events.

Haz doble clic en una tabla para abrir sus datos o utiliza su menú contextual para consultar estructura, índices, relaciones y DDL.

## 4. Ejecutar SQL

Crea una pestaña SQL, selecciona una base y escribe la consulta.

- Ejecuta la selección actual si existe.
- Si no hay selección, LakeDB intenta ejecutar la sentencia donde está el cursor.
- Utiliza la acción de ejecutar script para procesar varias sentencias secuencialmente.

## 5. Consultar historial y favoritos

El historial permite recuperar consultas anteriores y filtrarlas por conexión, base, estado o duración. Guarda las consultas habituales como favoritos y añade etiquetas para encontrarlas fácilmente.
