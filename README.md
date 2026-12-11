# FX-Kit · Download e documentazione

Scarica il bundle per il tuo sistema dalla [release FX-Kit 1.0.63](https://github.com/somotechsrl/FX-Kit-downloads/releases/tag/v1.0.63).

| Sistema | Bundle |
| --- | --- |
| Windows 11 x64 | `fx-kit-bundle_1.0.63_windows11-x64.msi` |
| Linux AMD64 | `fx-kit-bundle_1.0.63_amd64.deb` |
| Raspberry Pi OS ARM64 | `fx-kit-bundle_1.0.63_arm64.deb` |
| NanoPi NEO H3 con Debian 13 ARMHF | `fx-kit-bundle_1.0.63_armhf.deb` |

Ogni bundle ha un file `.sha256` nella release. Installa l’MSI su Windows e apri **FX-Kit per Windows 11** dal menu Start. Su Debian o Ubuntu, installa il bundle dalla cartella in cui l’hai scaricato.

```bash
sha256sum -c fx-kit-bundle_1.0.63_amd64.deb.sha256
sudo apt install ./fx-kit-bundle_1.0.63_amd64.deb
```

## Documentazione

- [Guida visuale](https://somotechsrl.github.io/FX-Kit-downloads/guida/)
- [Manuale di FX-Kit](docs/manuali/manuale-fx-kit.pdf)
- [Plug-in audio su Windows 11](docs/manuali/plug-in-windows.html)
- [Schema audio JACK, QjackCtl e Ardour](docs/manuali/Schema-JACK-QjackCtl-Ardour.pdf)
- [Release precedenti](https://github.com/somotechsrl/FX-Kit-downloads/releases)
