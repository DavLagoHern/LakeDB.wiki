# Instalación

![Inicio limpio de LakeDB](https://raw.githubusercontent.com/DavLagoHern/LakeDB/main/assets/screenshots/inicio.png)

## Requisitos actuales

- macOS con Apple Silicon.
- Acceso de red al servidor MySQL o MariaDB que quieras utilizar.
- El binario `ssh` de macOS si vas a usar un túnel SSH.

## Instalar LakeDB

1. Abre las [releases oficiales](https://github.com/DavLagoHern/LakeDB/releases).
2. Descarga `LakeDB-mac-arm64.zip` de la versión más reciente.
3. Descomprime el ZIP.
4. Mueve `LakeDB.app` a la carpeta `Aplicaciones`.
5. Abre LakeDB.

## Primer arranque sin notarización

Mientras las primeras versiones no estén firmadas y notarizadas con Developer ID, macOS puede bloquear el arranque normal.

1. Abre Finder y entra en `Aplicaciones`.
2. Haz clic derecho sobre `LakeDB`.
3. Selecciona **Abrir**.
4. Confirma de nuevo con **Abrir**.

Descarga LakeDB únicamente desde este repositorio oficial. Cada release incluye un archivo `.sha256` para verificar el ZIP.

## Actualizar

LakeDB todavía no tiene actualización automática. Para actualizar:

1. Cierra LakeDB desde el menú de la aplicación.
2. Descarga la nueva versión.
3. Sustituye `LakeDB.app` en `Aplicaciones`.
4. Abre la aplicación normalmente.

Los datos locales se guardan fuera del paquete de la aplicación, por lo que sustituir el `.app` no elimina tus conexiones ni preferencias. Aun así, antes de una actualización importante es recomendable exportar las conexiones y crear un backup de configuración.
