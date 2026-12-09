# FX-Kit · Download e documentazione

![FX-Kit con barra Chocolate a gruppi A B C D](docs/guida/immagini/panoramica.jpg)

## Installazione su Linux AMD64

Scarica il bundle `fx-kit-bundle_1.0.25_amd64.deb` dalla [release v1.0.25](https://github.com/somotechsrl/FX-Kit-downloads/releases/tag/v1.0.25).
Include il motore, la GUI desktop e il lanciatore Web. Dalla cartella del download esegui il comando seguente.

```bash
sha256sum -c SHA256SUMS
sudo apt install ./fx-kit-bundle_1.0.25_amd64.deb
```

Per altre versioni consulta le [release di FX-Kit](https://github.com/somotechsrl/FX-Kit-downloads/releases) e usa il nome del bundle scaricato.

## Novità della versione 1.0.25

- Piccola icona decorativa nei parametri con sola tendina; riquadri uniformi e controlli allineati.
- Cartelle esterne configurabili localmente in `~/.config/fx-kit/shared-folders.conf`, senza percorsi specifici del PC nel pacchetto.
- Script con revisioni fissate e test isolato per ricostruire NAM 0.2.3 con GUI e verificare il ripristino dei modelli in Carla.
- NAM resta un plugin locale dell'host, escluso dal `.deb`; la configurazione delle cartelle resta personale.
- Conservate la barra Chocolate fissa e le manopole audio con indicatore C/L/R centrato.
- Verifiche desktop/mobile da 320 a 1500 px e self-test del pacchetto installato.

L’archivio esporta la scena già salvata: audio e sessioni dei loop, batteria ed effetti PRE supportati. Routings, livelli del mixer e rack POST FX sono esclusi.

## Documentazione

- [Guida visuale](https://somotechsrl.github.io/FX-Kit-downloads/guida/)
- [Manuale di FX-Kit](docs/manuali/manuale-fx-kit.pdf)
- [Schema audio JACK, QjackCtl e Ardour](docs/manuali/Schema-JACK-QjackCtl-Ardour.pdf)
