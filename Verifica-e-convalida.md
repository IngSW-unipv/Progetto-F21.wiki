## VERIFICA E CONVALIDA

In questo progetto il test di unità viene fatto sulla classe Reservation (tramite JUnit).
I test consistono nell'inserire differenti input e verificare i relativi output (ottenuti in maniera automatica), siano coerenti con quelli attesi.


I test effettuati sono:

* **testProgressiveAssignment()**: controllo dell'assegnamento progressivo di una prenotazione;
* **testPurchaseDate()**: controllo bontà della data di una prenotazione;
* **testAlreadyTakenSeat()**: controllo occupazione posti;
* **testCoupon()**: controllo funzionamento coupon;
* **testPrices()**: controllo prezzi applicando lo sconto per età;
* **testRoomSeatNotExists()**: controllo validità posto selezionato;
* **testOnOtherSpectatorInfo()**: controllo coerenza numero prenotazioni con numero sconti età applicati;
* **testCreateReport()**: controllo creazione report;
* **testSendEmail()**: controllo invio email.



***
