# Tablas y edición segura

## Consultar una tabla

El visor ofrece:

- Datos paginados desde el servidor.
- Ordenación múltiple.
- Filtros parametrizados.
- Búsqueda server-side.
- Columnas, índices, claves foráneas y DDL.

## Editar datos

LakeDB permite editar, insertar, duplicar y marcar filas para eliminar. Los cambios se mantienen primero en un buffer local y no llegan al servidor hasta pulsar **Aplicar**.

Antes de aplicar puedes revisar el resumen y el SQL generado o descartar todos los cambios.

## Identidad segura de fila

La edición solo se habilita cuando la tabla tiene una identidad fiable:

1. Clave primaria; o
2. Índice `UNIQUE` completo sin columnas anulables.

Si LakeDB no puede identificar exactamente una fila, mantiene la tabla en modo de consulta.

## Conflictos y rollback

Al aplicar cambios, LakeDB abre una transacción, bloquea la fila y compara sus valores originales. Si otra persona la modificó o una operación no afecta exactamente a una fila, se revierte el lote completo y el buffer permanece disponible para revisarlo.

## Producción y solo lectura

- Una conexión en modo solo lectura bloquea escrituras y DDL.
- Las operaciones peligrosas en producción requieren escribir `PRODUCCION`.
- Revisa siempre el nombre, color, entorno y base destino antes de aplicar cambios.
