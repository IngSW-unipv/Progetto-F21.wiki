## 1. Requisiti funzionali:

<!-- INFO (di cosa consistono questa tipologia di requisiti):
Definizioni di servizi che il sistema deve fornire. Indicano come il sistema dovrebbe reagire a particolari input e come dovrebbe comportarsi (o anche come non dovrebbe) in particolari situazioni.
--> 

Il sistema deve consentire:
* La programmazione delle proiezione dei film nelle diverse sale;
* Mostrare i film disponibili in un determinato cinema, in una specifica data e il numero di posti ancora disponibili;
* La possibilità di aggiungere nuove sale, permettendo di disporre i posti in qualche configurazione specifica;
* La possibilità di mostrare a chi vuole prenotare la partecipazione alla visione di uno specifico film i posti disponibili in quella determinata sala (e quelli già occupati);
* La prenotazione di un determinato evento (trasmissione di un film) da parte di un qualsiasi spettatore;
* La gestione di eventuali problematiche che si possono verificare al momento dell'acquisto del biglietto;
* La possibilità di poter prenotare più posti di una determinata proiezione contemporaneamente (ad esempio una coppia, o una comitiva);  
* La gestione concorrente delle prenotazioni;
* L'eventualità di effettuare sconti su biglietti;
* Gestione di coupon emessi dal cinema, usabili solo una volta; 
* L'invio della ricevuta di avvenuto pagamento e del relativo biglietto per certificare la prenotazione del film;
* Di controllare il biglietto mostrato dallo spettatore, nella data in cui si presenta per visionare il film;
* Di effettuare controlli sulle date (ovviamente: datetime visione del film >= datetime in cui lo spettatore sta acquistando il biglietto per la visione di quello specifico film);  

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

* Generare un PDF contenete le informazioni inerenti la prenotazione (conferma pagamento ed informazioni proiezione film selezionata) che non sia di dimensioni troppo eccessive (nell'ordine di qualche MByte al massimo);
* L'email con le informazioni inerenti l'avvenuto pagamento e l'informazione della proiezione selezionata deve arrivare al diretto interessato (lo spettatore che ha prenotato), entro al massimo 30 minuti;
* Il sistema deve garantire una persistenza delle informazioni inerenti le prenotazioni, in alcuni casi specifici (ad esempio se due persone stanno prenotando contemporaneamente, o se per qualche altro motivo la transazione dovesse fallire).
<!-- (NON SONO REALMENTE IMPLEMENTATI) * Il sistema deve garantire e verificare che le transazioni vadano a buon fine, prima di generare la ricevuta e inviare l'email.
* Implementazione di uno strato di sicurezza che:
   * non consenta l'inserimento di chiavi di identificazione dell'utente che siano troppo minimali/basilari.
   * non consenta che utenti possano ricavare informazioni degli altri utenti.
   * consenta di gestire il pagamento con doppia autenticazione (generalmente avviene tramite telefono/email).
-->

> ### _2.2 Requisiti organizzativi:_

* Sviluppo di una piattaforma _web based_ che consenta di gestire tutte le operazioni descritte nella parte dei requisiti funzionali (questa piattaforma deve poter funzionare sulle versioni più recenti dei principali         browser, es: chrome, safari, firefox, ecc...);
* Sviluppo di un DB che consenta di immagazzinare tutte le informazioni che servono al sistema, per garantire un servizio efficiente;
* Sfruttare il servizio di posta elettronica (SMTP) per poter inviare una email allo spettatore, contenente la ricevuta dell'avvenuto pagamento e le informazioni relative al suo biglietto;
* Sfruttare Jetty come strumento di comunicazione client/server HTTP; 
* Linguaggi usati: JAVA, HTML, CSS, JAVASCRIPT;
* La documentazione e il codice del progetto sono implementati sulla piattaforma di GitHub.
<!--(NE USIAMO SOLO UNO NOI, SENZA DARE LA POSSIBILITA DI SCELTA)* "Comunicazione" con i maggiori gestori dei diversi possibili circuiti di pagamento, che lo spettatore può selezionare come metodi di pagamento, al momento dell'acquisto del/dei biglietto/i (es: Nexi, Mastercard, ecc...); 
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

* Dimensione della locandina prefissata.

<!-- (POTREBBERO ESSERCENE ALTRI DOVUTI ALLO STANDARD USATO PER INSERIRE I DATI NEL DB)
-->


***