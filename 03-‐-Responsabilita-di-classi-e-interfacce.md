## 3. Responsabilità di classi e interfacce

Di seguito le classi e le interfacce del progetto, raggruppate per pacchetto, ciascuna con la sua responsabilità.

### Pacchetto `app`

* **`Applicazione`**
  * *Responsabilità:* punto di avvio JavaFX. Crea e collega i componenti dell'applicazione (generatore casuale, `StoricoJson`, `CreatorePartita`, `ControllerGioco`), carica il foglio di stile, crea le schermate e decide quale mostrare.

### Pacchetto `controller`

* **`ControllerGioco`**
  * *Responsabilità:* fare da tramite tra la GUI e il model. Avvia una nuova partita, inoltra al motore le attività scelte e la fine del turno, trasforma i rifiuti delle attività in messaggi per il giocatore e salva nello storico le partite concluse. Non contiene regole di gioco.

### Pacchetto `view`

* **`SchermataIniziale`**
  * *Responsabilità:* chiedere il nome della gilda, avviare la partita e mostrare le ultime partite dello storico.
* **`SchermataGioco`**
  * *Responsabilità:* mostrare lo stato della partita (turno, azioni, oro, imprevisto, evento finale e sua regola) e le schede degli eroi con statistiche, disponibilità e pulsanti delle attività; annunciare con un popup cosa è successo a inizio turno.
* **`SchermataFinale`**
  * *Responsabilità:* mostrare l'esito dell'evento finale e permettere di iniziare una nuova partita.

### Pacchetto `model.eroe`

* **`Eroe`** (interfaccia) e **`EroeBase`**
  * *Responsabilità:* rappresentare un eroe e custodire il suo stato (nome, classe, forza, energia, salute). Espone solo modifiche con un significato di gioco (allenarsi, spendere energia, perdere salute, recuperare) e garantisce che energia e salute non scendano mai sotto zero.
* **`Stat`** (interfaccia), **`StatEnergia`**, **`StatSalute`**
  * *Responsabilità:* rappresentare una statistica ripristinabile, permettendo a recuperi e calcolo dell'esito di lavorare su "una statistica" senza sapere quale. I metodi default `isEsaurita` e `isSottoMeta` definiscono una sola volta quando una statistica è a zero o sotto la metà.

### Pacchetto `model.classe`

* **`Classe`** (interfaccia), **`Guerriera`**, **`Ladra`**, **`Mago`**
  * *Responsabilità:* definire la forza iniziale di un eroe e quanta forza guadagna con un addestramento, in base alla forza attuale. Ogni classe ha la propria regola di crescita.

### Pacchetto `model.gilda`

* **`Gilda`** (interfaccia) e **`GildaBase`**
  * *Responsabilità:* custodire nome, eroi e oro della gilda. Garantisce che l'oro non diventi mai negativo e che la squadra non possa essere modificata dall'esterno. Distingue tra `spendi`, per le attività scelte dal giocatore, che fallisce se l'oro non basta, e `pagaFinoAZero`, per recuperi forzati e banditi, che porta l'oro al massimo a zero.
* **`Specializzazione`** (interfaccia) e **`GildaAvventurieri`**
  * *Responsabilità:* definire il tipo di gilda: crea la squadra iniziale di eroi e fornisce l'evento finale da affrontare. `GildaAvventurieri` crea Rebecca, Robin e Merlino e prepara l'Assalto dei Goblin.

### Pacchetto `model.eventofinale`

* **`EventoFinale`**
  * *Responsabilità:* contenere i dati dell'evento finale: nome, descrizione, difficoltà e turno in cui si verifica.

### Pacchetto `model.attivita`

* **`Attivita`** (interfaccia)
  * *Responsabilità:* definire un'attività che un eroe può svolgere: nome, descrizione degli effetti, controllo delle condizioni (`valida`) e applicazione degli effetti (`applica`).
* **`Addestramento`**, **`Missione`**, **`Recupero`**
  * *Responsabilità:* ognuna contiene le proprie condizioni, i propri costi e i propri effetti, e costruisce la propria descrizione dai propri valori. `Recupero` riporta al massimo una statistica pagando oro: Infermeria e Giorno libero sono due istanze della stessa classe, configurate con una `Stat` diversa. Offre anche `applicaForzato`, usato per i recuperi forzati.
* **`AttivitaNonPermessaException`**
  * *Responsabilità:* eccezione controllata (*checked*) che segnala un'attività rifiutata per una situazione di gioco (oro, energia o salute insufficienti, eroe non disponibile, azioni finite). Il messaggio è pensato per essere mostrato al giocatore. Essendo *checked*, il compilatore obbliga chi esegue un'attività a gestirla.

### Pacchetto `model.imprevisto`

* **`Imprevisto`** (interfaccia)
  * *Responsabilità:* definire un evento casuale di inizio turno: nome, descrizione e effetto sulla gilda.
* **`AttaccoBanditi`**, **`DonazioneAnonima`**, **`Epidemia`**, **`MaestroDArmi`**
  * *Responsabilità:* ognuno applica il proprio effetto alla gilda o ai suoi eroi.
* **`GestoreImprevisti`**
  * *Responsabilità:* decidere se a inizio turno capita un imprevisto, sceglierlo a caso tra quelli disponibili e applicarlo, senza conoscerne la logica interna.

### Pacchetto `model.partita`

* **`Partita`**
  * *Responsabilità:* custodire lo stato della partita: gilda, evento finale, turno, azioni rimaste, eroi in recupero e stato (in corso, vittoria, sconfitta). Non contiene regole, ma impedisce le operazioni impossibili.
* **`StatoPartita`** (enum)
  * *Responsabilità:* elencare gli stati possibili di una partita.
* **`Motore`**
  * *Responsabilità:* applicare le regole del turno. Decide se un eroe è disponibile, esegue le attività consumando le azioni, a inizio turno applica imprevisti e recuperi forzati, e al turno finale risolve l'evento. Tutte le operazioni sulla partita in corso, e tutte le informazioni sul suo stato, passano dal motore: il controller non modifica mai direttamente gilda, eroi o Partita.
* **`CalcoloEsito`** (interfaccia) e **`CalcoloStandard`**
  * *Responsabilità:* calcolare l'esito dell'evento finale dallo stato della gilda e spiegare al giocatore la regola usata. `CalcoloStandard` applica la regola della forza piena, dimezzata o nulla e aggiunge il dado.
* **`EsitoEvento`**
  * *Responsabilità:* contenere il risultato dell'evento finale (forza, dado, difficoltà, punteggio, vittoria). Punteggio e vittoria sono calcolati nel costruttore, così l'esito è sempre coerente.
* **`CreatorePartita`**
  * *Responsabilità:* costruire una partita nuova e completa: gilda, attività, recuperi, imprevisti, calcolo dell'esito, `Partita` e `Motore`. È l'unica classe che legge `Configurazione`. Gli eroi e l'evento finale vengono creati dalla specializzazione, a cui `CreatorePartita` li chiede.

### Pacchetto `model.storico`

* **`PartitaSalvata`**
  * *Responsabilità:* rappresentare il riassunto di una partita conclusa (nome della gilda, vittoria, punteggio, difficoltà, data), nella forma in cui viene conservato nello storico.

### Pacchetto `model.configurazione`

* **`Configurazione`**
  * *Responsabilità:* raccogliere in un solo posto i valori numerici del gioco, tranne quelli propri di ogni classe di eroe e dell’evento finale (difficoltà e turno), che stanno nelle rispettive classi.(statistiche massime, oro iniziale, azioni per turno, costi e guadagni delle attività, effetti e probabilità degli imprevisti), così che il bilanciamento si modifichi senza toccare la logica.

### Pacchetto `persistence`

* **`StoricoRepository`** (interfaccia)
  * *Responsabilità:* definire come si salva e si carica lo storico delle partite, senza legarsi a un formato o a un supporto.
* **`StoricoJson`**
  * *Responsabilità:* implementare lo storico su un file JSON tramite la libreria Gson.