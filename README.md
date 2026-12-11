# QuietClone

Abre **varias copias de la misma app, cada una con su propia sesion**, sin cerrar sesion y sin duplicar el programa. Por ejemplo, dos cuentas de Claude en el mismo PC.

- **Gratis.** El codigo es privado; el programa se distribuye aqui, en *Releases*.
- **Local.** Todo queda en tu equipo. No usa internet ni envia datos.
- **Windows** (Android mas adelante).
- **No modifica las apps** que clonas, no esconde tu identidad ni evita protecciones: abre cada app con su propia carpeta de datos.

## Version 0.0.1 (primera prueba)
Solo **Claude Desktop**, solo **linea de comandos**. La interfaz grafica y la conexion para IA (MCP) vienen despues.

Descarga `QuietClone-0.0.1-setup.exe` (instala solo para tu usuario, sin administrador) o el ZIP portable. Comprueba el SHA-256 en `SHA256SUMS.txt`. El instalador **no esta firmado**, asi que Windows SmartScreen puede avisarte.

```powershell
quietclone apps                    # apps compatibles instaladas
quietclone create claude Trabajo   # crea un clon
quietclone login Trabajo           # abre el clon e inicia sesion (Google o correo)
quietclone open Trabajo            # abrirlo cuando quieras
quietclone close Trabajo           # cerrar solo ese clon
quietclone list                    # tus clones
quietclone delete Trabajo --yes    # borra el clon y su sesion
```

## Aviso
Cada persona es responsable de cumplir los terminos de cada app que clona. QuietClone no esta afiliada a las apps que abre. Ver `LICENSE.txt` y los avisos de terceros incluidos en el instalador.
