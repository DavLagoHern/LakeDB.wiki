# Personalización y sesión

![Preferencias de LakeDB](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/preferencias.png)

## Apariencia

LakeDB permite adaptar el espacio de trabajo sin perder su diseño compacto:

- Tema oscuro, claro o según el sistema.
- Tamaño independiente para la interfaz, editor SQL y grid.
- Densidad normal o compacta.
- Zoom general mediante el menú de la aplicación.

## Restauración de sesión

En **Preferencias → Al abrir LakeDB** puedes elegir:

- **Restaurar sin conectar:** recupera pestañas y estado visual, manteniendo las conexiones cerradas.
- **Conectar excepto producción:** intenta recuperar conexiones no productivas.
- **No restaurar:** comienza con un espacio limpio.

Las conexiones marcadas como producción no se conectan automáticamente.

LakeDB puede conservar por workspace:

- Pestañas SQL y tablas abiertas.
- Documentos modificados, cursor y desplazamiento.
- Base seleccionada, filtros, orden y página.
- Tamaño y visibilidad de los paneles.

Los resultados de consultas y las contraseñas nunca forman parte del snapshot de sesión.

## Consultas e historial

También puedes configurar:

- Máximo de filas por resultado.
- Desconexión tras inactividad.
- Días y número máximo de entradas del historial.
- Si se guardan consultas que puedan contener datos sensibles.

Utiliza límites menores cuando trabajes con conexiones remotas lentas o tablas muy grandes.
