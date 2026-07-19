# Copias, importación y migraciones

![Herramientas de backup, restore y migraciones](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/herramientas.png)

## Exportar conexiones

LakeDB puede exportar conexiones en JSON o CSV. Las contraseñas se excluyen por defecto. Si decides exportarlas en texto legible, la aplicación exige una confirmación reforzada.

No compartas ni subas a Git archivos que contengan credenciales.

## Backup de configuración

Desde **Archivo → Backup de configuración** puedes exportar conexiones sin secretos, preferencias y estado de sesión a JSON.

La clave local y las contraseñas cifradas no se incluyen. Conserva también acceso a las credenciales originales. La restauración completa de este formato todavía está pendiente; las conexiones pueden importarse mediante los formatos de intercambio disponibles.

## Backup y restore SQL

Las herramientas de base de datos permiten:

- Exportar estructura y datos a SQL.
- Restaurar un archivo SQL.
- Comparar schemas.
- Copiar estructura y datos de una tabla.

Los destinos de producción exigen escribir `PRODUCCION` antes de restaurar o copiar.

## Limitaciones actuales

La comparación detecta tablas ausentes, adicionales o diferentes y compara estructura y recuentos. Todavía no ofrece un diff granular de todas las filas ni una sincronización visual multi-tabla completa.

Antes de una migración importante:

1. Crea un backup independiente y probado.
2. Prueba el proceso en un entorno no productivo.
3. Verifica permisos, charset, collation y versiones del servidor.
4. Comprueba el resultado antes de habilitar tráfico o continuar trabajando.
