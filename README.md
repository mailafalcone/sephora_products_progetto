# SEPHORA SKINCARE ANALYSIS & PRODUCT CLUSTERING
## IL PROGETTO

L'idea di questa analisi nasce da un'esperienza quotidiana che accomuna molti consumatori: trovarsi davanti a migliaia di prodotti skincare tra scaffali fisici e store online come Sephora, bombardati da trend virali sui social, prezzi che spaziano da 10 a oltre 200 dollari e valutazioni che sembrano quasi tutte ottime. 
Partendo da un interesse reale per il mondo beauty e dalla curiosità di capire cosa si nasconda dietro le dinamiche dell'e-commerce, ci siamo posti una domanda concreta: **come possiamo andare oltre l'apparenza dei voti gonfiati dal marketing e capire se spendere di più garantisca davvero una soddisfazione maggiore?**   Abbiamo scelto di unire questo tema vicino alla nostra esperienza personale agli strumenti di analisi dati e ai modelli della percezione umana affrontati a lezione. 
L'obiettivo è ripulire oltre un milione di recensioni reali dalle distorsioni promozionali (*Gifted Bias*) e utilizzare il clustering non supervisionato (*K-Means*) per replicare il modo in cui la mente umana semplifica ambienti saturi di scelte, raggruppando migliaia di cosmetici in 4 archetipi immediati e visivamente leggibili grazie ai principi della Gestalt.   

## STRUTTURA DELLA REPOSITORY
* `sephora_notebook.ipynb`: notebook Python completo con pulizia dati, analisi esplorativa, ingegneria delle 5 metriche, clustering K-Means ($K=4$), test ANOVA e visualizzazioni.
* `product_info.csv`: file del catalogo generale Sephora già incluso nella repository.
* `requirements.txt`: elenco delle librerie Python necessarie per eseguire il codice.
* `presentazione.pptx`: slide illustrative del progetto e dell'uso critico dell'AI generativa.

## IL DATASET
A causa dei limiti di dimensione dei file su GitHub, i dataset delle recensioni non sono inclusi direttamente nella repository (ad eccezione del catalogo `product_info.csv`). 
Per rieseguire il codice da zero:
1. Scaricare l'archivio completo da Kaggle: [Sephora Products and Skincare Reviews](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews)
2. Estrarre e posizionare i 6 file CSV (`product_info.csv` e i 5 file `reviews_*.csv`) nella cartella principale accanto al notebook.
