# Sephora Skincare Analysis & Product Clustering

Progetto d'esame volto ad analizzare oltre 1 milione di recensioni della categoria **Skincare** di Sephora USA per superare le distorsioni dei voti grezzi (*Gifted Bias* e *Ceiling Effect*) e raggruppare i prodotti in **4 archetipi** tramite clustering non supervisionato (**K-Means**), applicando i principi della psicologia della percezione (prototipi e legge della similarità della Gestalt).

## Struttura della Repository
* `sephora_notebook.ipynb`: Notebook Python completo con pulizia dati, analisi esplorativa, ingegneria delle 5 metriche, clustering K-Means ($K=4$), test ANOVA e visualizzazioni.
* `requirements.txt`: Elenco delle librerie Python necessarie per eseguire il codice.
* `Presentazione.pptx`: Slide illustrative del progetto e dell'uso critico dell'AI generativa.

## Dataset
A causa dei limiti di dimensione dei file su GitHub, i dataset delle recensioni non sono inclusi direttamente nella repository (ad eccezione del catalogo `product_info.csv`). 
Per rieseguire il codice da zero:
1. Scaricare l'archivio completo da Kaggle: [Sephora Products and Skincare Reviews](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews)
2. Estrarre e posizionare i 6 file CSV (`product_info.csv` e i 5 file `reviews_*.csv`) nella cartella principale accanto al notebook.
