# PlexSuite — releases

Ejecutables publicados de PlexSuite, el vigilante ligero para servidores Plex en Windows.

## Instalar o actualizar

Descarga **[PlexSuite-Setup.exe](https://github.com/rboluda/PlexSuite-releases/releases/latest/download/PlexSuite-Setup.exe)** en el servidor y ábrelo. Si Windows muestra «Windows protegió su PC», pulsa **Más información** › **Ejecutar de todas formas**.

Una vez instalado, PlexSuite avisa cuando hay versiones nuevas y puede actualizarse solo.

## Contenido de cada release

- `PlexSuite-Setup.exe`: el instalador gráfico.
- `plexsuite-windows-amd64.exe`: el programa, que es lo que descarga la actualización automática.
- `plexsuite-windows-amd64.exe.sig`: firma Ed25519 que PlexSuite comprueba antes de actualizarse.
- `SHA256SUMS`: sumas de comprobación.
- `install.ps1`: instalador por línea de comandos, como alternativa.

Las versiones con guion (por ejemplo `v0.2.0-beta.1`) son betas y solo las instalan quienes eligen el canal beta.
