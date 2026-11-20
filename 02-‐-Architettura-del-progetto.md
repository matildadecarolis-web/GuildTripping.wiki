## 2. Architettura del progetto

Il progetto segue il pattern **MVC (Model-View-Controller)** ed è diviso in pacchetti con responsabilità separate. Tutte le classi si trovano nel pacchetto radice `it.unicam.cs.mpgc.rpg130903`.

### I pacchetti

| Pacchetto | Contenuto | Dipende da |
|---|---|---|
| `model` | regole e stato del gioco, suddivisi in sotto-pacchetti (`eroe`, `classe`, `gilda`, `attivita`, `imprevisto`, `eventofinale`, `partita`, `storico`, `configurazione`) | nessun altro pacchetto del progetto, nessuna libreria grafica |
| `controller` | `ControllerGioco`: il tramite tra GUI e model | `model`, e l'interfaccia `StoricoRepository` (pacchetto `persistence`), non la sua implementazione |
| `view` | le tre schermate JavaFX | `controller`, e gli oggetti del `model` ricevuti dal controller, che legge senza modificarli |
| `persistence` | lo storico delle partite su file JSON | `model.storico`, Gson |
| `app` | `Applicazione`: avvio, creazione degli oggetti e passaggio tra le schermate | tutti |

### Direzione delle dipendenze

* Il **model** non conosce né la grafica né il salvataggio su file: si può usare con un'altra interfaccia senza modificarlo.
* La **view** parla solo con il controller. Riceve dal controller oggetti del model (eroi, attività, imprevisti, evento finale ed esito) e li usa solo per leggerne le informazioni: non chiama mai i metodi che li modificano. Questa è una regola rispettata dal codice della view, ma non un vincolo imposto dal compilatore (es. Eroe), questo è un limite noto.
* Il **controller** non contiene regole di gioco: inoltra le richieste al model, trasforma i rifiuti in messaggi per il giocatore e salva le partite concluse.
* La **creazione degli oggetti** è concentrata in due punti. L'**`Applicazione`** crea e collega i componenti dell'applicazione: generatore casuale, storico JSON, `CreatorePartita`, controller e schermate (*composition root*). **`CreatorePartita`** costruisce ogni nuova partita con tutti i suoi oggetti (gilda, attività, recuperi, imprevisti, calcolo dell'esito, `Partita` e `Motore`), leggendo i valori da `Configurazione`; gli eroi e l'evento finale li crea la specializzazione (`GildaAvventurieri`). Tutte le altre classi ricevono ciò che usano dal costruttore.

Tra i pacchetti non ci sono dipendenze circolari, e JavaFX è usato solo in `view` e `app`.