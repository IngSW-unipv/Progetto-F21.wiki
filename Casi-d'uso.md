## UC1: Visualizzazione della programmazione dei film

- **Portata**: Visualizzazione della programmazione dei film
- **Livello**: Obiettivo dello spettatore
- **Attore primario**: Spettatore
- **Parti interessate**:
    - *Spettatore*: Ha interesse a consultare la programmazione dei film.
    - *Cinema*: Ha interesse a mostrare i film che proietta, in modo da attirare spettatori che acquistino biglietti.
- **Garanzia di successo**: Viene mostrato l'elenco dei film che il cinema proietterà.
- **Scenario principale di successo**: Lo spettatore:
    1. Entra nel sito web. La home page contiene le proiezioni in programma per il periodo previsto dal cinema con uno stralcio della sinossi del film. Nell'evenienza può usufruire della barra di ricerca.
    1. Se lo spettatore è interessato ad avere più dettagli sui film, clicca sul film di cui vuole sapere di più. La pagina a cui viene portato è la scheda del film contenente la sinossi completa, il cast, il trailer, la regia, la durata, la valutazione su 5 stelle del film e le proiezioni che sono programmate per il film selezionato.
- **Requisiti speciali**: La visualizzazione delle programmazioni deve essere disponibile sia via web, che tramite interfaccia testuale.
- **Frequenza di ripetizione**: A richiesta degli spettatori del cinema.


***

## UC2: Gestione della programmazione da parte dell'amministratore

La procedura di programmazione delle proiezioni è un operazione a discrezione dell'amministratore (generalmente è settimanale). 
L'amministratore dello specifico cinema si autentica, così può accedere alla programmazione corrente del cinema, tramite interfaccia testuale, e da li aggiungere/togliere proiezioni per i film. Inoltre può modificare il tipo di sconto, che verrà applicato in seguito alle nuove prenotazioni effettuate da uno spettatore.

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
    1. Effettua la scelta del posto (o dei posti) tra quelli disponibili.
    1. Inserisce i dati personali (nome, cognome, email) e dati relativi al pagamento (titolare carta, n. carta, cvv, data scadenza). Inoltre può inserire un coupon.
    1. Inserisce, se presenti, il numero di persone aventi età inferiore o superiore a quella necessaria per ottenere lo sconto.
    1. Conferma il pagamento.
    1. Riceve il biglietto, congiuntamente alla ricevuta, all'indirizzo email precedentemente inserito.
- **Scenari alternativi**:
    1. Se la fascia oraria selezionata dallo spettatore non ha posti liberi lo spettatore non ha modo di prenotare nessun posto, quindi le uniche opzioni che ha sono quelle di cambiare proiezione (che sia solo la data o anche il film) oppure di non comprare nulla e uscire dal sistema.
    1. Se almeno uno dei posti prenotati è stato già acquistato da un altro spettatore contemporaneamente alla fase di scelta dello spettatore corrente viene generato un messaggio di errore, viene impedito l'acquisto e lo spettatore deve reinserire tutti i posti di suo interesse.
    1. Se la transazione di pagamento non va a buon fine lo spettatore viene informato e l'acquisto non viene fatto.
- **Requisiti speciali**: Il sito web deve essere accessibile tramite le più recenti versioni dei browser principali sul mercato.
- **Varianti tecnologiche e dei dati**: Il sito web fornisce allo spettatore il biglietto e la relativa ricevuta in formato PDF.
- **Frequenza di ripetizione**: A richiesta degli spettatori del cinema.
- **Varie**: Funzionalità aggiuntive estese:
    1. Identificazione automatica del posto o dell'insieme di posti da prenotare (basandosi sulle preferenze dello spettatore, su algoritmi di gestione della frammentazione dei posti in sala...). Il requisito di progetto è comunque rispetto, visto che lo spettatore ha la possibilità di scegliere posti adiacenti.
    1. Differenti tipi di posto in sala (normale, premium). 

***

## UC4: Gestione dei posti nelle sale fisiche da parte del cinema

La procedura di modifica della struttura delle sale è un'operazione rara, siccome è legata a un cambiamento fisico della struttura che ospita il cinema. L'amministratore che vuole modificare la struttura, effettua direttamente la modifica sul DB.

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