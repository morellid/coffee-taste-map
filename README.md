# Atlante del caffè in grani

Mappa esplorativa statica dei profili sensoriali, con Volluto come riferimento.

Apri `index.html` direttamente nel browser, oppure visita la pagina GitHub Pages del repository. Nessuna dipendenza o servizio remoto è necessario per usare la mappa. I collegamenti esterni si aprono solo su richiesta.

## Dati e metodo

La selezione è una ricognizione ragionata del mercato italiano al 12 dicembre 2026, non un catalogo completo né un test d'assaggio. Include varianti in grani con una scheda del produttore o torrefattore; non include macinato, capsule, confezioni multiple dello stesso caffè come punti distinti e lotti senza descrizione sufficiente. Volluto è l'unica eccezione: una capsula usata come riferimento, non un'opzione d'acquisto in grani.

### Mappa sensoriale e PCA

La vista **Assi originali** mantiene le stime editoriali da 1 a 5 per acidità fruttata, tostatura e amaro, corpo. La vista **PCA**, inizialmente attiva, combina le tre stime con la dolcezza (bassa, media, alta) e otto famiglie aromatiche. I primi tre valori sono riscalati linearmente tra 0 e 1, il quarto vale 0, 0,5 o 1. Le famiglie valgono 1 se documentate e 0 se non citate. Uno zero non dimostra l’assenza di un aroma.

`evidence` collega ciascun ID alle famiglie aromatiche, alle fonti aggiuntive e alle eventuali codifiche dei commenti. I testi riassumono singole esperienze pubbliche, anche tradotte e riferite a formati diversi dello stesso prodotto. Le recensioni non sono un campione rappresentativo. I voti aggregati, il prezzo, le prove redazionali e le preferenze non sono variabili sensoriali. Con le recensioni abilitate, per ogni voce esplicita di `votes` la stima di partenza pesa il 75% e l’interpretazione editoriale del commento il 25%, dopo la stessa normalizzazione. Il peso è una scelta esplorativa. L’interruttore consente di ripetere il confronto senza questa correzione.

`principal` centra le 12 colonne sui 27 profili, calcola la covarianza campionaria senza standardizzare ulteriormente e la diagonalizza con il metodo di Jacobi. Il grafico usa le prime due o tre proiezioni con la stessa scala grafica per i tre assi. Le frecce indicano i coefficienti più negativo e più positivo di ogni asse. La pagina riporta coefficienti, quote di varianza e valori per profilo. I filtri non cambiano la base. Il catalogo è ordinato per distanza euclidea sulle tre coordinate correnti, anche quando il grafico ne mostra due. Nessuno spostamento casuale separa i punti sovrapposti. La prossimità suggerisce confronti, con i limiti delle descrizioni commerciali e delle differenze di estrazione.

I prezzi mostrati sono *prezzi di riferimento*, con fonte, confezione e data. Salvo indicazione esplicita, sono prezzi del sito del produttore, non prezzi Amazon. Alcune schede riportano anche una rilevazione Amazon.it precedente e datata, distinta dal prezzo principale. Sono esclusi spedizione, coupon e abbonamenti; disponibilità e prezzo Amazon vanno ricontrollati. I link Amazon diretti compaiono solo quando un ASIN del formato pertinente è stato corroborato; gli altri aprono una ricerca Amazon.it precompilata, senza assumere che l'articolo sia disponibile.

Le fonti specifiche sono linkate da ogni scheda. Nessun link affiliato o codice di tracciamento.
