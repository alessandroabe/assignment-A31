# A31 - Descrittori discriminanti dei compartimenti

Gruppo FPA: Alessandro Abeille, Christian Fontana, Pellegrino Piccolo

## Obiettivo
Quali segnali distinguono meglio le localizzazioni batteriche più comuni?
Ogni descrittore è valutato da solo con lo stesso classificatore e gli stessi fold, poi confrontato con il modello che li usa tutti.

## Risultato
Il descrittore migliore è `alm1` (balanced accuracy 0,813). Il modello completo raggiunge 0,940, la baseline 0,333.

## Dati
Dataset Ecoli (UCI), classi cp, im e pp. Dettagli in `data/README.md`.

## Esecuzione
In Google Colab: aprire `notebooks/analisi_A31.ipynb` e scegliere Runtime > Esegui tutto.

In locale, con Python 3.12:

    pip install -r requirements.txt jupyter
    jupyter nbconvert --to notebook --execute --inplace notebooks/analisi_A31.ipynb

Il seed è fissato a 42.

## Contenuto
- `notebooks/`: analisi
- `results/`: tabelle e figure
- `report.pdf`: relazione scientifica
