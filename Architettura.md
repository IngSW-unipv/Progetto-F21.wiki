## STRUTTURA PROGETTO

Le principali sezioni del progetto sono:

* **Controller**: Contiene tutti i metodi necessari per garantire l'indipendenza tra la logica di dominio e l'interfaccia grafica/testuale.

* **Model**: contiene tutta la logica di dominio. In particolare si suddivide in 6 sotto-sezioni:  
            - Cinema (Seat,Room);  
            - Payment;  
            - Projection;  
            - Reservation;  
            - Spectator;  
            - Movie.

* **View**: è composta da una interfaccia grafica web-based, e da un'altra testuale. L'utente ha a disposizione entrambe, mentre l'amministratore può operare solamente tramite quella testuale.

* **Persistence**: ...

*** 

## CONTROLLER

Adibita a svolgere la funzione di controller è la classe **Cinema**. Mette al servizio dello spettatore, tramite le chiamate provenienti dell'interfaccia, molteplici funzionalità.  
  
Tra cui le principali sono (riferendosi al UC3):  
* Creare una prenotazione, tramite il metodo **createReservation()**;
* Selezionare la proiezione desiderata, tramite il metodo **setReservationProjection()**;
* Aggiungere i posti alla prenotazione, tramite il metodo **addSeatToReservation()**;
* Inserire i dati dello spettatore, tramite il metodo **setReservationPurchaser()**;
* Inserire i dati necessari per il pagamento, tramite il metodo **setReservationPaymentCard()**;
* Acquistare il biglietto della prenotazione, tramite il metodo **buyReservation()**;
* Ricevere la prenotazione all'indirizzo email inserito, tramite il metodo **sendReservationEmail()**.

***

## MODEL  
### Cinema(PhysicalSeat,Room)  
Consiste nella rappresentazione fisica del cinema, composta quindi dalle sale e dai rispettivi posti. Quest'ultimi si diversificano per tipologia (standard, premium). 
   
### Payment  
Per implementare i pagamenti ci siamo appoggiati al pattern Adapter. In questo modo tramite l'interfaccia **PaymentAdapter**, è possibile gestire forme di pagamento digitali eterogenee. Il metodo di pagamento da noi implementato è **GreatNorthernAccounting**. Quest'ultimo implementerà l'interfaccia **PaymentAdapter**, la quale gli fornirà il metodo (**pay()**) necessario per poter gestire il pagamento. 

### Projection
Consiste nella rappresentazione della proiezione e dei posti della sala per ogni specifica proiezione (**ProjectionSeat**). In questo modo potremmo fare una distinzione tra i posti liberi e i posti occupati. Tra i metodi più importanti abbiamo quelli che riguardano l'occupazione/liberazione dei posti di una specifica proiezioni. Nello specifico:  
* **takeSeat()**: permette di occupare un determinato posto; 
* **freeSeat()**: permette di liberare un determinato posto.  

### Reservation
Si compone di 2 elementi principali: reservation e discount.  

* **Reservation**: rappresenta la vera e propria prenotazione. Se non fosse per il cinema sarebbe lei la classe regina. Contiene metodi importanti come:  
 
    - **buy()**: consente di occupare effettivamente i posti scelti e di pagare la prenotazione;
    - **addSeat()**: consente di aggiungere un posto alla reservation, prima che siano effettivamente occupati tramite la chiamata di **buy()**;
    - **removeSeat()**: consente di rimuovere un posto dalla reservation.  

* **Discount**: permette di applicare sconti sul prezzo della prenotazione. Per gestire i vari sconti si ricorre al pattern Strategy, di conseguenza avremo un'interfaccia **ReservationDiscountStrategy** con il metodo **getTotal()**. Ci sarà una classe per ogni tipo di sconto (Età, Data, Numero di persone) che attuerà l'interfaccia Strategy e di conseguenza implementerà il metodo **getTotal()** con un apposito algoritmo.    


### Spectator
Consiste nell'astrazione dello spettatore che effettuerà una prenotazione per la visione di un film. 

### Movie
Consiste nella rappresentazione generica di un film. 

***


## VIEW






***

## PERSISTENCE



***
