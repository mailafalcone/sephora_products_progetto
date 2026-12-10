# Analisi del Mercato Sephora Skincare e Segmentazione con K-Means

## Panoramica del progetto
Questo progetto analizza il mercato **Sephora Skincare** combinando i dati del catalogo prodotti e le recensioni sui prodotti skincare degli utenti per capire come si posizionano i cosmetici tra **prezzo**, **popolarità** (`loves_count`) e **soddisfazione reale**.

## Struttura della repository
- `Notebook_Sephora.ipynb` — Notebook principale contenente l'intera pipeline di elaborazione, modellazione, visualizzazione e confronto, con spiegazioni e commenti
- `images/` — Cartella contenente i grafici esportati in formato `.png` dal notebook
- `README.md` — Documentazione del progetto e istruzioni per il recupero dei dati

*(Nota: i file del dataset non sono presenti nella repository a causa delle loro dimensioni).*

## Come scaricare e preparare il dataset
I file del dataset non sono caricati su GitHub perché superano le dimensioni per il caricamento. Per eseguire il notebook in locale:

1. Scarica il dataset **Sephora Products and Skincare Reviews** da **Kaggle**, al seguente link: https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews
2. Crea una cartella chiamata `data/` nella stessa directory in cui si trova `Notebook_Sephora.ipynb`
3. Inserisci all'interno di `data/` i seguenti file:
   - `product_info.csv`
   - `reviews_0-250.csv`
   - `reviews_250-500.csv`
   - `reviews_500-750.csv`
   - `reviews_750-1250.csv`
   - `reviews_1250-end.csv`


## Esecuzione del notebook
1. Assicurati di avere installate in Python le librerie principali (`numpy`, `pandas`, `matplotlib`, `scikit-learn`, `scipy`).
2. Apri `Notebook_Sephora.ipynb` in Jupyter Notebook, JupyterLab o VS Code[cite: 10].
3. Esegui le celle in ordine dall'inizio alla fine per riprodurre tabelle, analisi e grafici.

