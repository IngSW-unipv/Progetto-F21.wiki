## STRUTTURA PROGETTO

I principali moduli del progetto sono:

* **Controller**: contiene tutti i metodi necessari per garantire l'indipendenza tra la logica di dominio e l'interfaccia grafica e testuale.
* **Model**: contiene tutta la logica di dominio.
* **View**: interfaccia lo spettatore e il gestore del cinema con il sistema. È composta da una interfaccia grafica web, e da un'altra testuale. Lo spettatore ha a disposizione entrambe, mentre il gestore può operare solamente tramite quella testuale.
* **Persistence**: contiene la logica utile per interfacciarsi al database che memorizza tutte le informazioni gestite dal sistema. Per gestire le interazioni col database è stato utilizzato il pattern DAO (Data Access Object).

*** 

## CONTROLLER

Adibita a svolgere la funzione di controller è la classe **Cinema**. Essa è responsabile quindi di operare sulla logica di dominio in seguito a comandi provenienti dalle interfacce utente.

Ha quindi il ruolo di interfacciare i diversi componenti della logica di dominio in modo tale da abbassare l’accoppiamento tra i moduli che implementano la logica di dominio e le interfacce utente. Le sue principali funzionalità sono le seguenti:  
* Creare una prenotazione, tramite il metodo `createReservation()`.
* Selezionare la proiezione desiderata, tramite il metodo `setReservationProjection()`.
* Aggiungere i posti alla prenotazione, tramite il metodo `addSeatToReservation()`.
* Inserire i dati dello spettatore, tramite il metodo `setReservationPurchaser()`.
* Inserire i dati necessari al pagamento, tramite il metodo `setReservationPaymentCard()`.
* Acquistare il biglietto della prenotazione, tramite il metodo `buyReservation()`.
* Mandare la prenotazione all'indirizzo email dello spettatore, tramite il metodo `sendReservationEmail()`.

### Handlers
Hanno compiti che vengono delegati loro quando il `Controller` ne possa aver bisogno. Nel caso specifico essi sono `EmailHandler` che ha lo scopo di creare e spedire una mail allo `Spectator` che ha effettuato la `Reservation` contenente un messaggio e l'allegato. Questo ultimo viene generato a sua volta dal 'ReportHandler', a partire dalla 'Reservation' passatagli dall'`EmailHandler`.  

***

## MODEL  
Suddividiamo concettualmente in sotto-moduli la parte di modello:

### PhysicalSeat & Room  
Consistono nella rappresentazione fisica del cinema, concettualmente composto dalle sale di proiezione, modellate con la classe `Room`, che a loro volta contengono i posti fisci modellizzati con la classe `PhysicalSeat`. Ciascun posto può essere di una tipologia tra standard e premium, implementata tramite l'enumeration `TypeOfSeat` e dai suoi valori `NORMAL` e `PREMIUM`. 
   
### Payment 
Per implementare i pagamenti ci siamo appoggiati al pattern Adapter. Tramite l'interfaccia `IPaymentAdapter`, è possibile gestire forme di pagamento eterogenee. `GreatNorthernAccounting` espone i suoi metodi attraverso la sua API, implementando l'interfaccia PaymentAdapter. La `PaymentCard` è lo strumento utilizzato dallo `Spectator` per poter acquistare la `Reservation` effettuata.

### Projection
Consiste nella modellizzazione del concetto di proiezione di un `Movie`, per la quale sono occupati dei posti, in una determinata `Room`. I posti in una proiezione sono modellati tramite la classe `ProjectionSeat` per distinguere il fatto che in una sala fisica possono esserci più proiezioni nel tempo, ognuna delle quali gestisce gli stessi posti fisici, ma le occupazioni dei posti in proiezioni diverse devono essere indipendenti. Le funzionalità cardine sono quelle che riguardano l'occupazione e la liberazione dei posti:
* Verifica della disponibilità di un posto per una proiezione tramite il metodo`checkIfSeatIsAvailable()`.
* Controllo del numero di posti disponibili in sala per una proiezione tramite il metodo `getNumberAvailableSeat()`.
* Occupazione di un posto tramite il metodo `takeSeat()`.
* Liberazione di un posto tramite il metodo `freeSeat()`.  

### Reservation
Modellizza il concetto di prenotazione le cui funzionalità principali sono:
  - Il calcolo del totale da pagare tenendo conto degli sconti e dei coupon, attraverso il metodo `getTotal()`.
  - Aggiungere un posto alla prenotazione che si sta facendo, tramite il metodo `addSeat()`.
  - Rimuovere un posto dalla prenotazione che si sta facendo, tramite il metodo `removeSeat()`.  
  - Effettuare il pagamento dei biglietti che si vuole comprare rendendo definitiva l'occupazione dei posti attraverso il metodo `buy()`.

### Discount
Permette di applicare sconti sul prezzo della prenotazione. Per gestire gli sconti si ricorre al pattern Strategy, di conseguenza avremo un'interfaccia `IReservationDiscountStrategy` con il metodo `getTotal()`. Si ha una classe per ogni tipo di sconto (`AGE`, `DAY`, `NUMBER`) che estende la classe più generale `Discount`, che a sua volta implementa l'interfaccia Strategy. Ovviamente ogni classe di sconto ha una sua implementazione interna del metodo `getTotal()`.   

### Coupon
Modellizza il concetto di sconto applicabile una sola volta su una sola prenotazione tramite l'utilizzo di un codice promozionale. L'effetto che ha il coupon sul totale è quello di uno sconto di una somma fissa e non di una percentuale.

### Spectator
Modellizza lo spettatore che effettuerà una prenotazione.

### Movie
Consiste nella modellizzazione di un film e di tutti i suoi attributi: titolo, descrizione, generi, cast, direttori, valutazione (su un massimo di cinque stelle) e gli URL del trailer e della locandina.

***

## VIEW
### Command Line Interface
* **Lato gestore del cinema**: permette al gestore del cinema di poter effettuare le operazioni di gestione delle proiezioni come l'aggiunta e la di proiezioni col metodo `insertNewProjections()` e la rimozione di queste tramite il metodo `removeProjections()`. Permette anche la gestione della strategia di sconto tramite il metodo `changeNewReservationsDiscountStrategy()`.

* **Lato spettatore**: permette allo spettatore di visualizzare i film attualmente proiettati, visualizzare le proiezioni dei film, selezionare i posti per la prenotazione, inserire dati personali e della propria carta di credito, pagare usufruendo di eventuali sconti e in seguito ricevere l'email di conferma della avvenuta prenotazione con in allegato i biglietti della proiezione.

### Web Graphic User Interface
Permette di eseguire le stesse azioni svolte dallo spettatore dalla command line interface tramite un'interfaccia grafica web. Essa sfrutta un'architettura client-server, thin client. 

***

## PERSISTENCE
Grazie alla persistenza, è possibile il mantenimento delle informazioni a lungo termine e la gestione di un insieme di funzionalità specifiche (utili all'utente, all'amministratore o entrambi). Il database utilizzato è un database relazionale SQLite il cui diagramma Entity-Relationship è il seguente.

![IMAGE](https://github.com/IngSW-unipv/Progetto-F21/blob/main/images/EntityRelationship/Progetto-F21.png)

Di seguito sono riportate le tabelle ciascuna con una breve descrizione.

### Cinema
Contiene tutte le informazioni generali sul cinema (nome del cinema, mail del cinema, città, CAP, sconto attivo) e sul gestore del cinema (password di login nel sistema, password della mail del cinema) necessarie nella fase di login. Sono informazioni che è necessario immagazzinare, ma che non si collegano in modo diretto ai dati che gestisce il sistema, quindi nel diagramma ER non compare.

### Room
Contiene le informazioni sulle sale di proiezioni (numero della sala, numero di file e numero di posti per fila), in modo tale da poter indicare nelle proiezioni in che sala verrà proiettato il film e di poter gestire la disposizione dei posti della sala.

### Movie
Contiene tutte le informazioni sui film che sono stati proposti dal cinema (titolo, descrizione, generi, cast, direttori, valutazione) e le informazioni riguardanti la locandina (l'URL della locandina che deve essere presente all'interno delle directory del sistema) e l'URL del trailer.

### Projection
Contiene le informazioni sulle proiezioni che il cinema ha effettuato o che deve effettuare. Questa parte è fondamentale per poter permettere agli utenti di poter vedere le proiezioni attualmente disponibili ed accedere alle loro informazioni (prezzo, data e ora per cui è programmata), mentre all'amministratore di gestire l'inserimento o la rimozione di proiezioni specifiche.

### Reservation
Contiene tutte le informazioni sulle prenotazioni effettuate dagli utenti: nome, cognome, email e numero della carta usata nel pagamento dell'utente che ha effettuato la prenotazione. Vengono poi memorizzate le informazioni riguardanti gli sconti applicati sulla singola prenotazione, quindi la tipologia, e le informazioni sull'applicazione del tipo di sconto (numero di persone sotto con un età tale da poter applicare lo sconto o numero di biglietti acquistati) e sul coupon applicato se lo spettatore ne ha inserito uno. 

### OccupiedSeat
Contiene le informazioni sui posti occupati da ogni prenotazione per ciascuna proiezione.

### Discount
Contiene le informazioni sulle condizioni di applicabilità degli sconti e sulla percentuale di sconto applicata. La tabella riunisce tutte e tre le tipologie di sconto identificate nel diagramma ER con campi che possono aver valore nullo a seconda della tipologia di sconto a cui si fa riferimento. 
Per lo sconto sull'età si memorizzano le età al di sotto e al di sopra delle quali possono essere applicati gli sconti. Per lo sconto relativo al numero di biglietti comprati si memorizzano il numero di biglietti minimi sopra il quale può essere applicato lo sconto. Per lo sconto basato sul giorno della proiezione si memorizzano i vari giorni in cui sono attivi gli sconti.

### Coupon
Contiene le informazioni riguardanti i coupon. I coupon sono degli sconti monouso caratterizzati da un codice promozionale, quindi le informazioni mantenute sono il codice promozionale, l'ammontare dello sconto e un flag che indica il fatto che un coupon sia stato o meno utilizzato.    

***