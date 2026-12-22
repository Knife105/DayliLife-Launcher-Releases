# DayliLife Launcher

Launcher de Windows para entrar a **DayliLife Roleplay** (GTA San Andreas, open.mp).

## Descargar

Ve a [Releases](https://github.com/Knife105/DayliLife-Launcher-Releases/releases/latest), descarga
`DayliLifeLauncher-Setup.exe` y ábrelo. Se instala solo para tu usuario (no pide administrador) y se actualiza solo.

> Mientras no esté firmado, Windows puede mostrar «Windows protegió su PC»: pulsa **Más información** y
> **Ejecutar de todas formas**.

## Qué hace

- Entras con tu cuenta de [rol.daylilife.com](https://rol.daylilife.com/) y un código que te da la web en
  [rol.daylilife.com/obtener-codigo](https://rol.daylilife.com/obtener-codigo).
- Eliges la carpeta de tu GTA San Andreas. Tiene que ser la versión 1.0: si tienes la de Steam o la del Rockstar
  Launcher, te explica cómo bajarla con una herramienta gratuita que usas tú sobre tu propia copia.
- Si te falta SA-MP, descarga su instalador oficial y lo abre. El cliente de open.mp se descarga de open.mp.
- Revisa la carpeta del juego y te conecta al servidor con tu nombre. ENB/ReShade, texturas, modelos y arreglos
  conocidos están permitidos. CLEO, MoonLoader y SAMPFUNCS solo valen con los mods del apartado **Mods** o los que
  apruebe el staff. Las trampas, como s0beit, no están permitidas.

DayliLife no reparte archivos de Rockstar Games: necesitas tu propia copia del juego.

## Actualizaciones y seguridad

Cada versión trae `actualizacion.txt`, un manifiesto firmado (RSA-PSS SHA-256) con la versión, el tamaño y la huella
SHA-256 del `.exe`. El launcher solo se actualiza si la firma es válida, la versión es más nueva y la huella coincide.
La clave privada no está en GitHub.

Este repositorio es solo para descargas: el código del launcher es privado. Los archivos «Source code» que GitHub
añade a cada versión solo contienen este repositorio.
