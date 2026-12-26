# Hospital — Escritorio: versiones

Instaladores de la aplicación de escritorio para el personal del hospital. Este repositorio solo publica versiones; no contiene el código.

La aplicación necesita la dirección del servidor de tu hospital. Sin él no muestra ningún dato.

## Instalar en Ubuntu o Debian

Descarga el archivo `.deb` de la [última versión](../../releases/latest) y, en la carpeta donde quedó:

```bash
sudo apt install ./hospital-desktop_*_amd64.deb
```

## Sin permisos de administrador

Descarga el archivo `.AppImage`, dale permiso de ejecución y ábrelo:

```bash
chmod +x hospital-desktop-*-x86_64.AppImage
./hospital-desktop-*-x86_64.AppImage
```

## Actualizar

La aplicación avisa cuando hay una versión nueva y la instala desde un botón. Cada versión va firmada, y la aplicación rechaza cualquier archivo que no lleve esa firma.
