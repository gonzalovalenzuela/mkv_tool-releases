# MKV Renamer Tool

Ordena las pistas de audio y subtítulos de tus archivos `.mkv`, todos de una vez. Gratis para macOS, Windows y Linux, en español e inglés.

*Tidy the audio and subtitle tracks of your `.mkv` files, all at once. Free for macOS, Windows and Linux, in Spanish and English.*

Más información / More info: <https://mkvtool.com>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/dark_simulacion_mac.webp">
  <img src="img/light_simulacion_mac.webp" alt="Simulación en macOS: nombres de pista antes y después" width="1240">
</picture>

| Windows | Linux |
|---|---|
| ![Simulación en Windows](img/light_simulacion_win.webp) | ![Simulación en Linux](img/light_simulacion_linux.webp) |

## Descargas

Siempre la última versión. Las anteriores están en [Releases](https://github.com/gonzalovalenzuela/mkv_tool-releases/releases).

| Sistema | Requisitos | Instalador |
|---|---|---|
| macOS | macOS 13 o superior, Apple Silicon | [.dmg](https://github.com/gonzalovalenzuela/mkv_tool-releases/releases/latest/download/mkv_tool-macos-arm64.dmg) |
| Windows | Windows 10 u 11, 64 bits | [.exe](https://github.com/gonzalovalenzuela/mkv_tool-releases/releases/latest/download/mkv_tool-windows-x64-setup.exe) |
| Debian, Ubuntu y derivadas | x86_64 | [.deb](https://github.com/gonzalovalenzuela/mkv_tool-releases/releases/latest/download/mkv_tool-linux-amd64.deb) |
| Fedora, RHEL, Rocky y Alma | x86_64 | [.rpm](https://github.com/gonzalovalenzuela/mkv_tool-releases/releases/latest/download/mkv_tool-linux-noarch.rpm) |

## Instalación

- **macOS:** arrastra la app a Aplicaciones. Si el sistema la bloquea al abrirla, ejecuta una vez `xattr -cr "/Applications/MKV Renamer Tool.app"` en Terminal.
- **Windows:** si SmartScreen avisa, elige «Más información» y luego «Ejecutar de todas formas».
- **Debian y Ubuntu:** `sudo apt install ./mkv_tool-linux-amd64.deb`
- **Fedora:** `sudo dnf install ./mkv_tool-linux-noarch.rpm`
- **RHEL, Rocky y Alma:** instala antes MKVToolNix desde el repositorio de su autor y luego el `.rpm`:

  ```bash
  sudo dnf install epel-release && sudo crb enable
  sudo rpm -Uhv https://mkvtoolnix.download/almalinux/bunkus-org-repo-2-4.noarch.rpm
  sudo dnf install mkvtoolnix
  ```

## Funciones

- Normalizar los nombres de las pistas según su idioma, o renombrar una sola.
- Cambiar la pista por defecto y las marcas (forzada, para sordos, comentario).
- Integrar subtítulos `.srt`; si no están en UTF-8, los convierte antes.
- Eliminar una pista de subtítulo o conservar solo ciertos idiomas.
- Quitar los nombres de todas las pistas y limpiar metadata.
- Guardar varias acciones como receta.
- Simular antes de aplicar y deshacer el último lote de cambios hechos en el archivo original.
- Diccionario local para agregar nombres e idiomas propios.

## Licencia

MKV Renamer Tool es software propietario y gratuito. El texto completo viene con cada instalador.

## Componentes de terceros

| Componente | Licencia | Incluido en |
|---|---|---|
| **MKVToolNix** (`mkvmerge`, `mkvpropedit`, `mkvextract` y sus librerías) | GPL-2.0-or-later | macOS y Windows. En Linux se instala como dependencia |
| **Python** | PSF-2.0 | Windows. En Linux se usa el del sistema |
| **PyInstaller** (bootloader) | GPL-2.0 con excepción para programas empaquetados | Windows |
| **pywebview** (ventana nativa) | BSD-3-Clause | Windows y Linux |
| **bottle** y **proxy_tools** | MIT | Windows y Linux |
| **typing_extensions** | PSF-2.0 | Windows y Linux |

La app ejecuta MKVToolNix como programas independientes (no enlaza con ellos).

### Código fuente de MKVToolNix (oferta de la GPL)

El código fuente de la versión incluida (ver `mkvtoolnix/VERSION` dentro de la app) está disponible en
<https://mkvtoolnix.download/sources/> y <https://gitlab.com/mbunkus/mkvtoolnix>.
Quien reciba esta aplicación puede pedirlo también a info@mkvtool.com.
Las librerías copiadas junto a MKVToolNix (Boost, FLAC, libebml, libmatroska, Qt Core, ICU, etc.)
conservan sus propias licencias.
