# TESTING — BeatDrop

Informe de pruebas de compatibilidad y responsive. Máximo 1-2 páginas.

## 1. Entorno de prueba
- Servidor: Live Server (VS Code), URL: `http://127.0.0.1:5500/src/Inicio.html`
- Versiones: navegador y sistema operativo de cada prueba.

## 2. Dispositivos simulados (DevTools)
| Dispositivo | Resolución | Captura | Resultado |
|---|---|---|---|
| iPhone 16 | 393×852 | `capturas-testing/iphone16.png` | Galería de imágenes carga correctamente |
| Pixel 9 Pro | 427×952 | `capturas-testing/pixel9pro.png` | Galería de imágenes carga correctamente |

## 3. Navegadores
| Navegador | Versión | Captura | Vídeo (WebM/MP4) | Imágenes (WebP/JPG) |
|---|---|---|---|---|
| Chrome | (indicar versión) | `capturas-testing/iphone16.png`, `capturas-testing/pixel9pro.png`, `capturas-testing/chrome-video.png`, `capturas-testing/chrome-video-playing.png` | Carga y reproduce correctamente (duración 0:10, reproductor a pantalla completa en Pixel 9 Pro) | Galería carga correctamente |
| Firefox | 148.0 | `capturas-testing/firefox.png`, `capturas-testing/firefox-iphone.png`, `capturas-testing/firefox-video.png`, `capturas-testing/firefox-video-playing.png` | Carga y reproduce correctamente (duración 0:10, reproductor a pantalla completa en iPhone 14/15/16) | Galería carga correctamente (Pixel 8/9 en modo responsive, 412×915; iPhone 14/15/16 en modo responsive, 393×852) |

## 4. Incidencias y solución
- Consola (Chrome, Inicio.html): `GET /favicon.ico 404 (Not Found)`. El navegador pide un icono que el proyecto no define. No afecta a la reproducción de imágenes ni de vídeo. Solución: añadir `<link rel="icon" href="media/img/logo-beatdrop.svg" type="image/svg+xml">` en el `<head>`.

## 5. Conclusiones
- Las imágenes y el vídeo cargan en Chrome y en Firefox, en modo móvil y escritorio simulado.
