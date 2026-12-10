# Analisi del Mercato Sephora Skincare e Segmentazione con K-Means

## Panoramica e Obiettivo del Progetto
L'obiettivo di questo progetto è **capire come è realmente costituito il mercato Sephora Skincare** al di là delle etichette di prezzo e della popolarità apparente, trasformando i dati del catalogo e delle recensioni in **informazioni utili e chiare**.

In un settore con migliaia di prodotti e fasce di prezzo molto distanti, guardare solo il costo o la media delle stelle può essere fuorviante. Per questo motivo applichiamo il **clustering K-Means ($K = 4$)** su cinque dimensioni chiave (prezzo relativo alla categoria, gradimento reale senza recensioni omaggio, tasso di raccomandazione, polarizzazione dei giudizi e popolarità), suddividendo il mercato in **4 gruppi naturali (archetipi)**: *Cult / Best-Seller*, *Gemme di Nicchia*, *Prodotti Polarizzanti* e *Ultra-Luxury*.

### A cosa servono i risultati dell'analisi
* **Per il consumatore (acquisti più consapevoli):** permette di capire se spendere di più garantisce davvero un risultato migliore a parità di funzione, riconoscere i prodotti che dividono molto gli utenti, non farsi ingannare dalle recensioni sponsorizzate (*Gifted Bias*) e distinguere i prodotti realmente apprezzati dalle semplici **Trappole dell'Hype**.
* **Per l'analisi di mercato e i brand (posizionamento):** offre una panoramica di come i marchi competono all'interno delle singole sottocategorie (ad esempio confrontando filosofie opposte come *The Ordinary* e *La Mer*) e mette in evidenza le **Gemme Nascoste** — prodotti con altissima soddisfazione ma ancora poca visibilità.

## Struttura della repository
- `Notebook_Sephora.ipynb` — Notebook principale contenente l'intera pipeline di elaborazione, modellazione, visualizzazione e confronto, con spiegazioni e commenti
- `images/` — Cartella contenente i grafici esportati in formato `.png` dal notebook
- `README.md` — Documentazione del progetto e istruzioni per il recupero dei dati

## Come scaricare e preparare il dataset
I file del dataset non sono caricati su GitHub perché superano le dimensioni consentite. Per eseguire il notebook in locale:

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
2. Apri `Notebook_Sephora.ipynb` in VS Code
3. Esegui le celle in ordine dall'inizio alla fine per riprodurre tabelle, analisi e grafici.

