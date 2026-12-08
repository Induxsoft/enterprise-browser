# Induxsoft AppDesk para Windows 3.0.4

Un solo archivo, sin instalar nada más. Windows 10 y 11.

| Equipo | Archivo | SHA-256 |
|---|---|---|
| Intel o AMD (la mayoría) | `x64/appdesk.exe` | `3caf78e09f81401892d6066f4bdeadff318290e0c3b66400988b95a158a044d9` |
| ARM (Snapdragon) | `arm64/appdesk.exe` | `80875485dc040aa73b17918e671bff3ee9ed56621178a5498a36fc0314c6d28c` |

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

<!-- Generado por el flujo de compilación. Código: Induxsoft/windows-e-browser-2 @ 7947321 -->
