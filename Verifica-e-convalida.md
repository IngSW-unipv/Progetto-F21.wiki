## VERIFICA E CONVALIDA

In questo progetto il test di unità viene fatto sulla classe Reservation tramite JUnit. I test effettuati sono:

* `testProgressiveAssignment()`: verifica che due prenotazioni generate contemporaneamente non possano avere lo stesso progressivo.
* `testPurchaseDate()`: verifica che la data della prenotazione sia corretta.
* `testAlreadyTakenSeat()`: verifica che due clienti non possano selezionare lo stesso posto prima di effettuare il pagamento effettivo.
* `testCoupon()`: verifica che i coupon utilizzati non possano più essere riutilizzati.
* `testPrices()`: verifica che il prezzo totale sia scontato correttamente applicando lo sconto per età.
* `testRoomSeatNotExists()`: verifica che il sistema non consenta la selezione di posti non esistenti in una certa sala.
* `testOnOtherSpectatorInfo()`: verifica che il numero di persone per cui si cerca di applicare lo sconto sull'età sia conforme al numero di posti occupati.
* `testSendEmail()`: verifica del corretto invio della email con il report.



***
