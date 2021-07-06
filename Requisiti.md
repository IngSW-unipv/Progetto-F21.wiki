## 1. Requisiti funzionali:

<!-- INFO (di cosa consistono questa tipologia di requisiti):
Definizioni di servizi che il sistema deve fornire. Indicano come il sistema dovrebbe reagire a particolari input e come dovrebbe comportarsi (o anche come non dovrebbe) in particolari situazioni.
--> 

Il sistema deve consentire:
* La visualizzazione della programmazione dei film nelle diverse sale.
* La visualizzazione degli spettacoli di un determinato film.
* La visualizzazione dei posti disponibili per una proiezione.
* La prenotazione dei posti per una determinata proiezione da parte dello spettatore.
* La gestione di eventuali problematiche che si possono verificare al momento dell'acquisto del biglietto.
* La possibilità di poter prenotare più posti per una determinata proiezione contemporaneamente.
* La gestione concorrente delle prenotazioni.
* La possibilità di applicare delle politiche di sconto sui biglietti.
* Gestione di coupon emessi dal cinema, utilizzabili una sola volta.
* L'invio via mail della conferma di avvenuta prenotazione e dei relativi biglietti.
* La visualizzazione di proiezioni futuri.
* Di permettere il pagamento di prenotazione co metodi di pagamento non scaduti.
* La programmazione delle proiezioni da parte del gestore eliminando quelle già esistenti o creandone di nuove.
* La scelta da parte del gestore della politica di sconto da applicare per future prenotazioni.

***

## 2. Requisiti non funzionali:

<!-- INFO (di cosa consistono questa tipologia di requisiti):
Vincoli sulle funzioni o servizi offerti dal sistema. Includono vincoli temporali e sul processo di sviluppo e vincoli imposti dagli standard. Si applicano all'intero sistema, non su specifiche funzioni
Essi si dividono in tre categorie:
* Requisiti del prodotto (specificano o limitano il comportamento del software; es.: prestazioni, memoria, affidabilità,...)
* Requisiti organizzativi (requisiti che derivano da caratteristiche interne organizzative del cliente e dello sviluppatore; es: requisiti ambiente di sviluppo, requisiti ambientali, ecc...)
* Requisiti esterni (requisiti che derivano da fattori esterni al sistema; es: requisiti normativi,...)
--> 

> ### _2.1 Requisiti di prodotto:_

* Generare un PDF contenente la conferma del pagamento e le informazioni sulla prenotazione di dimensioni contenute.
* Il sistema deve garantire una persistenza delle informazioni inerenti le prenotazioni (ad esempio se due persone stanno prenotando contemporaneamente, o se per qualche altro motivo la transazione dovesse fallire).


> ### _2.2 Requisiti organizzativi:_

* Sviluppo di una piattaforma _web based_ che consenta di gestire tutte le operazioni descritte nella parte dei requisiti funzionali accessibile dai principali browser.
* Sviluppo di un database che consenta di immagazzinare tutte le informazioni che servono al sistema, per garantire la persistenza dei dati.
* Sfruttare il servizio di posta elettronica (SMTP) per poter inviare una email allo spettatore, contenente la ricevuta dell'avvenuto pagamento e le informazioni relative al suo biglietto.
* Implementare un'interfaccia grafica web basata sull'architettura client/server HTTP. 
* Linguaggi usati: Java, HTML, CSS, JavaScript.
* La documentazione e il codice del progetto sono implementati sulla piattaforma di GitHub.
<!--* "Comunicazione" con i maggiori gestori dei diversi possibili circuiti di pagamento, che lo spettatore può selezionare come metodi di pagamento, al momento dell'acquisto del/dei biglietto/i (es: Nexi, Mastercard, ecc...); 
-->


> ### _2.3 Requisiti esterni:_
<!--*(NON USATA) Gestione del pagamento online con doppia autenticazione: 
   * https://www.agendadigitale.eu/cittadinanza-digitale/pagamenti-digitali/pagamento-online-con-doppia-autenticazione-tutto-quello-che-ce-da-sapere/
-->
* Copyright ( può ricorre qualora si inserissero loghi/immagini all'interno della GUI, o in altri casi)
   * https://www.altalex.com/guide/copyright

***

## 3. Requisiti di dominio: 

<!-- INFO (di cosa consistono questa tipologia di requisiti):
Derivano dal dominio applicativo
* espressi con termini del dominio
* facendo riferimenti a concetti propri del dominio

Sono spesso requisiti specialistici e per essere compresi potrebbero richiedere una formazione specifica nel dominio di riferimento (es. finanziario, aeronautico...)
--> 

* Dimensioni della locandina prefissata di 780x1100.
* Lunghezza minima del codice del coupon emessa dal cinema di 8 caratteri.

<!-- (POTREBBERO ESSERCENE ALTRI DOVUTI ALLO STANDARD USATO PER INSERIRE I DATI NEL DB)
-->


***