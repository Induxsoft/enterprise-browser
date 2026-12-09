# Induxsoft AppDesk para Windows 3.0.19

Un solo archivo, sin instalar nada más. Windows 10 y 11.

| Equipo | Archivo | SHA-256 |
|---|---|---|
| Intel o AMD (la mayoría) | `x64/appdesk.exe` | `e7937fcdd67b8bed4dcd341faf47db678a4219dd1f69b818a3a405fd0e3b64db` |
| ARM (Snapdragon) | `arm64/appdesk.exe` | `25dd6b54738e1ad41d0d9194958b79e0ac7ba9e3c4249d7f816d9b34c39c343b` |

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

<!-- Generado por el flujo de compilación. Código: Induxsoft/windows-e-browser-2 @ 689cf62 -->
