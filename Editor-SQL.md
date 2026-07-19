# Editor SQL

LakeDB utiliza Monaco Editor y permite mantener varias pestañas SQL independientes por conexión.

## Ejecución

- **Selección:** ejecuta solamente el texto seleccionado.
- **Sentencia actual:** ejecuta la sentencia situada bajo el cursor.
- **Script:** divide el documento y ejecuta las sentencias secuencialmente.
- **Cancelar consulta:** solicita al servidor detener la consulta mediante `KILL QUERY`.

Las sentencias se separan en LakeDB sin habilitar `multipleStatements` en el driver.

## Resultados

Cada conjunto de resultados aparece en su propia pestaña. Desde la grid puedes:

- Copiar celdas o filas.
- Copiar una fila como `INSERT` o `UPDATE`.
- Exportar a CSV, JSON o Excel-compatible `.xls`.

Los resultados grandes se limitan y se mantienen temporalmente en memoria; no se guardan en la sesión local.

## Archivos y sesión

Puedes abrir, guardar y guardar como archivos `.sql`. LakeDB conserva las pestañas, documentos sin guardar, cursor y desplazamiento para restaurar el workspace después.

Las conexiones de producción se restauran desconectadas para evitar accesos accidentales.

## Historial y favoritos

El historial registra resultado, duración y número de filas según las preferencias de retención. Las consultas potencialmente sensibles pueden excluirse del historial.

Los favoritos admiten nombre, descripción, conexión, base y etiquetas.
