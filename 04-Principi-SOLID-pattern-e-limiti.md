## 4. Principi SOLID, pattern e limiti

Il progetto è stato sviluppato cercando di rispettare i cinque principi SOLID. Dove una scelta non li rispetta nella forma più rigorosa, la motivazione è riportata in fondo alla pagina, nella sezione dei limiti.

### Single Responsibility Principle

Ogni classe ha una sola responsabilità:

* lo **stato** e le **regole** sono separati: `Partita` custodisce lo stato del turno, `Motore` applica le regole;
* ogni regola specifica è isolata in una classe: ogni `Attivita` controlla le proprie condizioni, ogni `Imprevisto` applica il proprio effetto, `CalcoloStandard` calcola l'esito, `GestoreImprevisti` decide se e quale imprevisto capita;
* la **creazione** degli oggetti è separata dal loro uso: `Applicazione` crea e collega i componenti dell'applicazione, `CreatorePartita` costruisce gli oggetti di ogni partita, la specializzazione crea eroi ed evento finale, e le altre classi ricevono ciò che usano dal costruttore;
* `ControllerGioco` non contiene regole, le schermate non contengono regole, e il salvataggio su file è isolato in `StoricoJson`.

### Open/Closed Principle

I comportamenti che possono variare sono dietro interfacce, quindi si estendono aggiungendo classi, senza modificare quelle esistenti:

* le **attività** implementano `Attivita`: il `Motore` esegue qualsiasi attività senza conoscerne il tipo, e la `SchermataGioco` crea i pulsanti leggendo nome e descrizione da ciascuna;
* gli **imprevisti** implementano `Imprevisto`: `GestoreImprevisti` li sceglie da una lista senza conoscerli, e la GUI ne mostra nome e descrizione;
* le **classi degli eroi** implementano `Classe`, la **regola dell'evento finale** implementa `CalcoloEsito`, lo **storico** implementa `StoricoRepository`.

Ogni classe del model costruisce la propria descrizione dai propri valori: per esempio `Missione` scrive "+ 25 oro, - 20 salute" leggendo i propri campi. Così una nuova attività o un nuovo imprevisto vengono mostrati dalla GUI senza modificarla, e una descrizione non può mai riportare un numero sbagliato. L'alternativa, cioè una GUI che costruisce i testi da sola, avrebbe richiesto di distinguere i tipi di attività con `instanceof`, violando questo principio.

Per aggiungere un'attività o un imprevisto, l'unico punto da modificare è `CreatorePartita`, dove gli oggetti vengono creati e collegati; per una nuova classe di eroe, la specializzazione che crea la squadra.

### Liskov Substitution Principle

Le implementazioni di ogni interfaccia sono usate in modo intercambiabile, senza controlli di tipo né cast. I contratti sono documentati nelle interfacce, così ogni implementazione sa cosa deve garantire. Per esempio:

* in `Gilda`, `spendi` fallisce se l'oro non basta, mentre `pagaFinoAZero` porta l'oro al massimo a zero e restituisce quanto è stato pagato;
* in `Attivita`, `applica` viene chiamato solo dopo che `valida` ha avuto successo.

### Interface Segregation Principle

Le interfacce sono piccole e mirate: `Imprevisto` ha tre metodi, `CalcoloEsito` e `StoricoRepository` due, e chi le implementa non deve fornire metodi che non gli servono.

### Dependency Inversion Principle

Le classi ricevono ciò che usano tramite il costruttore e dipendono, dove possibile, da interfacce:

* `Motore` riceve attività, calcolo dell'esito e gestore degli imprevisti, e lavora sulle interfacce `Attivita`, `CalcoloEsito`, `Gilda` ed `Eroe`;
* `ControllerGioco` riceve lo storico come `StoricoRepository`: importa quindi il pacchetto `persistence`, ma dipende solo dall'interfaccia e non dall'implementazione `StoricoJson`, per cui non sa che lo storico è un file JSON e si può sostituire senza modificarlo;
* `CalcoloStandard` e `GestoreImprevisti` ricevono il generatore casuale `Random`, che si può sostituire con uno a seme fisso per avere partite riproducibili.

Le implementazioni concrete vengono scelte in due punti: l'`Applicazione` (*composition root*) per i componenti dell'applicazione, e `CreatorePartita` per gli oggetti di gioco.

---

### Pattern utilizzati

| Pattern | Dove | Perché |
|---|---|---|
| **MVC** | pacchetti `model`, `view`, `controller` | separare regole, grafica e coordinamento |
| **Strategy** | `Attivita`, `Imprevisto`, `Classe`, `CalcoloEsito`, `Stat` | rendere intercambiabili i comportamenti che variano |
| **Factory** | `CreatorePartita` | concentrare in un solo punto la costruzione di una partita completa |
| **Interfaccia Factory** | `Specializzazione.creaSquadra` | ogni specializzazione decide quali eroi creare |
| **Facade** | `Motore` | offrire al controller un unico punto di accesso alle regole e allo stato |
| **Repository** | `StoricoRepository` | nascondere come e dove vengono salvate le partite |
| **Value Object** | `EsitoEvento`, `EventoFinale`, `PartitaSalvata` | dati immutabili e sempre coerenti |
| **Metodi default** (in stile Template Method) | `Stat.isEsaurita`, `Stat.isSottoMeta` | definire una sola volta la logica comune, basata sul metodo `valore` di ogni statistica |
| **Callback** | `Runnable` passati alle schermate | far passare da una schermata all'altra senza che si conoscano |
| **Dependency Injection** | costruttori di tutte le classi principali | ricevere le dipendenze invece di crearle |

### Scelte di clean code

* le classi del model, del controller, della view e della persistenza sono `final`, e i campi sono `final` quando non cambiano (tranne l'eccezione);
* ogni costruttore controlla i propri parametri e lancia `IllegalArgumentException` se non sono validi;
* le eccezioni sono distinte per significato: `AttivitaNonPermessaException` (*checked*) per le situazioni di gioco da mostrare al giocatore, `IllegalArgumentException` e `IllegalStateException` per gli errori di programmazione;
* nella logica di gioco non ci sono numeri "magici": i valori di bilanciamento sono in `Configurazione`, quelli delle classi e dell'evento sono costanti con un nome;
* le liste ricevute vengono copiate con `List.copyOf`, così non possono essere modificate dall'esterno;

---

### Limiti noti

Alcune scelte sono un compromesso consapevole tra semplicità ed estendibilità:

1. **Il `Motore` dipende dalla classe concreta `Recupero`**, perché i recuperi forzati usano `getStat` e `applicaForzato`, che non fanno parte dell'interfaccia `Attivita`.
2. **Aggiungere una statistica richiede più modifiche:** una nuova implementazione di `Stat`, i relativi metodi in `Eroe` ed `EroeBase` e, in `CreatorePartita`, un nuovo `Recupero` nella lista dei recuperi e la statistica nella lista passata a `CalcoloStandard`. Il `Recupero` è indispensabile: è dalla lista dei recuperi che il `Motore` capisce se un eroe ha una statistica a zero e va in recupero forzato; senza, un eroe con la nuova statistica a zero continuerebbe ad agire. È stata valutata un'alternativa con le statistiche in una mappa, scartata perché rendeva il codice più complesso per un caso che il gioco non prevede.
3. **La GUI riceve oggetti del model**, come `Eroe`, e li usa solo per leggerli. L'interfaccia `Eroe` espone però anche i metodi che lo modificano (`allenamento`, `spendiEnergia`, `perdiSalute`, i ripristini): la GUI non li chiama, ma è una regola rispettata, non un vincolo imposto dal codice. Una soluzione sarebbe separare un'interfaccia di sola lettura da quella completa (Interface Segregation Principle).
4. **I testi per il giocatore sono nel model:** le descrizioni di attività, imprevisti, classi e regola dell'evento sono costruite dalle classi che conoscono i valori. È la scelta che permette di rispettare l'Open/Closed Principle, ma una traduzione in un'altra lingua richiederebbe di modificare il model.
5. **La scheda dell'eroe deduce lo stato "stremato"** dal fatto che l'eroe non è disponibile e non è in recupero. Funziona perché oggi questi sono gli unici due motivi di indisponibilità; un terzo motivo richiederebbe di aggiornare la GUI.
6. **"Nessun imprevisto" è rappresentato da `null`**, documentato nei metodi interessati; si sarebbe potuto usare `Optional`.
7. **La specializzazione è una sola**: `CreatorePartita` crea sempre la `GildaAvventurieri`. L'interfaccia `Specializzazione` è predisposta per averne altre, ma per sceglierle servirebbero una modifica a `CreatorePartita` e alla schermata iniziale.