## 6. Estendibilità

Il progetto è organizzato in modo che le nuove funzionalità si aggiungano soprattutto **scrivendo classi nuove**, modificando il meno possibile quelle esistenti. Di seguito i meccanismi previsti, con i passi concreti.

### Aggiungere un imprevisto

Esempio: una *Notte di baldoria*, in cui tutti gli eroi perdono 20 di energia.

1. creare in `model.imprevisto` la classe `NotteDiBaldoria`, che implementa `Imprevisto` (`getNome`, `getDescrizione`, `applica`);
2. se ha un valore numerico, aggiungerlo in `Configurazione`, per esempio `ENERGIA_PERSA_BALDORIA`;
3. aggiungerla alla lista in creaImprevisti(), passando al costruttore il valore preso da Configurazione.

`GestoreImprevisti`, `Motore`, `ControllerGioco` e la GUI non cambiano: il nuovo imprevisto viene estratto e mostrato nel popup come gli altri.
Va tenuto presente che aggiungere imprevisti cambia la frequenza di ciascuno, e quindi può richiedere di ribilanciare la difficoltà.

### Aggiungere un'attività

Esempio: una *Caccia al tesoro*, che costa energia e può far guadagnare molto oro.

1. creare in `model.attivita` una classe che implementa `Attivita`, con le proprie condizioni in `valida`, i propri effetti in `applica` e la descrizione costruita dai propri valori;
2. aggiungere i valori in `Configurazione`;
3. aggiungerla alla lista delle attività in `CreatorePartita`.

La `SchermataGioco` crea automaticamente il nuovo pulsante sotto ogni eroe, con nome e descrizione. Se l'attività è un nuovo tipo di recupero, basta creare un'altra istanza di `Recupero` con la `Stat` desiderata.

### Aggiungere una classe di eroe

1. creare in `model.classe` una classe che implementa `Classe`, con forza iniziale e regola di crescita;
2. usarla in una specializzazione per creare un eroe, per esempio `new EroeBase("Nome", new NuovaClasse(), maxStat)`.

La GUI mostra automaticamente nome, descrizione e forza guadagnata al prossimo addestramento.

### Aggiungere una specializzazione o un evento finale

L'interfaccia `Specializzazione` decide la squadra iniziale e l'evento finale. Per una nuova gilda, per esempio una *Gilda dei Mercanti* con eroi e un evento diversi:

1. creare una classe che implementa `Specializzazione`, con il proprio `creaSquadra` e il proprio `EventoFinale` (nome, descrizione, difficoltà, turno);
2. in `CreatorePartita` usare la nuova specializzazione al posto di `GildaAvventurieri`, oppure riceverla come parametro;
3. per far scegliere la specializzazione al giocatore, aggiungere la scelta nella `SchermataIniziale` e passarla al controller.

Il turno dell'evento finale fa parte di `EventoFinale`, quindi ogni specializzazione può avere una durata diversa senza modificare il `Motore`.

### Cambiare la regola dell'evento finale

Basta una nuova implementazione di `CalcoloEsito`, per esempio con un bonus per la squadra equilibrata, con il proprio `calcola` e la propria `getDescrizione`, da passare al `Motore` in `CreatorePartita`. La GUI mostra la nuova regola senza modifiche.

### Cambiare il bilanciamento

Tutti i valori numerici sono in `Configurazione` (tranne quelli delle classi e dell'evento, che sono costanti nelle rispettive classi). Per esempio, per rendere gli imprevisti più frequenti è bastato cambiare `PROBABILITA_IMPREVISTO` da 20 a 35, senza toccare la logica.

### Cambiare il tipo di salvataggio

Per salvare lo storico in un database o su un server, basta una nuova classe che implementa `StoricoRepository`, da creare nell'`Applicazione` al posto di `StoricoJson`. Controller, model e GUI non cambiano.

### Portare il gioco su altre piattaforme (web, mobile)

Il model non usa JavaFX e non legge né scrive file, e il controller non usa JavaFX. Per una versione web o mobile si riscrivono le schermate e l'avvio (pacchetti `view` e `app`) con la nuova tecnologia, riusando `ControllerGioco` e tutto il model. Anche la persistenza si può sostituire, come descritto sopra, se sul nuovo dispositivo non si possono usare file locali.

### Cosa richiede più modifiche

Aggiungere una **statistica** dell'eroe. Già discusso nella pagina precedente.