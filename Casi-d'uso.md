## UC1: Visualizzazione della programmazione dei film

- **Portata**: Visualizzazione della programmazione dei film
- **Livello**: Obiettivo dello spettatore
- **Attore primario**: Spettatore
- **Parti interessate**:
    - *Spettatore*: Ha interesse a consultare la programmazione dei film.
    - *Cinema*: Ha interesse a mostrare i film che proietta, cosicché si possano raggiungere profitti dalla vendita di biglietti online.
- **Garanzia di successo**: Viene mostrato l'elenco dei film che il cinema proietterà.
- **Scenario principale di successo**: Lo spettatore:
    1. Entra nel sito web.
    1. Seleziona la sezione del sito in cui sono mostrati tutti i film di cui il film dispone e le loro relative proiezioni nelle sale, nelle diverse sale.
- **Requisiti speciali**: Il sito web deve essere accessibile tramite le più recenti versioni dei browser principali sul mercato.
- **Frequenza di ripetizione**: A richiesta degli spettatori del cinema.


***

## UC2: Gestione della programmazione da parte del cinema

L'amministratore del cinema può definire una nuova proiezione di un film effettuata in una sala specifica in un determinato giorno e fascia oraria. Egli può visualizzare l'elenco delle proiezioni già definite; può anche annullare delle proiezioni già definite o modificarne i dettagli.


- **Portata**: Gestione della programmazione dei film da parte del cinema.
- **Livello**: Obiettivo del cinema.
- **Attore primario**: Spettatore.
- **Parti interessate**:
    - *Spettatore*: Ha interesse a comprare il biglietto in modo comodo e veloce. Desidera trasparenza sul prezzo e sul processo di pagamento.
    - *Cinema*: Ha interesse a tener traccia dell'avvenuto acquisto e dello stato aggiornato della sala dopo la prenotazione.
    - *Fisco*: Ha interesse a percepire le tasse relative all'acquisto del biglietto.
    - *Gestore dei pagamenti*: Ha interesse a garantire la transazione di acquisto del biglietto e i relativi dettagli di pagamento.
    - *Casa produttrice del film*: Ha interesse a ottenere il profitto relativo alla vendita del biglietto.
- **Precondizioni**: Lo spettatore deve aver selezionato il film di interesse.
- **Garanzia di successo**: Il successo della transazione per il pagamento (unitamente alle relative tasse) viene registrato. La prenotazione viene memorizzata e i posti disponibili vengono aggiornati. Viene inviata una ricevuta allo spettatore unitamente al biglietto acquistato.
- **Scenario principale di successo**: Lo spettatore:
    1. Seleziona la data e la fascia oraria desiderata.
    1. Effettua la scelta del posto (o dei posti) da occupare.
    1. Inserisce i dati personali (email, nome, cognome) e il metodo di pagamento.
    1. Autorizza il pagamento.
    1. Ottiene il biglietto e la relativa ricevuta di avvenuto pagamento.
- **Scenari alternativi**:
    1. [UNIMPLEMENTED] Se lo spettatore (o gli spettatori) non ha (hanno) un'età permessa per poter visionare quello specifico film, viene generato un messaggio di errore e impedito l'acquisto.
    1. Se la fascia oraria selezionata dallo spettatore non ha posti liberi viene generato un messaggio di errore e viene impedito l'acquisto.
    1. Se almeno uno dei posti prenotati è stato già acquistato da un altro spettatore contemporaneamente alla fase di scelta dello spettatore corrente viene generato un messaggio di errore e viene impedito l'acquisto.
    1. Se la transazione di pagamento non va a buon fine lo spettatore viene informato e l'acquisto viene annullato.
- **Requisiti speciali**: Il sito web deve essere accessibile tramite le più recenti versioni dei browser principali sul mercato.
- **Varianti tecnologiche e dei dati**: Il sito web fornisce allo spettatore il biglietto e la relativa ricevuta in formato PDF.
- **Frequenza di ripetizione**: A richiesta degli spettatori del cinema.
- **Varie**: Funzionalità aggiuntive estese:
    1. Identificazione automatica del posto o dell'insieme di posti da prenotare (basandosi sulle preferenze dello spettatore, su algoritmi di gestione della frammentazione dei posti in sala...).
    1. Differenti tipi di posto in sala (normale, premium...).
    1. Sconti (per fasce di età, gruppi...).


***

## UC3: Acquisto di uno o più biglietti

- **Portata**: Prenotazione cinema.
- **Livello**: Obiettivo dello spettatore.
- **Attore primario**: Spettatore.
- **Parti interessate**:
    - *Spettatore*: Ha interesse a comprare il biglietto in modo comodo e veloce. Desidera trasparenza sul prezzo e sul processo di pagamento.
    - *Cinema*: Ha interesse a tener traccia dell'avvenuto acquisto e dello stato aggiornato della sala dopo la prenotazione.
    - *Fisco*: Ha interesse a percepire le tasse relative all'acquisto del biglietto.
    - *Gestore dei pagamenti*: Ha interesse a garantire la transazione di acquisto del biglietto e i relativi dettagli di pagamento.
    - *Casa produttrice del film*: Ha interesse a ottenere il profitto relativo alla vendita del biglietto.
- **Precondizioni**: Lo spettatore deve aver selezionato il film di interesse.
- **Garanzia di successo**: Il successo della transazione per il pagamento (unitamente alle relative tasse) viene registrato. La prenotazione viene memorizzata e i posti disponibili vengono aggiornati. Viene inviata una ricevuta allo spettatore unitamente al biglietto acquistato.
- **Scenario principale di successo**: Lo spettatore:
    1. Seleziona la data e la fascia oraria desiderata.
    1. Effettua la scelta del posto (o dei posti) da occupare.
    1. Inserisce i dati personali (email, nome, cognome) e il metodo di pagamento.
    1. Autorizza il pagamento.
    1. Ottiene il biglietto e la relativa ricevuta di avvenuto pagamento.
- **Scenari alternativi**:
    1. [UNIMPLEMENTED] Se lo spettatore (o gli spettatori) non ha (hanno) un'età permessa per poter visionare quello specifico film, viene generato un messaggio di errore e impedito l'acquisto.
    1. Se la fascia oraria selezionata dallo spettatore non ha posti liberi viene generato un messaggio di errore e viene impedito l'acquisto.
    1. Se almeno uno dei posti prenotati è stato già acquistato da un altro spettatore contemporaneamente alla fase di scelta dello spettatore corrente viene generato un messaggio di errore e viene impedito l'acquisto.
    1. Se la transazione di pagamento non va a buon fine lo spettatore viene informato e l'acquisto viene annullato.
- **Requisiti speciali**: Il sito web deve essere accessibile tramite le più recenti versioni dei browser principali sul mercato.
- **Varianti tecnologiche e dei dati**: Il sito web fornisce allo spettatore il biglietto e la relativa ricevuta in formato PDF.
- **Frequenza di ripetizione**: A richiesta degli spettatori del cinema.
- **Varie**: Funzionalità aggiuntive estese:
    1. Identificazione automatica del posto o dell'insieme di posti da prenotare (basandosi sulle preferenze dello spettatore, su algoritmi di gestione della frammentazione dei posti in sala...).
    1. Differenti tipi di posto in sala (normale, premium...).
    1. Sconti (per fasce di età, gruppi...).

***

## UC4: Gestione dei posti nelle sale fisiche da parte del cinema

La procedura di modifica della struttura delle sale è un'operazione rara, siccome è legata a un cambiamento fisico della struttura che ospita il cinema. L'amministratore che vuole modificare la struttura, modifica un file di testo che rappresenta la struttura delle sale.

<!--
L'amministratore dello specifico cinema si autentica. Gli vengono mostrate dal sito web le diverse sale presenti all'interno del "suo" cinema. Egli può inserire nuove sale fisiche, modificare gli attributi di quelle già presenti oppure eliminarle. La caratteristica principale di questo use case riguarda l' inserimento della disposizione dei posti della singola sala su una planimetria standard, eventualmente modificabile (qualora necessario).
-->
***



<!-- USE CASE TITLE LIST:
- UC1: Visualizzare programmazione film (scelta giorno e orario)
  - ci sono posti?
*** 
- UC2: Gestione programmazione da parte del cinema
***
- UC3: Comprare il biglietto (anche cumulativo) (online o in presenza)
      (bisogna tenere traccia degli utenti oppure una volta comprato il biglietto viene dato al cliente e   finisce lì?)
      - login utente / gestione profilo?
      - Gestione pagamenti
***
- ## UC4: Gestione dei posti nelle sale fisiche da parte del cinema (inserimento della disposizione dei posti delle sale su una planimetria modificabile/standard)
***
- ## UC5: Verifica biglietti da parte del cinema (all'ingresso?)
-->