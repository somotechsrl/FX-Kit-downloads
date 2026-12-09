# FX-Kit · Download e documentazione

![FX-Kit 1.0.18 con barra Chocolate a gruppi A B C D](docs/guida/immagini/panoramica.jpg)

## Installazione su Linux AMD64

Scarica il bundle `fx-kit-bundle_1.0.18_amd64.deb` dalla [release v1.0.18](https://github.com/somotechsrl/FX-Kit-downloads/releases/tag/v1.0.18).
Include il motore, la GUI desktop e il lanciatore Web. Dalla cartella del download esegui il comando seguente.

```bash
sha256sum -c SHA256SUMS
sudo apt install ./fx-kit-bundle_1.0.18_amd64.deb
```

Per altre versioni consulta le [release di FX-Kit](https://github.com/somotechsrl/FX-Kit-downloads/releases) e usa il nome del bundle scaricato.

## Novità della versione 1.0.18

- Sei tracce indipendenti, con Importa ed Esporta nel Master Loop Control.
- Controlli effetti in tempo reale e accesso esclusivo all’editor Zoom.
- Pan dei loop con centro magnetico e inversione L/R per ogni uscita stereo.
- Manuale PDF e undici slide della guida visuale aggiornati.

L’archivio esporta la scena già salvata: audio e sessioni dei loop, batteria ed effetti PRE supportati. Routings, livelli del mixer e rack POST FX sono esclusi.

## Documentazione

- [Guida visuale](https://somotechsrl.github.io/FX-Kit-downloads/guida/)
- [Manuale di FX-Kit](docs/manuali/manuale-fx-kit.pdf)
- [Schema audio JACK, QjackCtl e Ardour](docs/manuali/Schema-JACK-QjackCtl-Ardour.pdf)
