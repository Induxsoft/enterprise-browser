# Induxsoft AppDesk para Windows 3.0.0

Un solo archivo, sin instalar nada más. Windows 10 y 11.

| Equipo | Archivo | SHA-256 |
|---|---|---|
| Intel o AMD (la mayoría) | `x64/appdesk.exe` | `7d5b4ac468a374831eb7c4edfc098bd3fe4a46f024e55326a7e436f94ccf5061` |
| ARM (Snapdragon) | `arm64/appdesk.exe` | `31976d6674b32c65834181b64a102a99431147c22cf355a65ae91623f2176546` |

También en https://appdesk.induxsoft.net/descargas/windows/x64/appdesk.exe (y arm64).

## Uso

```bat
appdesk.exe                          :: pantalla de inicio
appdesk.exe install                  :: instalar para este usuario (menú Inicio, sin administrador)
appdesk.exe http://192.168.1.50/pos/ fullscreen topmost close-password=1234
appdesk.exe tray-start               :: modo agente (oculto, ícono junto al reloj)
appdesk.exe help                     :: todas las opciones
```

- Acepta todos los parámetros y el `app.ini` del EnterpriseBrowser de 2023.
- Para que una copia guarde sus datos en su propia carpeta, pon junto al exe un archivo vacío llamado `appdesk.portable`.
- Requiere Microsoft Edge WebView2 Runtime (viene con Windows 11 y Windows 10 actualizado); si falta, AppDesk lo instala.
- El ejecutable no está firmado: al descargarlo, SmartScreen puede pedir confirmación («Más información» → «Ejecutar de todas formas»).

Las versiones anteriores quedan archivadas por versión en `../Versiones anteriores (no recomendadas)/`. Se conservan para poder volver atrás; no instalarlas salvo por esa razón.

<!-- Generado por el flujo de compilación. Código: Induxsoft/windows-e-browser-2 @ d7110bc -->
