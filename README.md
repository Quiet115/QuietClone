# QuietClone

*[Español más abajo](#español)*

Open **several copies of the same app, each with its own account and data**, without signing out and without duplicating the program. For example, two Claude accounts or two browser profiles side by side.

- **Free.** The code is private; the program is distributed here, under *Releases*.
- **Local.** Everything stays on your PC. It only uses the internet to check for updates, when you ask.
- **Windows** (Android later).
- **It doesn't modify the apps** you clone, hide your identity or bypass any protection: it opens each app with its own data folder.

## Version 0.0.21
- **Manage your clones from your AI (MCP):** `quietclone mcp` is a local server that lists, creates, opens, closes and switches clones. It can't delete them and its answers carry no file paths. It can close them (after about 6 s by force, so unsaved work in them can be lost). In Claude Code: `claude mcp add quietclone -- quietclone mcp` (needs the installer's PATH option, on by default; otherwise give the full path to `quietclone.exe`).
- **Keep a version:** in apps that keep several versions on the PC, a clone can stay on an older one (Settings, Updates; tried with a simulated app only).
- Fixed: creating or changing clones from two places at once could drop clones from the list.
- **Any app built on Chromium, Electron or Firefox**, not just Claude: QuietClone recognises the technology, so there is no per-app list. Tried here: Claude, Brave, Firefox, ChatGPT, Kimi, Zotero and TETR.IO. Apps built otherwise (Office, Adobe, most games, Spotify, Steam) can't be cloned this way. Some ignore the separate folder (Discord does): QuietClone checks on first open and tells you.
- **English and Spanish**, following Windows or chosen in Settings.
- **Settings** in tabs with a search box: six colour palettes, follow Windows light/dark, updates, features and bug reports. Export or import your preferences, or delete all QuietClone data.
- A notice when there is a new version (you can turn it off).
- Switch to another clone of the same app in one click, and see how much space each clone uses (`quietclone switch`, `quietclone status`).
- Fixed: the clone of an app that updates itself no longer says the app is not installed.
- Create, open, close and delete clones; shortcuts with their own name and icon.
- Claude only: sign-in help, and sharing the Code sessions and sidebar groups with the original app (*not yet confirmed on a second PC*).

Download `QuietClone-0.0.21-setup.exe` (installs for your user only, no administrator) or the portable ZIP. Check the SHA-256 in `SHA256SUMS.txt`. The installer is **not signed**, so Windows SmartScreen may warn you. Versions 0.0.1 and 0.0.2 must be updated by hand once.

```powershell
quietclone apps                  # apps on this PC that can be cloned
quietclone create brave Work     # creates a clone
quietclone open Work
quietclone close Work
quietclone switch Work          # closes the other clones of that app and opens this one
quietclone status               # open or closed, and size
quietclone list
quietclone delete Work --yes     # to the Recycle Bin
quietclone mcp                  # local MCP server for your AI (it can't delete)
```

Each person is responsible for following the terms of every app they clone. QuietClone is not affiliated with the apps it opens. See `LICENSE.txt` and the third-party notices in the installer.

---

## Español

Abre **varias copias de la misma app, cada una con su propia cuenta y datos**, sin cerrar sesión y sin duplicar el programa. Por ejemplo, dos cuentas de Claude o dos perfiles de navegador a la vez.

- **Gratis.** El código es privado; el programa se distribuye aquí, en *Releases*.
- **Local.** Todo queda en tu equipo. Solo usa internet para buscar actualizaciones, cuando tú lo pides.
- **Windows** (Android más adelante).
- **No modifica las apps** que clonas, no esconde tu identidad ni evita protecciones: abre cada app con su propia carpeta de datos.

### Versión 0.0.21
- **Gestiona tus clones desde tu IA (MCP):** `quietclone mcp` es un servidor local que lista, crea, abre, cierra y cambia clones. No puede borrarlos y sus respuestas no llevan rutas. Sí puede cerrarlos (a los 6 s, a la fuerza: puede perderse lo que no se haya guardado). En Claude Code: `claude mcp add quietclone -- quietclone mcp` (requiere la opción del PATH del instalador, marcada de serie; si no, pon la ruta completa de `quietclone.exe`).
- **Conservar una versión:** en las apps que guardan varias versiones en el equipo, un clon puede quedarse en una anterior (Ajustes, Actualizaciones; probado solo con una app simulada).
- Arreglado: crear o cambiar clones desde dos sitios a la vez podía quitar clones de la lista.
- **Cualquier app hecha sobre Chromium, Electron o Firefox**, no solo Claude: QuietClone reconoce la tecnología, sin lista app por app. Probado aquí: Claude, Brave, Firefox, ChatGPT, Kimi, Zotero y TETR.IO. Las hechas de otra forma (Office, Adobe, la mayoría de juegos, Spotify, Steam) no se pueden clonar así. Algunas ignoran la carpeta aparte (Discord): QuietClone lo comprueba al abrir por primera vez y lo avisa.
- **Español e inglés**, según Windows o a elección en Ajustes.
- **Ajustes** en pestañas con buscador: seis paletas, seguir el modo de Windows, actualizaciones, funciones y reporte de errores. Exporta o importa tus preferencias, o borra todos los datos de QuietClone.
- Aviso cuando hay una versión nueva (se puede desactivar).
- Cambia a otro clon de la misma app con un clic y mira cuánto ocupa cada uno (`quietclone switch`, `quietclone status`).
- Arreglado: el clon de una app que se actualiza sola ya no dice que la app no está instalada.
- Crear, abrir, cerrar y borrar clones; accesos directos con nombre e icono propios.
- Solo para Claude: ayuda con el inicio de sesión y compartir las sesiones del Code y los grupos con la app original (*aún sin confirmar en un segundo equipo*).

Descarga `QuietClone-0.0.21-setup.exe` (instala solo para tu usuario, sin administrador) o el ZIP portable. Comprueba el SHA-256 en `SHA256SUMS.txt`. El instalador **no está firmado**, así que Windows SmartScreen puede avisarte.

Cada persona es responsable de cumplir los términos de cada app que clona. QuietClone no está afiliada a las apps que abre.
