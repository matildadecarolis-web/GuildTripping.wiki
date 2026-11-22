## 1. Regole del gioco

### La gilda e gli eroi

La partita inizia con la scelta del nome della gilda. La gilda parte con **50 monete d'oro** e tre eroi, uno per classe. Ogni eroe ha tre valori:

* **Forza**: cresce con l'addestramento e decide l'esito dell'evento finale;
* **Energia** (massimo 100): si consuma con l'addestramento;
* **Salute** (massimo 100): si consuma con le missioni.

Energia e salute partono al massimo. La forza iniziale e il modo in cui cresce dipendono dalla **classe**:

| Eroe | Classe | Forza iniziale | Forza guadagnata con un addestramento |
|---|---|---|---|
| Rebecca | Guerriera | 12 | sempre +3 |
| Robin | Ladra | 9 | +4, con 1 in meno ogni 10 punti di forza (minimo +1) |
| Merlino | Mago | 6 | +2, con 1 in più ogni 10 punti di forza |

La guerriera è affidabile, la ladra cresce in fretta all'inizio e poi rallenta, il mago parte debole ma diventa il più forte se viene allenato con costanza.

### Il turno

La partita dura **15 turni**. In ogni turno il giocatore ha **5 azioni**: ogni azione consiste nel far svolgere un'attività a un eroe disponibile. Lo stesso eroe può svolgere più attività nello stesso turno. Il turno termina quando il giocatore preme "Termina turno", anche se ha ancora azioni.

### Le attività

| Attività | Effetto | Costo | Condizione |
|---|---|---|---|
| **Addestramento** | la forza cresce secondo la classe | 25 energia e 10 oro | energia e oro sufficienti |
| **Missione** | la gilda guadagna 25 oro | 20 salute | salute sufficiente |
| **Infermeria** | la salute torna al massimo | 15 oro | oro sufficiente |
| **Giorno libero** | l'energia torna al massimo | 10 oro | oro sufficiente |

Se un'attività non è permessa, il gioco mostra il motivo e l'azione non viene consumata.

### Eroi stremati e recupero forzato

Se l'energia o la salute di un eroe arriva a **zero**, l'eroe non può più agire fino alla fine del turno.
All'inizio del turno successivo scatta il **recupero forzato**: la statistica a zero torna al massimo (giorno libero per l'energia, infermeria per la salute) e la gilda paga il relativo costo. Se l'oro non basta, la gilda paga quello che ha e l'oro scende a zero, senza mai diventare negativo. Per tutto quel turno l'eroe è **in recupero** e non può svolgere attività.

### Gli imprevisti

All'inizio di ogni turno, dal secondo in poi, c'è il **35%** di probabilità che capiti un imprevisto, scelto a caso tra quattro con la stessa probabilità:

| Imprevisto | Effetto |
|---|---|
| Attacco dei banditi | la gilda perde 20 oro (se ne ha meno, perde tutto quello che ha) |
| Donazione anonima | la gilda riceve 30 oro |
| Epidemia | tutti gli eroi perdono 20 di salute |
| Maestro d'armi | tutti gli eroi si allenano gratuitamente, senza spendere energia né oro |

L'imprevisto viene applicato **prima** dei recuperi forzati: se un'epidemia porta un eroe a zero salute, l'infermeria forzata scatta subito.
Un popup a inizio turno riassume l'imprevisto capitato e gli eroi in recupero forzato.

### L'evento finale: l'Assalto dei Goblin

Al termine del turno 15 si risolve l'evento finale, con **difficoltà 150**. Per ogni eroe si calcola il contributo alla forza della gilda:

* **forza piena** se energia e salute sono almeno a metà (50);
* **metà della forza**, arrotondata per difetto, se energia o salute sono sotto la metà;
* **nessun contributo** se energia o salute sono a zero.

Alla somma si aggiunge il tiro di un **dado da 20**. Se il punteggio è **maggiore o uguale a 150** la gilda vince, altrimenti perde.
La regola è mostrata al giocatore durante tutta la partita, sotto l'indicazione dell'evento. Conviene quindi dedicare gli ultimi turni anche al recupero: un eroe forte ma stremato conta la metà, o niente.

### Fine della partita e storico

La schermata finale mostra la forza della gilda, il tiro del dado, la difficoltà e il punteggio. Il risultato viene salvato nello **storico**, e le ultime cinque partite sono visibili nella schermata iniziale. Da qui si può iniziare una nuova partita, che riparte da zero.

### Organizzazione dei dati e persistenza

Durante la partita i dati restano in memoria: `Partita` contiene il turno, le azioni rimaste, gli eroi in recupero e la `Gilda`; la `Gilda` contiene l'oro e gli `Eroe`; ogni `Eroe` contiene forza, energia, salute e la propria `Classe` (vedi pagina 3). Ogni nuova partita crea tutti questi oggetti da capo.

Tra un avvio e l'altro si conserva solo lo storico delle partite concluse, nel file `storico_partite.json`, nella cartella da cui si avvia il gioco. È un array JSON di `PartitaSalvata` (nome della gilda, vittoria, punteggio, difficoltà e data). Lo stato di una partita in corso non viene salvato.

Il salvataggio è definito dall'interfaccia `StoricoRepository` e implementato da `StoricoJson`, che legge e scrive il file tramite Gson. `ControllerGioco` conosce solo l'interfaccia, quindi per salvare in un altro modo basta una nuova implementazione.

Se il file non c'è, lo storico parte vuoto. Se il salvataggio non riesce, l'errore viene scritto sulla console e si perde solo la partita appena conclusa. Se il file è danneggiato, la schermata iniziale mostra uno storico vuoto e anche i salvataggi successivi falliscono finché il file non viene cancellato: è un limite noto.

### Il bilanciamento

I valori del gioco sono stati scelti con l'aiuto dell'IA, che ha simulato migliaia di partite con strategie diverse.
Con i valori attuali:

* giocando a caso non si vince praticamente mai;
* allenando gli eroi senza mai farli recuperare si vince raramente;
* allenando gli eroi e facendoli recuperare prima dell'evento finale le probabilità di vittoria aumentano nettamente.

Tutti i valori numerici sono raccolti nella classe `Configurazione`, tranne quelli propri di ogni classe di eroe e dell'evento finale.