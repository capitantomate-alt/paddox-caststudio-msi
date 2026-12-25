# Privacidad

TeamPaddox CastStudio no tiene cuentas, publicidad ni telemetría propia, y no envía datos a quien lo publica. Todo lo que
sigue se queda en tus PCs o va a donde tú lo configures. Dudas sobre privacidad:
<contact@teampaddox.com>.

## Qué lee

- La memoria compartida que publica iRacing (o Le Mans Ultimate, `LMU_Data`) en el PC: telemetría y datos de la sesión, incluidos los **nombres, números
  de usuario y equipos de los pilotos** de la carrera.
- Las imágenes de coche y casco que da el servicio local de iRacing (`127.0.0.1:32034`) y las pinturas de
  `Documentos\iRacing\paint`.
- Con Le Mans Ultimate: su API local (`127.0.0.1:6397` y `6398`), solo en este PC, para cámaras y repeticiones.
- Si usas el aviso de Trading Paints: si su programa está instalado y abierto, y sus archivos `output.txt` y
  `config.xml` en `%APPDATA%\TradingPaints Downloader\`. Puede abrirlo o, si lo pides, reiniciarlo.
- Si envías imagen: la ventana del simulador (iRacing o Le Mans Ultimate) y solo su sonido.

## Qué guarda

En `%LOCALAPPDATA%\paddox-caststudio\` (perfiles, ajustes, nombres que escribas, registros y, si las activas,
grabaciones) y en `Documentos\paddox-caststudio\` (tus diseños). Las **grabaciones** contienen los datos de los pilotos
de la sesión: piénsalo antes de compartirlas. La contraseña de OBS y la de la sesión de iRacing que escribas en un
perfil se guardan **sin cifrar**.

## Qué envía, y a dónde

| Qué | A dónde |
|---|---|
| Datos de carrera, órdenes de cámara y ajustes (incluidos nombre y contraseña de la sesión) | Entre tus PCs y a quien abra la consola o los overlays: puerto 8765 del principal, en la red local |
| Búsqueda del principal | Mensajes UDP en la red local (puerto 8765) |
| Imagen y sonido del simulador | NDI® en la red local, o SRT a la dirección que configures |
| Órdenes de escenas y fuentes | OBS, por su WebSocket |
| Consulta y descarga de versiones nuevas | GitHub. GitHub ve tu dirección IP, como en cualquier descarga |

La ventana usa Microsoft Edge WebView2, que se rige por la
[declaración de privacidad de Microsoft](https://privacy.microsoft.com/privacystatement) y los ajustes de diagnóstico
de Windows.

## Los datos de otros pilotos

Si emites una carrera, muestras nombres de otras personas. Eres tú quien decide qué emites y quien responde de ello;
puedes cambiar a mano cualquier nombre en la pestaña **Pilotos**.
