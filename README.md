# TuxOS

**TuxOS** es una distribución Linux basada en Arch, pensada para que cualquiera pueda usar su computadora sin pelearse con la terminal y con la **máxima compatibilidad** posible: programas de Windows, paquetes `.deb` y `.rpm`, Flatpak y el AUR, todo desde un solo sistema.

## Características

- **Base Arch Linux** con `pacman` y acceso al **AUR**.
- **Escritorio KDE Plasma**.
- **Kernel `linux-cachyos`** del repositorio genérico de CachyOS (compatible con CPUs x86-64-v2).
- **Instalador gráfico (Calamares)** con soporte para arranque **BIOS y UEFI**.
- **Compatibilidad de programas**
  - Archivos `.exe` mediante **Wine**.
  - Paquetes `.deb` y `.rpm` mediante contenedores **Distrobox** (`tuxos-debian` y `tuxos-fedora`).
  - Flatpak.
- **Actualizador de TuxOS**: aplicación gráfica que busca actualizaciones del sistema, del AUR (opcional), de Flatpak y de los contenedores Debian y Fedora. Puede avisar con notificaciones y actualiza todo desde una terminal paso a paso.
- **Terminal con `fastfetch`** de TuxOS, con logo a color de 24 bits (y ASCII de respaldo).
- **Marca propia** en el arranque (BIOS, UEFI y GRUB), el inicio de sesión y la información del sistema.

## Requisitos mínimos recomendados

| | |
|---|---|
| Procesador | x86-64 con soporte x86-64-v2 |
| Memoria | 4 GB de RAM (8 GB recomendados) |
| Disco | 30 GB o más |
| Arranque | BIOS o UEFI |

TuxOS fue probado en un equipo con Intel Celeron N4500, 8 GB de RAM y SSD de 128 GB, además de máquinas virtuales con QEMU.

## Cómo probarlo

1. Descargá desde [Releases](../../releases/latest) todas las partes (`tuxos.iso.parte-00`, `tuxos.iso.parte-01`...) y el archivo `SHA256SUMS`, en la misma carpeta. La ISO va partida porque GitHub no acepta archivos de más de 2 GB.
2. Uní las partes y verificá que la ISO esté completa:
   ```bash
   cat tuxos.iso.parte-* > TuxOS-0.1-x86_64.iso
   sha256sum -c SHA256SUMS
   ```
   Tiene que decir `TuxOS-0.1-x86_64.iso: La suma coincide` (o `OK`). En Windows se unen con `copy /b tuxos.iso.parte-00 + tuxos.iso.parte-01 TuxOS-0.1-x86_64.iso`.
3. Grabala en un pendrive (por ejemplo con `dd` o con una herramienta como Ventoy o balenaEtcher).
4. Arrancá desde el pendrive. Podés usar TuxOS en modo *live* sin instalar nada.
5. Para instalarlo, abrí el instalador y seguí los pasos.

### Probar en una máquina virtual (QEMU)

```bash
qemu-system-x86_64 -enable-kvm -m 4G -cdrom TuxOS-0.1-x86_64.iso -boot d
```

## Actualizar el sistema

Abrí el **Actualizador de TuxOS** desde el menú de aplicaciones. Muestra lo pendiente por origen (sistema, AUR, Flatpak, contenedores) y, al presionar **Actualizar ahora**, abre una terminal que realiza la actualización.

Las funciones de AUR y otras dependencias opcionales se instalan con el botón **Instalar opcionales**.

## Impresoras

TuxOS incluye CUPS. Muchas impresoras se detectan solas. Algunos fabricantes (por ejemplo Brother) distribuyen controladores solo como `.deb`/`.rpm` o en el AUR; en esos casos se pueden instalar desde el AUR o desde el contenedor Debian/Fedora.

## Estado del proyecto

TuxOS está en desarrollo activo. Puede haber errores; si encontrás alguno, abrí un *issue* indicando tu hardware y los pasos para reproducirlo.

## Créditos

TuxOS se apoya en el trabajo de muchos proyectos: Arch Linux, KDE, CachyOS, archiso, Calamares, Wine, Distrobox, fastfetch, y de arch-update y cachy-update, que inspiraron el actualizador.

Logo: la mascota Tux fue creada por Larry Ewing usando GIMP, y se usa bajo los términos de su licencia, que permite usarla y modificarla dando crédito al autor ("Larry Ewing and The GIMP"). Las versiones de TuxOS (fondos, pantalla de arranque y el logo en bloques de color de la terminal) son adaptaciones a partir de ese diseño original.

## Código fuente

TuxOS está armado con paquetes de **Arch Linux** y de **CachyOS**, cada uno con su propia licencia (GPL, LGPL, MIT y otras). La lista exacta de paquetes y versiones de cada ISO está en el archivo `pkglist.x86_64.txt` de su [release](../../releases).

El código fuente de esos paquetes se puede conseguir en:

- **Arch Linux**: la receta de compilación (PKGBUILD) de cada paquete está en [gitlab.archlinux.org/archlinux/packaging/packages](https://gitlab.archlinux.org/archlinux/packaging/packages), e indica de dónde se descarga el código original. Las versiones anteriores de los paquetes están en el [Arch Linux Archive](https://archive.archlinux.org/).
- **CachyOS**: el kernel `linux-cachyos` está en [github.com/CachyOS/linux-cachyos](https://github.com/CachyOS/linux-cachyos), y los demás paquetes de su repositorio (entre ellos `cachyos-calamares`, `mesa`, `sddm` y `linux-firmware`) en [github.com/CachyOS/CachyOS-PKGBUILDS](https://github.com/CachyOS/CachyOS-PKGBUILDS).

**Oferta de código fuente:** si necesitás el código fuente correspondiente de cualquier paquete incluido en una ISO de TuxOS, abrí un *issue* en este repositorio indicando el paquete y la versión, y te lo entregamos sin cargo. Esta oferta vale por al menos tres años desde la publicación de cada versión.

## Licencia

El código propio de TuxOS (scripts de construcción, Actualizador de TuxOS y archivos de configuración) se distribuye bajo la GNU General Public License v3.0 o posterior (GPL-3.0-or-later).

Este programa es software libre: podés redistribuirlo y modificarlo bajo los términos de la GPL publicada por la Free Software Foundation, ya sea la versión 3 de la licencia o, a tu elección, cualquier versión posterior. Se distribuye con la esperanza de que sea útil, pero sin ninguna garantía.

Los paquetes que forman parte de la distribución (kernel, KDE, Wine, etc.) conservan sus propias licencias. El logo de Tux se rige por la licencia de su autor, indicada en los créditos.
