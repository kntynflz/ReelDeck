# ReelDeck — bitácora de cambios

Historial breve por versión. Cada release actualiza esta bitácora.

## v10.0.6 — 2026-12-30
- Corte del cordón: fuera el servidor de Antigravity y Firebase. Catálogo y ranking de Para ti dentro del APK; perfil y biblioteca 100% locales, sin cuenta. Respaldo entre dispositivos: exportar/importar perfil.
- Incluye todo lo de la 10.0.5 (inventario TikTok/Facebook + semilla Facebook).
- (La v10.0.5 no se publicó por separado; su contenido va aquí.)

## v10.0.5 — 2026-12-29 (no publicada)
- Más inventario TikTok y Facebook en Para ti: +12 TikTok y +14 Facebook públicos verificados en español (TikTok 5→17, Facebook 6→20 en el mix).
- Arreglo de «Más de esto en Para ti» en Facebook: el visor de Reels mantiene la URL en `/reels/` sin ID; ahora guarda señal honesta de red en vez de fallar, y reconoce más patrones (watch, share, fb.watch, página/videos, grupos).
- (La v10.0.4 no se publicó por separado; su contenido va aquí.)

## v10.0.3 — 2026-12-29
- Balance del mix Para ti por red: cuotas YouTube 50% / TikTok 25% / Facebook 25%, máximo 2 seguidos de la misma red.

## v10.0.2 — 2026-12-29
- El comprobador de actualizaciones interno apunta a Codeberg (antes GitHub, cuenta suspendida).

## v10.0.1 — 2026-12-29
- Fuera las líneas claras en Para ti (banner oculto que se mostraba y scrollbar clara).

## v10.0.0 — 2026-12-29
- Logo nuevo verde espacial, azul abisal en header y botón +.
- x2 desactivado en Instagram por decisión de Adolfo (lag/freezes); sigue en Para ti, YouTube, TikTok y Facebook.

## v9.8.5 — 2026-12-29
- Facebook aterriza en Reels al entrar al carril (ventana de corrección, máx. 2 reintentos).
- Transición suave entre carriles y scroll de Para ti optimizado.

## v9.8.4 — 2026-12-29
- Menos calor: carriles ocultos pausados y Para ti invisible bajo el carril oficial.
- Intento de x2 suave en Instagram.

## v9.8.3 — 2026-12-29
- Facebook con aspecto correcto al entrar (carga inicial solo con WebView medido).

## v9.8.2 — 2026-12-29
- Facebook centrado a 440dp en pantalla interna del Fold.

## v9.8.1 — 2026-12-29
- x2 en Instagram sin pausar el reel; swipe fuera de modales; fuera tarjeta v8 obsoleta.

## v9.8.0 — 2026-12-29 (no publicada)
- Swipe horizontal ya no se dispara dentro de modales de ajustes.

## v9.7.0 — 2026-12-29
- Paquete de resiliencia: exportar/importar perfil Para ti, salud honesta del catálogo y sesiones, comprobador de actualizaciones.

## v9.6.0 — 2026-12-29
- Para ti en 9:16 exacto sin recortes.
- Mantener borde de pantalla = x2 mientras se sostiene.

## v9.5.0 — 2026-12-29
- Más catálogo Para ti (+84 canales YouTube públicos en el APK).
- Semilla «Más de esto en Para ti» desde carriles oficiales, solo a pedido.
- Tocar el chip activo refresca el carril.

## v9.4.0 — 2026-12-29
- Barra propia de TikTok oculta tras la barra de ReelDeck.

## v9.3.0 — 2026-12-29
- Barra blanca de Instagram oculta tras la barra de ReelDeck.

## v9.2.0 — 2026-12-29
- Ajustes estéticos: sin barra blanca ni botón flotante, header azul marino.

## v9.1.0 — 2026-12-29
- Para ti ya renderiza (rutas relativas en el APK) y swipe horizontal entre carriles.
- Instagram entra como carril oficial; orden Para ti | YouTube | TikTok | Facebook | Instagram.

## v9.0.0 — 2026-12-29
- Primera versión APK construida por Cthulhu desde el código v8 de Antigravity: carriles oficiales en WebViews con sesiones persistentes aisladas, Para ti local sin credenciales, UI empaquetada en el APK.
