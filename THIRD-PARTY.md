# Licencias de terceros — BoomCat (by: Greses)

## Tipografías (incluidas en la app)

| Fuente | Autores | Licencia | Texto completo |
|---|---|---|---|
| Jersey 15 | The Soft Type Project Authors | SIL Open Font License 1.1 | `Jersey15-OFL.txt` |
| Handjet (reserva para cirílico) | The Handjet Project Authors | SIL Open Font License 1.1 | `Handjet-OFL.txt` |

## Sonidos

Maullidos descargados de Pixabay (Pixabay Content License), de los autores **dragon-studio**, **virtual_vibes**,
**magiaz** y **u_o5lu7i5i2p**. Se han recortado y normalizado para BoomCat.

La música y los efectos de interfaz son originales: se sintetizan por código (`scripts/synth_music.mjs`,
`scripts/synth_sfx.mjs`).

## Ilustraciones

Los perritos, iconos, fondos, gorritos y el logotipo de BoomCat son diseños originales en SVG.

## Software incluido en la aplicación

| Componente | Licencia |
|---|---|
| Electron (incluye Chromium y Node.js) | MIT (Electron); BSD y otras (Chromium); MIT (Node.js). Los avisos completos se instalan junto al `.exe`: `LICENSE.electron.txt` y `LICENSES.chromium.html` |

La aplicación no lleva ninguna otra dependencia en tiempo de ejecución.

## Herramientas usadas para construirla (no se distribuyen)

| Herramienta | Licencia |
|---|---|
| Vite | MIT |
| TypeScript | Apache-2.0 |
| Vitest | MIT |
| Playwright | Apache-2.0 |
| electron-builder | MIT |
| esbuild | MIT |
| NSIS | zlib/libpng |
| rembg | MIT |
| Real-ESRGAN (pesos `RealESRGAN_x4plus`) | BSD-3-Clause |
| PyTorch | BSD-3-Clause |
| Pillow | MIT-CMU |
| NumPy / SciPy | BSD-3-Clause |
| FFmpeg | LGPL / GPL (se usa como herramienta externa) |
