# PlexSuite — releases

Ejecutables publicados de PlexSuite, el vigilante ligero para servidores Plex en Windows.

Instalación o actualización (PowerShell como administrador):

```powershell
irm https://github.com/rboluda/PlexSuite-releases/releases/latest/download/install.ps1 | iex
```

Cada release incluye:

- `plexsuite-windows-amd64.exe`: el programa.
- `plexsuite-windows-amd64.exe.sig`: firma Ed25519 que PlexSuite comprueba antes de actualizarse.
- `SHA256SUMS`: sumas de comprobación.
- `install.ps1`: el instalador.

Las versiones con guion (por ejemplo `v0.2.0-beta.1`) son betas y solo las instalan quienes eligen el canal beta.
