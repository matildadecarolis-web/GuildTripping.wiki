## 6. Dichiarazione dettagliata sull'uso dell'IA

Durante lo sviluppo di GuildTripping ho utilizzato **Claude (Anthropic)**. L'ho usato soprattutto come tutor e revisore: per discutere le scelte di progetto, farmi spiegare concetti, controllare il codice che scrivevo e, in alcune parti, generare codice che poi ho riletto, provato e adattato. Di seguito il dettaglio, diviso per attività.

### Progettazione e modellazione

* discussione della mappa delle classi e della suddivisione delle responsabilità;
* revisione delle dipendenze tra pacchetti: per esempio è stata individuata una dipendenza circolare tra `gilda` ed `eventofinale`, risolta spostando le classi del calcolo dell'esito nel pacchetto `partita`;
* supporto nella comprensione di concetti Java, JavaFX e Gradle.

### Revisione del codice

La maggior parte del codice l'ho scritta io e l'ho poi sottoposto a revisione. L'IA ha segnalato errori, soprattutto di distrazione che poi ho corretto, per esempio:

* metodi getter che restituivano il valore sbagliato;
* controlli sui parametri mancanti o nell'ordine sbagliato;
* un errore di probabilità nel gestore degli imprevisti (un `+1` di troppo) e l'effetto dell'imprevisto non applicato.

Ha inoltre controllato il rispetto dei principi SOLID e del clean code, segnalando per esempio javadoc modificati in modo sbagliato e non più corrispondenti al codice.

Le sezioni in cui ho avuto più bisogno di supporto sono la View e la Persistence, perché usavano strumenti nuovi per me:
* chiarimenti per capire JavaFX, i fogli di stile CSS e Gson;
* per alcuni metodi, una prima versione (per esempio StoricoJson.salva) che ho riletto, compreso e adattato al resto del progetto.

### Bilanciamento e verifica

L’IA ha scritto ed eseguito dei programmi di simulazione, non inclusi nel progetto, che giocano migliaia di partite con strategie diverse. Li ho usati:

* per **scegliere i valori** del gioco, per esempio la difficoltà dell'evento finale;
* per **verificare le regole**, per esempio che oro, energia e salute non diventassero mai negativi.

### Strumenti e configurazione

* risoluzione di errori di configurazione di Gradle e JavaFX;
* consigli sull'uso di Git.

### Documentazione

Suggerimenti e controllo della coerenza dei contenuti.

---