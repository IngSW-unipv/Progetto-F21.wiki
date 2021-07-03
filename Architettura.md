## STRUTTURA PROGETTO

Le principali sezioni del progetto sono:

* **Controller**: Contiene tutti i metodi necessari per garantire l'indipendenza tra la logica di dominio e l'interfaccia grafica/testuale.

* **Model**: contiene tutta la logica di dominio. In particolare si suddivide in 6 sotto-sezioni:  
            - Seat & Room;  
            - Payment;  
            - Projection;  
            - Reservation;  
            - Spectator;  
            - Movie.

* **View**: è composta da una interfaccia grafica web-based, e da un'altra testuale. L'utente ha a disposizione entrambe, mentre l'amministratore può operare solamente tramite quella testuale.

* **Persistence**: ...

*** 

## CONTROLLER

Adibita a svolgere la funzione di controller è la classe **Cinema**. Mette, tra le altre cose, al servizio dello spettatore, tramite le chiamate provenienti dell'interfaccia, molteplici funzionalità. 

Alcune tra le principali funzionalità, riferendosi al UC3, sono le seguenti:  
* Creare una prenotazione, tramite il metodo **createReservation()**;
* Selezionare la proiezione desiderata, tramite il metodo **setReservationProjection()**;
* Aggiungere i posti alla prenotazione, tramite il metodo **addSeatToReservation()**;
* Inserire i dati dello spettatore, tramite il metodo **setReservationPurchaser()**;
* Inserire i dati necessari per il pagamento, tramite il metodo **setReservationPaymentCard()**;
* Acquistare il biglietto della prenotazione, tramite il metodo **buyReservation()**;
* Ricevere la prenotazione all'indirizzo email inserito, tramite il metodo **sendReservationEmail()**.

***

## MODEL  
### PhysicalSeat & Room  
Consiste nella rappresentazione fisica del cinema stesso, composta quindi dalle sale di quest'ultimo. Chiaramente ogni sala sarà costituita da rispettivi posti. Quest'ultimi si diversificano per tipologia (standard, premium). 
   
### Payment  
Per implementare i pagamenti ci siamo appoggiati al pattern Adapter. In questo modo tramite l'interfaccia **PaymentAdapter**, è possibile gestire forme di pagamento digitali eterogenee. Il metodo di pagamento da noi implementato è **GreatNorthernAccounting**. Quest'ultimo implementerà l'interfaccia **PaymentAdapter**, la quale gli fornirà il metodo (**pay()**) necessario per poter gestire il pagamento. 

### Projection
Consiste nella rappresentazione della proiezione e dei posti della sala per ogni specifica proiezione (**ProjectionSeat**). Ognuno dei ProjectionSeat corrisponde ad un posto fisico della sala della specifica proiezione, con la differenza che essi possono essere occupati dagli spettatori (in questo modo potremmo fare una distinzione tra i posti liberi e i posti occupati). Tra i metodi più importanti abbiamo quelli che riguardano l'occupazione/liberazione dei posti di una specifica proiezioni. Nello specifico: 
* **checkIfSeatIsAvailable()**: consente di verificare se quel posto è libero o se è già stato occupato;
* **getNumberAvailableSeat()**: numero di posti ancora liberi per quella proiezione; 
* **takeSeat()**: permette di occupare un determinato posto; 
* **freeSeat()**: permette di liberare un determinato posto.  


### Reservation
Si compone di 2 elementi principali: reservation e discount.  

* **Reservation**: rappresenta la vera e propria prenotazione. Contiene metodi importanti come:  
 
    - **getTotal()**: consente di calcolare il totale della prenotazione, a fronte di eventuali sconti o coupon applicati;
    - **buy()**: consente di occupare effettivamente i posti scelti e di pagare la prenotazione;
    - **addSeat()**: consente di aggiungere un posto alla prenotazione, prima che siano effettivamente occupati tramite la chiamata di **buy()**;
    - **removeSeat()**: consente di rimuovere un posto dalla prenotazione.  

* **Discount**: permette di applicare sconti sul prezzo della prenotazione. Per gestire i vari sconti si ricorre al pattern Strategy, di conseguenza avremo un'interfaccia **ReservationDiscountStrategy** con il metodo **getTotal()**. Ci sarà una classe per ogni tipo di sconto (Età, Data, Numero di persone) che attuerà l'interfaccia Strategy e di conseguenza implementerà il metodo **getTotal()** con un apposito algoritmo.    
Oltre a questa tipologia di sconti esistono i **Coupon** emessi dal cinema stesso, che consentono di effettuare un ulteriore sconto sul totale se inseriti. Questi ultimi, potranno essere utilizzati una sola volta.

### Spectator
Consiste nell'astrazione dello spettatore che effettuerà una prenotazione per la visione di un film. 

### Movie
Consiste nella rappresentazione di un film, ovvero di tutte le sue caratteristiche (titolo, descrizione, generi, cast, direttori,...). 

***

## VIEW
### CLI
* **ADMIN**: permette all'amministratore del cinema di poter effettuare le operazioni base principali (aggiunta/rimozione proiezioni, modifica sconti applicati sulle nuove prenotazioni emesse dal cinema), una volta effettuato il login. Il metodo principale è **insertNewProjections()**. Quest'ultimo permette all'amministratore di svolgere il compito più importante, ovvero aggiungere una proiezione. Nel caso voglia rimuovere una proiezione, si appoggerà al metodo **removeProjections()**.

* **USER**: permette allo spettatore di poter : visualizzare i film attualmente proiettati, visualizzare le proiezioni dei film, selezionare i posti per la prenotazione, inserire dati personali e della propria carta di credito, pagare (usufruendo di eventuali sconti) e ricevere l'email di conferma della avvenuta prenotazione con in allegato il resoconto della prenotazione.

### WEBGUI
Permette di replicare le medesime azioni svolte dall'User della CLI, tramite un'interfaccia web grafica. <!-- Spiegare qualche metodo --> 

***

## PERSISTENCE



***
