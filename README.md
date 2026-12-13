# QuietClone

Abre **varias copias de la misma app, cada una con su propia sesion**, sin cerrar sesion y sin duplicar el programa. Por ejemplo, dos cuentas de Claude en el mismo PC.

- **Gratis.** El codigo es privado; el programa se distribuye aqui, en *Releases*.
- **Local.** Todo queda en tu equipo y no envia datos. Solo usa internet para buscar actualizaciones, cuando tu lo pides.
- **Windows** (Android mas adelante).
- **No modifica las apps** que clonas, no esconde tu identidad ni evita protecciones: abre cada app con su propia carpeta de datos.

## Version 0.0.18
Solo **Claude Desktop** por ahora. Ahora con **ventana** (menu Inicio > QuietClone) y, si prefieres, tambien por linea de comandos. La conexion para IA (MCP) viene despues.

- Crea, abre, cierra y borra clones desde la ventana; inicia sesion (Google o correo) en cada uno.
- **Accesos directos con nombre e icono propios**: por ejemplo "Claude 2" o "Claude Trabajo", con los colores del icono intercambiados, otro color, o tu propia imagen PNG.
- **Se actualiza desde la propia app**: boton "Buscar actualizaciones" (o `quietclone update --install`). Solo usa internet cuando lo pulsas; descarga el instalador de esta pagina, comprueba su SHA-256 y lo instala. La busqueda automatica al abrir esta apagada por defecto. Quien tenga la 0.0.1 o la 0.0.2 debe instalar la 0.0.18 a mano una vez.
- **Sesiones del Code en el clon**: el boton "Traer sesiones del Code…" (o `quietclone sessions Trabajo`) copia al clon la lista de sesiones de la pestaña Code de la app original, para que un clon con otra cuenta las vea. Es una copia segura en un sentido (no toca el original, no pisa lo mas nuevo, no devuelve lo que borraste en el clon). Las conversaciones, la memoria y las skills ya se comparten porque viven en tu carpeta de usuario. El clon debe estar cerrado y con una cuenta ya iniciada. *Todavia sin confirmar con la app que el clon las muestre.*
- **Mismas sesiones y grupos que la original**: la casilla "Usar las mismas sesiones y grupos que la app original" (o `quietclone share Trabajo` / `unshare`) enlaza las sesiones del Code del clon con las de la app original y copia los grupos, y lo vuelve a comprobar cada vez que abres el clon. Los grupos se copian de la original: un cambio de grupos hecho en el clon se sustituye. Lo propio del clon se aparta y vuelve al desmarcar; borrar un clon nunca toca la original. No abras la misma sesion en las dos a la vez. *Todavia sin confirmar que el clon las muestre en el equipo donde fallaba.*
- **El actualizador ya no rompe los enlaces**: el instalador dejaba a QuietClone (y al Claude que abria) con una proteccion de Windows que impide seguir enlaces de carpeta. Corregido.
- **Menos consumo**: saber si un clon esta abierto ya no lanza PowerShell cada pocos segundos.
- **La ventana se desplaza**: "Borrar clon" y "Abrir carpeta de datos" ya no quedan fuera de la ventana.
- **Borrar un clon manda sus datos a la papelera** de Windows, en vez de borrarlos para siempre.
- **Nombres con comillas tipograficas** (como Ana’s) ya no rompen los accesos directos ni los avisos.
- **Grupos de la barra lateral del Code**: "Traer grupos…" (o `quietclone groups Trabajo`, y automaticamente al compartir sesiones) copia al clon los grupos de la barra lateral (Contabilidad, Quietverso…) y a que grupo pertenece cada sesion, que Claude Desktop guarda por cuenta. Conserva el resto de ajustes del clon y guarda una copia de su archivo de ajustes. El clon debe estar cerrado. *Todavia sin confirmar con la app que el clon los muestre.*
- **Enlace de carpeta mas robusto**: compartir sesiones crea el enlace con `mklink /J` (sin administrador) y, si falla, con PowerShell; si algo falla, las sesiones propias del clon vuelven a su sitio y el error se muestra con su texto real.
- **Inicio de sesion del clon sin colarse en el original**: al pulsar "Iniciar sesion…", QuietClone vigila de forma nativa (cada ~10 ms, sin PowerShell) el proceso que Windows lanza con el enlace de retorno `claude://…` y se lo entrega al clon. Antes la vigilancia tardaba ~100 ms y, con la app original abierta, el enlace podia llegar a ella. *Todavia sin confirmar en el equipo donde fallaba.*
- **Errores legibles**: los fallos de PowerShell se muestran con su mensaje real y su codigo de salida (antes salia el XML interno), y cada error indica que accion fallo.
- **Enlace de carpeta validado por su resultado**: compartir sesiones da el enlace por bueno si existe y apunta al destino, aunque `mklink` informe de un error (en algun equipo creaba el enlace y devolvia un codigo de fallo). `cmd` se ejecuta con `/D` para ignorar el AutoRun del usuario y el plan B de PowerShell usa los parametros correctos.
- **Enlace comprobado sin atravesarlo**: en algunos equipos Windows no deja a un programa entrar por un enlace de carpeta recien creado ("untrusted mount point"); QuietClone ahora lee a donde apunta el enlace sin entrar por el y ya no borra un enlace valido que no puede comprobar.
- **Abre en mas equipos**: la ventana busca la tarjeta de video solo con DirectX 12 y corre en un proceso vigilado; si el driver grafico se cae (por ejemplo el OpenGL de algunas Radeon), prueba con el render por software de Windows y luego con OpenGL, y recuerda el modo que funciono. Si nada funciona, muestra el motivo y lo guarda en `%LOCALAPPDATA%\QuietClone\gui.log`. Puedes forzar un modo con `QUIETCLONE_RENDER=gpu`, `warp` o `glow`.
- Se maneja con teclado y expone sus controles a los lectores de pantalla (comprobado con la API de accesibilidad de Windows; falta probarlo con un lector real).

Descarga `QuietClone-0.0.18-setup.exe` (instala solo para tu usuario, sin administrador) o el ZIP portable. Comprueba el SHA-256 en `SHA256SUMS.txt`. El instalador **no esta firmado**, asi que Windows SmartScreen puede avisarte.

```powershell
quietclone apps                    # apps compatibles instaladas
quietclone create claude Trabajo   # crea un clon
quietclone login Trabajo           # abre el clon e inicia sesion (Google o correo)
quietclone open Trabajo            # abrirlo cuando quieras
quietclone close Trabajo           # cerrar solo ese clon
quietclone list                    # tus clones
quietclone shortcut Trabajo --name "Claude Trabajo"   # acceso directo en el escritorio
quietclone share Trabajo           # el clon trabaja en vivo sobre las sesiones de la original
quietclone unshare Trabajo         # vuelve a sus sesiones propias
quietclone groups Trabajo          # trae al clon los grupos de la barra lateral del Code
quietclone sessions Trabajo        # trae al clon las sesiones del Code del original
quietclone update --install        # busca una version nueva y la instala
quietclone delete Trabajo --yes    # borra el clon (a la papelera)
```

Un clon empieza vacio: no trae las carpetas ni las sesiones de Claude Code de tu otro equipo ni de la app original, porque esas viven en cada equipo y en cada carpeta de datos. Lo que se guarda en tu cuenta en la nube si aparece al iniciar sesion.

## Aviso
Cada persona es responsable de cumplir los terminos de cada app que clona. QuietClone no esta afiliada a las apps que abre. Ver `LICENSE.txt` y los avisos de terceros incluidos en el instalador.
