# Kmila — Scoop bucket

[Kmila](https://kmila.com.mx) lets you write, simulate and debug VHDL without an FPGA. This bucket installs `kmila`, its
terminal head (simulate, check and synthesize designs, or open the full-screen terminal UI), on Windows (x64 and arm64):

```powershell
scoop bucket add kmila9s https://github.com/Kmila9s/scoop-bucket
scoop install kmila9s/kmila
kmila --version
```

The manifest is written by Kmila's release pipeline from each [release](https://github.com/Kmila9s/Kmila/releases), with
the checksums of the GPG-signed `SHA256SUMS` (key `B0CE C9ED DD9E 4533 BE6C 8084 ACF8 8C8D A047 CCA6`), after installing it
on Windows. Please do not edit it by hand: report problems in [Kmila9s/Kmila](https://github.com/Kmila9s/Kmila/issues).

---

**Español.** Este bucket instala `kmila`, la cabeza de terminal de Kmila (simular, revisar y sintetizar diseños VHDL, o abrir
la interfaz de terminal), en Windows: `scoop bucket add kmila9s https://github.com/Kmila9s/scoop-bucket` y
`scoop install kmila9s/kmila`. El manifiesto lo escribe el pipeline de publicación de Kmila con cada release, con las sumas
del `SHA256SUMS` firmado con GPG y después de instalarlo en Windows; no lo edites a mano.
