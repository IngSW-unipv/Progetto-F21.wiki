## VERIFICA E CONVALIDA

In questo progetto il test di unità viene fatto sulla classe Reservation (tramite JUnit).
I test consistono nell'inserire differenti input e verificare i relativi output (ottenuti in maniera automatica), siano coerenti con quelli attesi.


I test effettuati sono:

* **testProgressiveAssignment()**: controllo dell'assegnamento progressivo di una prenotazione;
* **testPurchaseDate()**: controllo bontà della data di una prenotazione;
* **testAlreadyTakenSeat()**: controllo occupazione posti, qualora due clienti abbiano selezionato lo stesso posto prima di effettuare il pagamento effettivo;
* **testCoupon()**: controllo funzionamento coupon e verifica che siano monouso;
* **testPrices()**: controllo prezzi applicando lo sconto per età (si può testare gli altri tipi di sconto implementati);
* **testRoomSeatNotExists()**: controllo validità posto selezionato;
* **testOnOtherSpectatorInfo()**: controllo coerenza numero posti occupati rispetto al numero di persone (con età idonea ad usufruire dello sconto) dichiarate nella prenotazione;
* **testCreateReport()**: controllo creazione report;
* **testSendEmail()**: controllo invio email.



***
