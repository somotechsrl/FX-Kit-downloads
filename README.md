# FX-Kit · Download e documentazione

![FX-Kit con barra Chocolate a gruppi A B C D](docs/guida/immagini/panoramica.jpg)

## Installazione su Linux AMD64

Scarica il bundle `fx-kit-bundle_1.0.22_amd64.deb` dalla [release v1.0.22](https://github.com/somotechsrl/FX-Kit-downloads/releases/tag/v1.0.22).
Include il motore, la GUI desktop e il lanciatore Web. Dalla cartella del download esegui il comando seguente.

```bash
sha256sum -c SHA256SUMS
sudo apt install ./fx-kit-bundle_1.0.22_amd64.deb
```

Per altre versioni consulta le [release di FX-Kit](https://github.com/somotechsrl/FX-Kit-downloads/releases) e usa il nome del bundle scaricato.

## Novità della versione 1.0.22

- Parametri raccolti in riquadri della stessa dimensione, con manopole del popup più compatte.
- Menu a tendina e campi numerici allineati nei popup, anche con etichette su più righe.
- Barra Chocolate sempre visibile e separata dall’area scorrevole.
- Manopole audio più grandi e uniformi, con il solo indicatore C/L/R centrato nel Pan.
- Griglia dei sei loop adattata alla larghezza della finestra.
- Verifiche desktop e mobile da 320 a 1500 px, test audio JACK isolati e self-test del pacchetto installato.

L’archivio esporta la scena già salvata: audio e sessioni dei loop, batteria ed effetti PRE supportati. Routings, livelli del mixer e rack POST FX sono esclusi.

## Documentazione

- [Guida visuale](https://somotechsrl.github.io/FX-Kit-downloads/guida/)
- [Manuale di FX-Kit](docs/manuali/manuale-fx-kit.pdf)
- [Schema audio JACK, QjackCtl e Ardour](docs/manuali/Schema-JACK-QjackCtl-Ardour.pdf)
