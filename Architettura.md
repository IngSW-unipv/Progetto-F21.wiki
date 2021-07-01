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
### Cinema(Seat,Room)  
Consiste nella rappresentazione fisica del cinema, composta quindi dalle sale e dai rispettivi posti. Quest'ultimi si diversificano per tipologia (standard, premium). 
   
### Payment  








***
## VIEW






***

## PERSISTENCE



***
