# Reti di Calcolatori
Insieme di nodi di elaborazione autonomi connessi tramite un sistema di comunicazione, in grado di interagire con scambio di messaggi.
La **COMUNICAZIONE** ha 5 componenti: **Messaggio,Mittente, Destinatario,Mezzo di trasmissione, Protocollo**.

# Applicazioni
* **User to Resource**: Modello client-server, servizi che consentono all'utente di accedere a risorse remote.
* **User to User**: Modello peer to peer, servizi collaborativi per due o più utenti remoti.
* **Resource to Resource**: Modello multi tier, applicazione distribuita su diversi host che cooperano via rete.

# Qualità comunicazione
Dipende da: 
* **Ampiezza di banda**: velocità di trasmissione dell’info (bit/sec)
* **Throughput**: capacità di trasmissione di un canale (bit/sec)
* **Ritardo(latenza)**: tempo di trasferimento di un bit da un terminale all’altro
* **Jitter**: variazione di una o più caratteristiche di un segnale
* **Affidabilità**: percentuale di bit persi (intolleranza agli errori di trasmissione)
* **Sicurezza**: capacità di opporsi ad accesso non autorizzato

# Struttura fisica della rete
La rete ha nodi terminali dove risiede l’applicazione e di transito di servizio interni alla rete.
Due nodi adiacenti comunicano direttamente mediante canale fisico link che li interconnette. Quelli terminali comunicano mediante un canale virtuale, quelli di transito commutano i dati tra un canale fisico e il successivo.

# Tipologia di rete
* **Link**: canale di comunicazione tra due nodi ha ampiezza di banda e latenza.
* **Path**: catena di link che compone un canale virtuale tra due nodi.
* **Hops**: numero di link da attraversare 
* **Path per link**: per ogni coppia di nodi  esistono uno o più path possibili.
* **Diametro**: è la distanza (hops) tra due nodi più lontani.
* **Grado**: numero massimo di link connessi ad un nodo
* **Scalabilità**: capacità della tipologia di sostenere un numero crescente di nodi

# Modelli di commutazione delle reti

Commutazione di circuito (reti telefoniche):
* viene creato il canale individuando il percorso tra due terminali.
* A causa del tempo necessario per instaurare il circuito esiste un ritardo iniziale.
* I terminali scambiano i dati
* Il canale viene chiuso al termine della comunicazione

# Commutazione di Pacchetto (reti dati) 
* i dati della comunicazione sono frazionati in “pacchetti” con una lunghezza massima stabilita, i pacchetti della stessa comunicazione potrebbero seguire percorsi diversi
* I nodi di transito (router, switch, ..) hanno il compito di instradare ogni pacchetto
* Il destinatario riassembla i pacchetti e ricostruisce il messaggio

# Tipi di canali
* Punto-punto
* Multi-accesso (broadcast)

Un collegamento broadcast consiste in un unico canale a cui sono collegate diverse stazioni; tutte le stazioni possono accedere al canale che viene definito canale multiaccesso o ad accesso casuale.

# Tipi di comunicazione sui canali
* Simplex (monodirezionali, tv)
* Half-duplex (entrambe le direzioni, non contemporaneamente)
* Full-duplex (entrambe le direzioni, contemporaneamente)

# Local Area Network (LAN)

Basata su multi-accesso
Supportano diversi modelli di comunicazione:     
* Unicast (Uno a uno, come le reti punto-punto)     
* Broadcast (Uno a tutti)     
* Multicast (Uno a N, sottoinsieme)
Per realizzare una LAN occorre un canale multi-accesso e un protocollo per la gestione dei messaggi.

RETI LOCALI ETHERNET   
 Tecnologia dominante per le reti LAN

RETI GEOGRAFICHE WAN
Consentono di interconnettere 2 o più dispositivi che sono fisicamente molto distanti tra loro, 

WAN realizzata punto-punto come ADSL tra casa e centrale telefonica

Rete ATM dei providers di telefonia connessione tra 2 sedi remote di un’azienda

# Il modello Iso-Osi
E' basato sul concetto centrale di una architettura a strati.
Ha grandi vantaggi:
	scompone il problema in sotto-problemi posti a diversi livelli, più semplici da trattare
	rende i vari livelli indipendenti, comunicanti mediante una interfaccia standard 
	strati diversi possono essere sviluppati da enti diversi

**ISO-OSI** scompone la comunicazione i  7 stati (o livelli), lo scopo di ciascun strato è quello di fornire servizi agli strati superiori, mascherando come questi servizi sono implementati. I nodi terminali devono avere tutti i livelli implementati, mentre i nodi di transito utilizzano  solo i livelli più bassi.

Il modello OSI non ha dominato la scena per 4 motivi:
* Poca tempestività
* Tecnologia scadente
* Implementazioni carenti
* Incapacità politica

**IL MODELLO ISO OSI RIMANE OGGI UNA TECNICA DI RIFERIMENTO**

è composto da:
* Strato1 fisico
* Strato2 collegamento (link)
* Strato3 Rete
* Strato4 Trasporto
* Strato5 Sessione
* Strato6 Presentazione
* Strato7 Applicazione

# Strato 1: fisico
Trasmette bit “grezzi” sul canale di comunicazione. Deve attivare, mantenere e disattivare la connessione fisica per conto dello strato 2. 

Interconnette due o più nodi adiacenti, il trasferimento avviene con l'utilizzo di un mezzo trasmissivo, su cui i bit vengono codificati trasformandoli in una forma di energia. L'adattatore si occupa di codificare e decodificare i bit.

Ci sono due tipologie di canali ad accesso diretto:
* **Punto-Punto**--> un trasmettitore a un ricevitore
* **Multi-accesso**--> un trasmettitore a n ricevitori

Le **comunicazioni sui canali** possono essere:
* Simplex (un solo calale monodirezionale, esempio TV )
* Half-Duplex (un solo canale per entrambe le direzioni, non contemporaneamente)
* Full-Duplex (Entrambe le direzioni contemporaneamente su un solo canale, oppure
su una coppia di canali simplex)

Inoltre, solo nei canali **Multi-Accesso**:
* Broadcast (Uno a Tutti)
* Multicast (Uno a N, sottoinsieme)

Ci sono tre categorie di mezzi fisici per la realizzazione di un canale:
* **Elettrico**: cavi coassiali di rame (Multi-accesso), doppini telefonici (punto-punto).
* **Ottico**: fibre ottiche (multimodali e monomodali)(punto-punto).
* **Wireless**: onde radio omnidirezionali (multi-accesso), ponti radio(terrestri, satellitari) (punto-punto), satelliti (punto-punto o multi-accesso).

La scelta del mezzo dipende dalle caratteristiche del canale quali:
* **l'attenuazione**: (diminuzione del segnale sulla lunghezza del mezzo, ovvero perdita di energia nel tempo) **determina la massima lunghezza utilizzabile**. Se le frequenze che compongono il segnale subiscono attenuazioni diverse si ha una **distorsione **del segnale.
* la **sensibilità ai disturbi esterni** (quali rumore e disturbo): 
  1. **rumore**, al segnale di potenza S si sovrappone Rumore termico di potenza N, sempre presente dovuto al movimento delle molecole del mezzo
  2. **disturbo**, proveniente da elementi esterni, quando il disturbo proviene da canali adiacenti si parla di **diafonia**. 
* **la velocità di trasmissione**: la **banda passante** è il range di frequenze trasportate dal mezzo trasmissivo. E' determinata dalle caratteristiche fisiche del mezzo, ma può essere limitata in modo
artificioso mediante opportuni “filtri passa banda”. Questo parametro incide sulla velocità massima con cui possiamo spedire bit sul canale (ampiezza di banda, espressa in bit/sec).
* **il ritardo di propagazione** (latenza): Il ritardo (o latenza) con cui un messaggio arriva a destinazione è determinato da:
   1. **Tempo di propagazione**: tempo che impiega un bit a percorrere il mezzo
   2. **Tempo di trasmissione**: tempo che impiega una sequenza di bit ad uscire
dall'interfaccia di rete. Dipende dalla velocità di trasmissione e dal numero di bit.
   3. **Tempo di elaborazione telab** (o inoltro): è introdotto dal nodo di transito ed è dovuto al
processamento software e/o hardware dei dati. Dipende dalle caratteristiche del nodo.
   4. **Tempo di attesa**: è relativo all'attesa nelle code di trasmissione, tipicamente nei nodi di
transito (router). Dipende dal carico della rete ed è trascurabile se la rete è scarica.
   5. **Tempo di riempimento del pacchetto**: se abbiamo un flusso continuo di dati (esempio
applicazioni multimediali real-time) i primi bit inseriti in un pacchetto devono attendere il
completamento del pacchetto prima di essere inviati.
* il costo e la maneggevolezza nell'impiego.

## Codifiche dei bit
Il trasferimento dei bit avviene codificando sul canale due o più simboli. Il numero di simboli trasmessi in un secondo e’ detto **Baud-rate**. 

### Tecniche di codifica:
### 1. Codifica di linea-->trasmissione in banda base
 **Schemi di codifica di linea**
* **NRZ**: dati passati direttamente in uscita, robusto a errori, ma lunghe file di 0 o 1 potrebbero causare perdita di sincronismo.
* **RZ**: più soggetto ad errori, non perde il sincronismo perchè lo stato cambia ad ogni bit.

**RZ E NRZ SONO UTILIZZATE NELLA PCM-->TRASMISSIONE TELEFONICA DIGITALE**

* **NRZ-I**: cambia il simbolo di codifica in corrispondenza del bit 1
* **Manchester**: codifica i bit con le transizioni, ideale per la gestione del sincronismo (nel protocollo Ethernet 10baseT)
* **Manchester differenziale**: combina la codifica Manchester con NRZ-I (1 cambia il simbolo di codifica, 0 lo mantiene invariato).
### Codifiche di linea multi-livello
Se il canale ha un buon rapporto SNR(rapporto segnale/rumore) è possibile aumentare la velocità dei dati utilizzando schemi multi-livello.
* **2B1Q**: utilizza 4 livelli di tensione per codificare 2 bit
* **8B6T**: sequenze di 8 bit sono codificate con sequenze di 6 simboli a 3 stati
* **PAM5**: utilizza 5 livelli di tensione (0V serve per rilevare errori) GigaBit Ethernet 1000baseT utilizza le 4 coppie del cavo UTP cat.5 e invia 125Mbaud (250Mbps)
su ogni coppia.

**Codifiche a blocchi**
Trasforma una parola sorgente di m bit in una parola codice di n bit.
Processo di conversione dei dati digitali in segnali digitali
### 2. Trasmissione in banda passante-->
* **modulazione di una frequenza portante**: la codifica delle onde elettromagnetiche avviene modulando l'ampiezza,la frequenza, la fase di un'onda portante. La più efficiente usata è la fase di QAM, ogni simbolo è determinato da una coppia fase-ampiezza e rappresentato da un punto nel diagramma delle fasi. L'insieme dei punti formano una costellazione (**diagrammi a costellazione**).
* **diffusione di spettro**: Lo spettro delle frequenze assegnate viene suddiviso in più portanti per evitare interferenze **FHSS** o **CDMA**.

Le codifiche in linea sono adatte prevalentemente per Reti Locali, poichè le onde quadre si deformano rapidamente al crescere della distanza, per le lunghe distanze si utilizza la modulazione di un'onda sinusoidale detta portante.

### Trasmissione dei dati
comunicazione seriale-->si utilizza un solo canale, due per una connessione duplex.
I simboli vengono codificati all'interno di intervalli a tempo costante (Clock) che rappresentano il sincronismo condiviso tra trasmettitore e ricevitore.

* **Modalità asincrona**: ogni gruppo di bit e' inviato in modo asincrono (e' possibile l'assenza di segnale tra un gruppo e il successivo); ogni gruppo e' preceduto da una sequenza di bit aggiuntivi
che consentono al destinatario di ricostruire il sincronismo. **Questa e' la modalità utilizzata nelle reti calcolatori**.

* **Modalità sincrona**: Non sono previsti bit di sincronismo. Il segnale di Clock viene inviato parallelamente al canale dei dati, oppure il flusso non viene mai interrotto per non perdere il
sincronismo. Generalmente questo e' possibile solo per connessioni a breve distanza e alta velocità.


# Strato 2: collegamento (Link)
Lo strato di linea deve  
- attivare, mantenere e disattivare la connessione fisica su una linea (link) per conto dello strato 3 
- rendere affidabile il collegamento diretto di un canale fisico

La comunicazione è resa affidabile mediante due funzionalità:
1. **Suddivisione del flusso di dati in "frame" con lunghezza massima fissata**, il frame contiene un payload che viene riempito di dati da trasportare provenienti dal livello superiore. 
2. Per ogni frame è applicato un **meccanismo di rilevazione e correzione degli errori**. 
3. Il livello deve gestire il **controllo di flusso**.
4. Nei canali di multi-accesso si occupa anche **dell'accesso al mezzo trasmissivo**.

## 1 Servizi offerti
* **Senza connessione e senza conferma** 
* **Senza connessione ma con conferma**-->per ogni frame inviato è inviato un frame di conferma
* **Con connessione e con conferma**-->ogni frame ha una numerazione, viene ricevuto una sola volta e riordinato.

## Impacchettamento  
Come delimitare inizio e fine di un frame?

Se i frame hanno dimensione fissa non serve delimitare il frame, se la dimensione è variabile invece occorre una strategia che non può essere solo un intervallo temporale.

I modi sono:
* far precedere ogni frame con il numero di byte del frame, è poco utilizzato poichè un errore di trasmissione da parte del contatore potrebbe mettere fuori sincronismo i frame successivi.
* delimitare il frame con caratteri speciali (**flag**). Se all'interno del frame è presente la stessa sequenza di FLAG. 
  
  Per flussi Byte-Oriented è possibile inserire un byte di escape (**ESC**) prima del flag, il destinatario effettuerà poi l'operazione di destuffing. Oppure si può utilizzare il bit-stuffing: ogni frame inizia e termina con la sequenza 01111110, ogni volta che si incontra la sequenza 11111 (5 uno) viene aggiunto uno 0 per non confondere i destinatari.

## 2 Rilevazione e correzione degli errori
Gli errori si presentano spesso su canali wireless, meno sulle linee ottiche. Possono essere:
* **a bit singolo**
* **a raffica**

Per individuare gli errori si utilizza la **ridondanza**, il mittente attraverso un opportuno algoritmo determina un breve codice (**FCS**), che sarà inviato con il frame. Se il destinatario riapplicando l'algoritmo ottiene una diversa sequenza FCS vuol dire che si è verificato un errore.
Ci sono due strategie possibili:
* **Rilevazione degli errori** (senza correzioni): algoritmi più semplici e FCS più breve, si utilizza su canali affidabili, dove gli errori sono rari ed è conveniente **ritrasmettere **il frame.
* **Rilevazione e correzione degli errori**: algoritmi complessi e maggiore ridondanza nel FCS. Si utilizza in reti poco affidabili, in cui non è possibile ritrasmettere.

La codifica a blocchi è un esempio di algoritmo di rilevazione e correzione dell'errore. Il numero totale di 1 nella sequenza compreso il bit di parità deve essere dispari o pari.

### CRC (Cyclic Redundancy Check)
Un frame di d bit è come una lista di coefficienti di un polinomio D con d termini es: 101 = x^2+x^0

Trasmettitore e ricevitore si mettono d'accordo su un polinomio comune G di r+1 bit detto **generatore** e deve essere un numero primo.
Il **trasmettitore** aggiunge r bit al termine della sequenza in modo che il nuovo frame M (r+d+1) sia divisibile per G.
Il **ricevitore** divide M/G se il resto non è zero si è verificato un errore.

Uno dei vantaggi del CRC è che moduli di codifica e decodifica possono essere facilmente implementati in hardware con componenti poco costosi. **Ethernet **usa CRC-32 riesce a rilevare fino a 32 errori; **HDLC **usa CRC-16; **ATM **usa CRC-8.

**Checksum**

somme di controllo, si sommano in complemento a 1 tutti i dati del messaggio

### Trasmissione affidabile
Servono un insieme di protocolli per gestire i pacchetti con errore rilevato ma non corretto e per gestire un'eccessiva quantità di dati spediti al mittente (**congestione**).

I protocolli possono essere:
1. Per canali senza rumore
   * **Semplice**: il destinatario è sempre pronto a ricevere e gestire i frame ricevuti, i dati arrivano senza errori
   * **Stop-and-wait**: il destinatario ha bisogno di tempo per elaborare i dati ricevuti, prima di inviare il prossimo dato il mittente deve ricevere una conferma (**Ack**) quindi il destinatario se sovraccarico può moderare il tasso di invio dei dati ritardando l'invio di Ack.
2. Per canali con rumore (con numerazione)
   * **Stop-and-wait ARQ (Automatic repeat reQuest)**: il destinatario ha bisogno di tempo per elaborare i dati ricevuti, i frame possono essere danneggiati o perduti. Poichè i frame possono andare perduti viene gestita la numerazione dei frame, i frame danneggiati sono scartati, per gestire la perdita di frame il mittente attiva un timer per ogni frame inviato, se il mittente non riceve un Ack in un certo tempo il frame viene rispedito.
   * **Protocolli a finestra scorrevole**: Il mittente assegna a ogni frame un numero di sequenza, l'indice LFS contiene il numero dell'ultimo frame inviato, l'indice LAR contiene l'indice dell'ultimo Ack ricevuto. SWS è la finestra del trasmettitore. La **finestra del destinatario** specifica i frame che il destinatario può ricevere in quel momento corrisponde allo spazio libero nel buffer del ricevente; la **finestra del mittente** specifica i frame che il mittente può spedire in quel momento, non può superare la finestra del destinatario

      **A**. **Go-back-N ARQ**: Potrebbe accadere che un frame risulti errato quando altri sono già stati inviati, se al destinatario arrivano quindi i frame in disordine (quelli dopo a frame non ancora riscontrati) li scarta, **vengono mantenuti i frame arrivati correttamente, quando scade il timer frame errato/perduto il mittente torna indietro e ricomincia a spedire tutti i frame da quello errato**

      **B**. **ripetizione selettiva ARQ**: i pacchetti successivi a quello errato sono bufferizzati dal ricevente che invia una Nack (non ack). il mittente rispedisce il frame errato, poi il ricevente riscontra il frame errato e tutti i successivi (il ricevente deve mantenere una copia in un buffer dei frame ricevuti fuori ordine).

## Protocollo PPP
Evoluzione di HDLC (protocollo data link bit oriented punto-punto o multi-punto). Il frame PPP aggiunge una intestazione di 6 o 8 byte al payload. I campi **address **e **control **derivano da HDLC e in PPP hanno un valore fisso. Il campo **Protocol **serve per supportare diversi protocolli a livello rete. **FCS** in caso di errori il pacchetto viene scartato senza notifica. In caso di errori viene abbattuta la connessione.

## Reti a circuito virtuale: ATM
Tecnologia che realizza una infrastruttura di rete per trasmissione di dati basata sul mondo della telefonia. I principi base dell'architettura sono adattati a tipi di esigenza:
* **commutazione di pacchetto a circuito virtuale**
* **qualità di servizio**
* **pacchetti di lunghezza fissa di 53 byte**
## Canali broadcast
Il canale può essere assegnato agli utenti in modo statico o dinamico. L'assegnazione del canale per le principali tecnologie LAN è dinamica. 

Se **statico **si utilizzano le tecniche di FDM e TDM suddividendo la capacità trasmissiva del canale in sotto canali di numero e dimensione prestabilite. Ho uno spreco di banda se il numero degli utenti è inferiore al numero di canali, se invece ci sono più utenti che canali alcuni non possono parlare.

Se **dinamica** un singolo canale è diviso in N stazioni e viene utilizzato solo da chi deve inviare un frame. Tutte le stazioni si contendono il canale. Ci sono due **modalità di trasmissione**: **tempo continuo** dove la trasmissione può cominciare a qualsiasi istante; **Slotted** il tempo è diviso in intervalli. Si potrebbero verificare delle **collisioni**. Le stazioni possono verificare lo stato del canale **CS** prima di decidere se iniziare la trasmissione. Alcuni protocolli verificano lo stato del canale anche durante la trasmissione per individuare eventuali collisioni **CD** .
Il protocollo che gestisce tempi di trasmissione e collisioni è detto ad **accesso multiplo MA**

### ALOHA
Primo protocollo Multiple Access (MA).
* Aloha puro: Ogni terminale invia frame senza accordo con gli altri MA. L'assenza di conferma è considerata una collisione con gli altri trasmettitori, il frame viene quindi ritrasmesso dopo un intervallo casuale di tempo. Tempo di backoff. In caso di collisione quindi viene utilizzato l'algoritmo di backoff, questo determina un tempo di attesa prima di riprovare. L'algoritmo più utilizzato è **l'esponenziale binario**: dopo n collisioni consecutive si attende un numero di slot random tra 0 e 2^n-1. n è massimo uguale a 10. I frame nell'aloha puro hanno una lunghezza costante. Il tempo di vulnerabilità è 2T essendo T il tempo necessario per trasmettere un frame.

* **Slotted Aloha**: il tempo è diviso in intervalli discreti, le trasmissioni possono iniziare solo all'inizio di un intervallo. Una speciale stazione emette un segnale all'inizio di ogni intervallo per sincronizzare i trasmettitori. Il tempo di vulnerabilità è T.

**Aloha Throughput**: Qualunque siano i pacchetti trasmessi nel tempo T(G), la capacità di trasporto (S) è G volte la probabilità P0 (trasmissione con successo nel tempo di vulnerabilità) S=GP0. 
### Throughput
* **CSMA**: migliora le prestazioni aggiungendo l’ascolto del canale, se il canale è occupato pospone la trasmissione. Il numero di collisione è molto ridotto.

**CSMA 1 persistente**: se il canale è libero inizia la trasmissione altrimenti attende che si liberi prima di ritentare. E' detto 1-persistente perché trasmette con probabilità 1 quando il canale è libero. Problema: in caso di alto traffico è probabile che 2 nodi in attesa entrino in collisione.

**CSMA non persistente**: se il canale è libero inizia la trasmissione altrimenti attende un tempo casuale prima di ritentare (anche in assenza di collisioni). Diminuisce la probabilità di collisione poiché è improbabile che 2 stazioni aspettino lo stesso tempo, ma aumenta il ritardo di trasmissione.

**CSMA p persistente**: Si applica ai canali divisi in intervalli temporali. Se il canale è libero la trasmissione avviene con probabilità p e viene rimandata nell’intervallo successivo con probabilità 1-p. Se anche questo è libero la trasmissione avviene con probabilità p e così via. Se il canale è occupato si comporta come se ci fosse stata una collisione: parte un algoritmo di Backoff (generalmente l'attesa è proporzionale al numero di collisioni consecutive). Al crescere di p diminuisce il ritardo, ma aumenta la probabilità di collisione.

* **CSMA/CD**: chi spedisce rimane in ascolto del canale anche durante la trasmissione, in caso di collisione la trasmissione viene interrotta, riducendo il tempo di vulnerabilità e il mittente riesce a capire se il frame è stato inviato correttamente. Se T è il tempo di propagazione del cavo, il massimo ritardo nell’individuare una collisione è 2T.

* **CSMA/CA**: Il trasmettitore incita il ricevitore(con frame RTS) a trasmettere un piccolo frame CTS, in modo che le stazioni che si trovano alla sua portata evitino di inviare dati. Le stazioni che ricevono RTS e CTS attivano un Carrier Sense Virtuale detto NAV (Network Allocation Vector), questo è un contatore che viene decrementato e rappresenta il tempo in cui il trasmettitore è abilitato ad inviare dati. Il ricevitore invia un pacchetto ACK dopo ogni Frame ricevuto con successo. Eventuali collisioni di pacchetti RTS sono comunque possibili e sono gestite con il protocollo CSMA. 

La stazione che deve trasmettere (A) valuta se il mezzo è libero consultando sia NAV che il mezzo reale. Se il canale è considerato libero emette un **RTS **altrimenti avvia la procedura di** Backoff Esponenziale Binario**. Quando il ricevente (B) riceve l’RTS risponde con un **CTS**. Se A non riceve il CTS di B avvia la procedura di **Backoff con tempo raddoppiato**, altrimenti inizia la trasmissione. Se dopo l'invio del dato A non riceve un ACK entro un tempo stabilito deve ripetere la procedura.

### Dominio di collisioni e dominio broadcast
Si chiama dominio di collisione l'insieme di nodi che concorrono per accedere allo stesso mezzo trasmissivo. E' detto dominio broadcast l'insieme di nodi che possono comunicare direttamente, senza dover risalire al livello rete. Questi due nodi possono non coincidere a causa dei bridge che separano i domini di collisione ma non quelli broadcast.

### Protocolli WAN wireless
Dominio di collisione non  è nettamente definito. Problema del nodo nascosto: B trasmette a C ma D non sente il segnale di B e trasmette contemporaneamente a C. Problema del nodo esposto: B trasmette ad A D vuole trasmettere a C ma non lo fa perchè crede erroneamente di creare collisione.

## BACKUP
### Distanza di Hamming 
La distanza di hamming tra due parole della stessa lunghezza è il numero minimo di differenza tra bit nella stessa posizione. Dato un insieme di parole la distanza di Hamming minima **dmin **è il più piccolo valore fra le distanze di Hamming tra tutte le possibili coppie.

### HDLC
e’ un protocollo Data-Link per connessioni punto-punto o multi-punto. L'indirizzamento degli slaves e' gestito con il campo **address **(non e’ utilizzato per connessioni punto-punto). Il **Control **può essere di 3 tipi a seconda del tipo di pacchetto. Il campo Data può contenere qualunque tipo di informazione e può avere lunghezza arbitraria, entro un massimo denominato Maximum Transfer Unit (**MTU**).

#### Il campo Control
Il formato **Information** è usato per la modalità connessa; Il formato **Supervisor** è utilizzato in associazione alla modalità connessa per trasportare informazioni di controllo; Il formato **UnNumbered** è utilizzato per modalità non connessa o messaggi di servizio.

### PPPoE
Consente di incapsulare PPP in frame Ethernet, questi protocolli consentono di creare una concatenazione PPP tra PC e provider che consente le negoziazioni NCP. Sono fornite le funzionalità di autenticazione, cifratura e compressione.

### Protocolli senza collisione
**A prenotazione**: prima di spedire la stazione prenota il canale, il tempo è diviso in intervalliognuno preceduto da un frame di prenotazione.
**A token**: le stazioni sono organizzate in circolo e si fa circolare un Token, chi ha il token è abilitato alla trasmissione.
**Polling**: una stazione denominata Master coordina l'utilizzo abilitando a turno le stazioni.


# Strato 3: Rete (Network)
Scopo dello strato di rete è di far giungere le unità di informazione, dette pacchetti (packets), al destinatario determinando il percorso (path) attraverso la rete. Nelle reti di calcolatori si usa la commutazione di pacchetto e **la funzione svolta dallo strato 3 viene detta routing**. Per individuare i destinatari: è necessario uno schema di indirizzi. Il protocollo IP (v. 4) assegna ad ogni interfaccia di rete un indirizzo a 32 bit (4 byte) chiamato indirizzo logico.


# Strato 4: Trasporto
Scopo dello strato di trasporto è **fornire un canale sicuro end-to-end (tra un processo mittente e un processo destinatario)**, svincolando gli strati superiori (applicativo) da tutti i problemi di rete. 

Servizi offerti:
* **Pacchettizzazione **(fragmenting/reassembling): il flusso di dati da spedire viene
frazionato in Segmenti che diventano il Payload (carico utile) del pacchetti di livello rete.
* **Multiplexing/demultiplexing**: Ad ogni applicazione verrà associato un numero di porta
univoco sul nodo, in modo da distinguere i pacchetti provenienti dallo stato inferiore e
dirottarli sull'applicazione corretta.

Diversi tipi di servizio, in base alle necessita':
* **Connection-Less**, fornito dal protocollo UDP. Senza garanzia di ricevimento, senza
riscontro, utilizzato da applicazioni che devono scambiarsi rapidamente brevi messaggi.
* **Connection-Oriented**, fornita dal protocollo TCP in cui viene attivato un canale
virtuale tra le due parti. Il TCP fornisce la garanzia di consegna senza errori e il controllo
del flusso.

**API**: Le applicazioni del nodo potranno essere implementate per mezzo di una
opportuna libreria di API, scegliendo il tipo di servizio piu' adatto alle proprie esigenze.

# Strato 5: Sessione
Suddivide il dialogo fra le applicazioni in unità logiche (dette sessioni). Una sessione deve essere individuata, eventualmente interrotta e ripresa per fare fronte a vari eventi catastrofici: perdita di dati, caduta della linea, momentaneo crash di uno dei due interlocutori.

# Strato 6: Presentazione
Adatta il formato dei dati usato dai due interlocutori preservandone il significato. La descrizione del tipo di dati usati per una applicazione e del loro formato si dice una sintassi. Ogni interlocutore ha una sua Sintassi locale per la rappresentazione dei dati e durante il dialogo bisogna **concordare una Sintassi di trasferimento**.

# Strato 7: Applicazione
Lo strato di Applicazione è l’utente della rete di calcolatori e pertanto non deve offrire servizi a nessuno. Rappresenta il **programma applicativo (Applicazione) che per svolgere i suoi compiti ha bisogno di comunicare con altre applicazioni remote**.

# Standardizzazione delle reti
I principali sono:
* **ITU** (International Telecommunication Union) ha il compito di standardizzare le
telecomunicazioni, principalmente telefoniche. ITU-T è un settore di ITU che si occupa di
telefonia e scambio dati.
* **ISO** (International Standard Organization) definisce standard per una vasta gamma di
argomenti. Sono stati emanati più di 17000 standard, incluso lo standard OSI (Open
System Interconnect).
* **IEEE** (Institute of Electrical and Electronics Engineers) è il principale ente
professionale del mondo. Pubblica periodici, organizza conferenze e emana standard nel
campo dell'ingegneria elettrica e dei computers. Il comitato IEEE 802 ha standardizzato
molti tipi di LAN.
* **ISoc** (Intenet Society) è nata nel 1992 su iniziativa di Vint Cerf and Bob Kahn per
governare la crescita di internet. Gli standard sono emanati da IETF (Intenet Engineer
Task Force) attraverso gli RFC (Request For Comment).
* **W3C** (World Wide Web Consortium) è un consorzio industriale guidato da Tim
BernesLee (creatore del Web) che sviluppa protocolli e linee guida per la crescita a
lungo termine del Web (HTTP, HTML, privacy, ecc. )

Calcolo attenuazione: 
10 〖log〗_10  ricevente/trasmittente

#Il sistema telefonico
PSTN è una rete specializzata per la trasmissione di uno specifico tipo di dato: **la voce analogica**.
Il sistema telefonico è basato su canali con ampiezza di 4kHz, il collegamento tra la casa e la centralina Telecom è detto **ultimo miglio**. Le interconnessioni tra le centrali di commutazione avvengono grazie a multiplexing di più canali con tecniche FDM e TDM.

## PCM
Per la conversione digitale si utilizza la tecnica di campionamento PCM. Ogni campionamento avviene su 8 bit di dati. PCM definisce la codifica per la trasmissione che può essere Return-to-Zero RZ o Non-RZ NRZ.

## Modem, ISDN, xDSL
La rete telefonica con canali tradizionali da 4 KHz è stata utilizzata a lungo come canale per trasmissione a distanza di dati fino a 56 Kbit/s mediante i **Modem**:
i bit venivano codificati con segnali assimilabili alla voce umana. Una rete telefonica a TDM gestisce canali digitali da 64Kbit/s che con ISDN vengono portati fino in casa dell’utente.

Per poter fornire una maggiore ampiezza di canale senza modificare il cablaggio delle
case è stato introdotta la tecnologia **xDSL**. Sfrutta la banda dei cavi in categoria 3.
Il segnale domestico non viene filtrato a 4 KHz, ma a 1.1MHz.

La banda da 1.1 MHz è utilizzata con tecnica OFDM.

## ADSL
è un utilizzo specifico di xDSL, pensando per l'home computing.
* **ADSL2**: migliora le prestazioni attraverso una diversa codifica con una maggiore efficienza.
* **ADSL2+**: utilizza una banda doppia
L'ultimo miglio in rame limita le prestazioni ADSL, sta venendo sostituito con le fibre ottiche
* FttH fiber to home 1 Gb/s
* FttC fiber to the cabinet 100 Mb/s
## Sistema telefonico mobile
### 1G
I segnali vocali analogici (3kHz) vengono modulati in frequenza e inseriti in canali di 30 kHz gestiti con il metodo FDMA. Ogni area geografica è divisa in celle di 10/20 Km di diametro, le celle sono organizzate in nuclei di 7 con frequenze diverse. Due celle con le stesse frequenze sono distanziate da 2 celle diverse.

### 2G
**D-AMPS**

utilizza gli stessi canali del 1G più nuove frequenze a 1.9 GHz. Ogni coppia di frequenze da 30KHz viene
condivisa da 3 utenti contemporaneamente in divisione di tempo (TDM). Sulla coppia di frequenze vengono inviati 25 frame al secondo (40ms) e ogni frame è diviso in 6 slot temporali in cui vengono alternati in TDM i 3 flussi digitali che vengono modulati con QPSK (modulazione di fase). D-AMPS utilizza quindi multiplexing TDM entro un multiplexing FDM.

**GSM**
utilizza FDM e TDM

### 2.5G
* **GPRS**: velocità 171Kbps, è una sovrastruttura sopra D-AMPS e GSM per trasportare pacchetti IP raggruppando più slot.
* **EDGE** fino a 473,6 Kbps teorici
### 3G
UMTS e HSDPA-->successore di terza generazione del GSM di cui utilizza l'infrastruttura, la sua tecnologia di trasmissione è W-CDMA.

**CDMA**-->è una tecnica a diffusione dello spettro che permette di raggiungere velocità di trasmissione per utente, superiori rispetto alla tecnica di accesso mista TDMA/FDMA

### 4G
**LTE ** (Long Term Evolution) è la nuova generazione per i sistemi di accesso mobile a
banda larga.
Nel 2010 ITU ha autorizzato l'utilizzo della denominazione 4G per le tecnologie LTE
- Utilizzo della modulazione OFDM (QPSK, 16QAM, 64QAM) per il downlink e
Single-Carrier FDMA per l'uplink (al posto del W-CDMA dell'UMTS);
- utilizzo di un minimo di 1,25 MHz ed un massimo di 20 MHz per ciascun utente.


# Ethernet
## Standard IEEE 802
L'IEEE è un' organizzazione professionale con scopo di ricerche e applicazioni in elettronica e informatica e altri campi ingegneristici. Separa le funzionalità del livello Data-link in 2 sottolivelli distinti: 
* **MAC**: gestisce l'accesso al mezzo mediante protocolli ad Accesso Multiplo.
* **LLC**: aggiunge un'intestazione contenente la codifica del protocollo che ha generato il frame a cui è destinato, numero di sequenza e Acknowledge, operando in 3 modalità: datagramma inaffidabile, datagramma con Ack, servizio affidabile orientato alle connessioni.

## Media Access Control MAC 
è la tecnologia dominante per le LAN, i terminatori connessi alla fine del segmento assorbono il segnale e impediscono che rimbalzi e interferisca con altri segnali.

## Ethernet/IEEE802.3
Servizio di invio di frame senza connessione e senza riscontro. servizio inaffidabile: se il ricevente rivela un errore di trasmissione scarta il pacchetto. Eventuali servizi di connessione e ritrasmissione sono demandati a livelli superiori, questo rende Ethernet più veloce.

## Il protocollo
CSMA/CD 1-persistente con algoritmo di Backoff esponenziale binario. 

* Se il canale è libero trasmette il frame, mentre lo fa **ascolta il canale**, se non ci sono segnali diversi il frame viene **spedito**, altrimenti **arresta **immediatamente la trasmissione, **invia un segnale di disturbo**, poi entra nella **fase di attesa esponenziale** prima di riprovare.

* Se il canale è occupato aspetta.

## Ethernet: codifica Manchester
Opera in banda base del livello fisico, occupa una banda doppia rispetto alla codifica binaria. La **codifica Manchester Differenziale** è più complessa ma offre una maggiore immunità ai rumori.

## Ethernet: Formato del Frame
* Il campo **Preambolo** contiene 7 o 8 sequenze, un'onda quadra che consente al ricevitore di sincronizzarsi.  
* **SoF** indica l'inizio di un frame gli ultimi due bit a 1 indicano che il prossimo bit sarà il primo frame.
* Il campo **Type/Length** contiene il codice del protocollo di livello superiore che ha generato il frame, nello standard IEEE802.3 il campo Type è sostituito dal campo Length.
* Il campo **DATA** contiene il PDU dei livelli superiori
* Il campo FCS contiene il valore di CRC-32

## Evoluzione dello standard
* **Ethernet**: Digital Intel e Xerox rilasciano le specifiche di Ethernet 2.0 che rappresenta lo standard “De Facto” per le reti locali. Topologia a Bus su cavo coassiale a 10Mb/s. Non ha bisogno di apparati di rete, ma e' impossibile la gestione centralizzata.

* **IEEE802.3**: Ethernet diventa un standard “Ufficiale” con il nome di IEEE802.3 10Base-T utilizza la codifica Manchester con un clock a 20MHz su doppino (cat 3 o 5). Si usano 2 doppini per per avere una connessione full duplex. La connessione full-duplex raddoppia la capacità trasmissiva (20Mbps). Il doppino è un canale punto-punto, quindi è necessaria una topologia a stella con un apparato concentratore (HUB).

* **IEEE802.3u**: Stesso formato di pacchetto, interfacce e regole di 10baseT, ma 10 volte più veloce.

* **IEEE802.3z**: 1000baseCX Poiché il frame minimo (di 64 byte) può essere trasmesso 100 volte più velocemente rispetto a Ethernet standard la massima distanza con CSMA/CD diventerebbe 25 metri (praticamente inutilizzato). 

### Indirizzi Ethernet
Gli indirizzi ethernet sono di 6 byte, l'indirizzo è scritto nel firmware del controller di rete dal produttore è unico, i primi 3 byte identificano il Vendor. Negli indirizzi Unicast il primo byte è pari=0, negli indirizzi Multicast il primo byte è dispari=1.

Un adattatore Ethernet accetta i pacchetti nei seguenti casi: tutti i frame se sono broadcast oppure se l'interfaccia è configurata in modo promiscuo, i frame Unicast indirizzati all'interfaccia o di un particolare indirizzo multicast se l'interfaccia è stata configurata opportunamente. 

La **massima dimensione** di dati trasportabili da un servizio Data-link è detta MTU, l'MTU di ethernet è di 1500 Byte; la **minima dimensione** di un frame è di 64 byte; la **durata minima** di un frame è 51,2 us e rappresenta lo **Slot time**.

## Gigabit Ethernet full duplex e half duplex
### Modalità FullDuplex
Utilizza Ethernet switch che bufferizza i frame in modo da eliminare le collisioni e il limite sulla durata minima del pacchetto, la lunghezza massima del cavo è determinata dall'attenuazione del segnale
### Modalità HalfDuplex
Usata per mantenere la compatibilità con il protocollo CSMA/CD delle versioni precedenti; per risolvere il problema del rilevamento della collisione sono introdotte 2 estensioni:
* **carrier extension**: per aumentare il padding portando il frame minimo a 512 byte
* **frame bursting**: per aggregare più frame di spedizione e raggiungere 512 byte

## Evoluzione dello standard 10GbE
è solo switched full duplex, CDMA/CD non è utilizzato

## Ethernet Repeater
il repeater è un nodo di transito che agisce a livello fisico connettendo 2 o più segmenti ethernet, i bit ricevuti da un'interfaccia sono generati e replicati sulle altre. Ethernet stabilisce un massimo  di 4 repeater in una rete con massimo 2.5 km.

## Ethernet Hub
è un repeater con 2 o più interfacce ethernet, consente di utilizzare canali punto-punto, estende sia il dominio di collisione che il dominio broadcast.

## Il bridge
lavora nel livello data-link
* **filtering**: a differenza dell'HUB ritrasmette solo i pacchetti che devono transitare da una LAN a un altra e i broadcast. In questo modo sono separati i domini di collisione (non i domini broadcast).

* **l'instradamento (forwarding)**: avviene in base alla tabella bridge in cui sono indicati gli indirizzi MAC dietro ad ogni interfaccia.

### Autoapprendimento
All'accensione la tabella bridge è vuota, all'arrivo di un frame l'indirizzo del mittente è scritto nella tabella (associato a provenienza e tempo attuale). Se l'indirizzo di destinazione non è presente in tabella il frame è inoltrato su tutte le interfacce tranne quella di provenienza (**flooding**) altrimenti è inoltrata all'interfaccia indicata in tabella. Il bridge si occupa anche di cancellare un indirizzo della tabella se non riceve alcun frame con quell'indirizzo di provenienza per un certo tempo (**tempo di invecchiamento**).
### Bridge remoti
Sono utilizzati per collegare 2 o più LAN, se le LAN sono remote i bridge sono collegati mediante linee punto punto, sono utilizzati quindi protocolli punto punto, al suo interno è incapsulato il frame MAC o viene usata la linea punto-punto direttamente con protocollo MAC. Il bridge non cambia gli indirizzi fisici del frame.
Se l'MTU è troppo piccolo i bridge devono eliminare il frame

Sicurezza: Se la LAN di sicurezza è cifrata il bridge deve decifrare prima di inoltrare.

## Ethernet commutata gli switch
è un commutatore di frame a livello 2, i frame che riceve sono smistati solo sull'interfaccia dove è attestato il destinatario, sono come dei bridge, ma ad alte prestazioni e con interfacce multiple. I suoi vantaggi sono: 
* aumento del throughput sotto carico
* ogni connessione può essere full duplex
* security: sull'interfaccia di un terminale non transitano frame di altre connessioni
* i segmenti diventano domini di collisione separati o privi di collisioni.

### Tecnologie switch
Gli switch hanno una tabella con associazioni MAC-interfaccia. La tabella è costruita leggendo gli indirizzi del frame che la attraversano. Se il mittente di un frame non è in tabella viene inserito. se il destinatario non è in tabella o è broadcast il frame è inviato a tutti.

Esistono 2 tipi di switch
* **Store-and-forward**: il frame è ricevuto interamente e poi ritrasmesso. consente l'utilizzo di velocità eterogenee, non ci sono collisioni.
* **Cut-Through**: l'indirizzo di destinazione è analizzato quando il frame sta entrando nello switch. Se il link di uscita è libero il frame è instradato sull'interfaccia di uscita senza bufferizzazione. Tempi di latenza bassi ma vengono inoltrati anche frame corrotti e si estende il dominio di collisione.

## Spanning tree
In una LAN composta da Bridge e Switch possiamo avere una topologia magliata per 2 motivi:
* progetto di ridondanza per garantire percorsi alternativi in caso di guasti
* errore di configurazione
Un grafo connesso con archi pesati non orientati viene reso aciclico, isolando in modo opportuno alcuni archi. Viene determinato un albero ricoprente **spanning tree** sopra il grafo. L'algoritmo che determina l'albero isola poi gli archi eccedenti nelle LAN **spanning tree protocol SPT**

### Spanning tree protocol
Funzionalità:
* deve avvenire nel più breve tempo possibile
* deve introdurre un overhead limitato
* deve essere flessibile, deve poter ammettere che un bridge venga aggiunto successivamente a una rete configurata senza che sia indispensabile riconfigurare tutta la rete. Il protocollo si basa su uno scambio di frame **BPDU** tra i bridge del dominio di broadcast.

Ci sono 3 tipi di BPDU:
* **Configuration BPDU** usati per il calcolo della configurazione del protocollo
* **Topology Change Notification** usato per annunciare un cambiamento della topologia
* **Topology Change Notification Ack** usato per annunciare un cambiamento della topologia

### Algoritmo di spanning tree protocol
Passi:
* selezione del **Root-Bridge**: ogni bridge ha un proprio identificativo ID che spedisce in multicast in modo che tutti i bridge appiano chi è il bridge con ID più piccolo, il quale diventa la radice dell'albero.
* selezione della **Root-Port**: per ogni bridge si seleziona la porta più conveniente per interconnetterlo al root
* selezione del **Designated-bridge**: per ogni LAN si sceglie quale bridge è designato ad interconnetterla con il root, si usa la Designated port come porta, al termine di queste azioni lo spanning procede alla messa in **stato di blocking** per tutte le porte non Root-port o designated-port.

# LAN virtuali VLAN
Sfruttano la capacità di inoltro intelligente degli switch e permettono di costruire su un'unica infrastruttura fisica più LAN logicamente separate.
I suoi vantaggi sono i seguenti:
* Limitano il traffico broadcast nella singola VLAN
* permettono la progettazione logica della rete indipendentemente dalla posizione delle stazioni
* aumentano la sicurezza della rete, confinando il traffico interno di ogni VLAN alle sole stazioni appartenenti a essa.

## Criteri di appartenenza delle VLAN
I VLAN-Switch sono Switch che supportano la gestione VLAN mediante opportune tabelle di configurazione in cui sono elencate le VLAN disponibili e le porte associate. 

Ad una porta possono essere associate piu’ VLAN (se dietro la porta c’è un HUB o uno Switch). Le trame che attraversano diversi Switch devono essere etichettate per una corretta gestione. Occorre quindi una modifica dell’header del Frame per far posto all’etichetta VLAN. 
Il primo Switch che tocca il Frame aggiunge l’etichetta e l’ultimo sul percorso la rimuove.
802.1Q è lo standard proposto nel 1998 da IEEE per la modifica del Frame Ethernet.

L'appartenenza a un host ad una VLAN è definita secondo i seguenti criteri:
* **Porte**: ciascuna porta di uno switch è configurata per appartenere a una VLAN
* **Autenticazione**: diversi apparati possono essere assegnati automaticamente ad una VLAN sulla base di criteri di autenticazione
* **Protocollo**: I pacchetti IP possono appartenere ad una VLAN diversa da quella usata dai pacchetti IPX.

# Backup
## Sottolivello LLC
è una versione semplificata di HDLC, il livello è opzionale e serve a fornire alcuni servizi a livello di rete:
* consente di inserire a livello 2 il tipo di protocollo di rete per agevolare il demultiplexing.
* fornisce a livello 3 alcuni servizi: LLC type1 senza connessione e senza riscontro; LLC type2 con connessione; LLC type3 senza connessione ma con riscontro.
### Servizi LLC
I SAP (Service Access point) di LLc sono grandi un byte e sono previste 63 codifiche utili per indicare quale protocollo di livello superiore ha originato il pacchetto.
## Stato delle porte Bridge
Le porte possono essere attive o passive, se attive possono essere in uno di questi stati:
* **Listening**: La porta si prepara a partecipare alla ritrasmissione dei pacchetti, il processo di **forwarding **scarta tutti i pacchetti ricevuti. Il processo di **learning **non aggiunge nuove informazioni alla tabella di instradamento. La porta abbandona questo stato allo scadere del forward delay time per passare allo stato di **learning**.
* **Learning**:La porta si prepara a partecipare alla ritrasmissione dei pacchetti. Il processo di **forwarding **scarta tutti i pacchetti ricevuti ma il processo di **learning **aggiunge le informazioni ricevute alla tabella di instradamento. La porta abbandona questo stato allo scadere del forward delay time per passare allo stato di **forwarding**.
* **Forwarding**: La porta partecipa alla ritrasmissione dei pacchetti. Il processo di **forwarding** può inoltrare i pacchetti ricevuti ed il processo di **learning ** aggiunge le informazioni ricevute alla tabella di instradamento.
* **Blocking**: La porta NON partecipa alla ritrasmissione dei pacchetti. Il processo di **forwarding ** scarta tutti i pacchetti ricevuti. **Una porta entra in questo stato quando riceve l'informazione che un'altra porta è la designated port per la LAN a cui è connessa**.
## STP modifica della topologia
durante una sua attività il bridge può accorgersi che una topologia è stata modificata, senza che altri bridge se ne accorgano. Questo causa la presenza di loop nella topologia dell'albero con duplicazione di pacchetti. In questo caso il bridge trasmette sulla root port una **topology change notification** per avvertire il root bridge. Il root risponderà con una BPDU in cui il flag TC è a 1. La TCN verrà ritrasmessa fino a quando il designated bridge della LAN non porrà a 1 il flag TCA nella configuration BPDU.
### Parametri del protocollo STP
il gestore della LAN può controllare la formazione delle topologie attive intervenendo su parametri Bridge ID, Port Priority e Path Cost.
* **Bridge ID**: Si assegna ai bridge/switch a livello di management un valore di priorità di 2 byte che aggiunto all'indirizzo MAC di 6 byte compone un identificativo univoco il bridge ID.
* **path cost**: a ogni porta è assegnato un path cost che può essere configurato da management e **indica il costo di attraversamento di quella porta**.
* **Port priority**: per ogni bridge e per ogni porta del bridge è definito il **root path cost** (è il costo totale di percorso per raggiungere il root bridge). con questo parametro si sceglie quale sia il **root port**, e tra le root port del bridge che si collegano su una LAN la **designated port**.
### Avvio STP
I bridge al momento dell'accensione cominciano a trasmettere le **Configuration BPDU**, quando ne ricevono una confrontano i bridge ID con il proprio, nel caso sia maggiore smettono di trasmettere. In questo modo si elegge il **root bridge** quello con identificativo minore. Un bridge in questo stadio riceve i pacchetti di configurazione del root bridge da tutte le porte ed eleggerà la sua root port confrontando i valori del root path cost.

Le altre porte sono ancora in stato di listening. Quando da una porta riceve una BPDU maggiore , con parametri quali: root path cost, bridge identifier, port identifier maggiori rispetto a BPDU ricevuta in precedenza il bridge metterà in stato di blocking tale porta. Infine le porte prescelte sono messe in stato di forwarding.

* Le BPDU sono pacchetti aventi come DSAP l'indirizzo di Bridge Group Access (indirizzo multicast per tutti i bridge presenti sulla LAN). La trama contenente l'SSAP è riservata al Configuration Message. 
* **Root Identifier** identificatore del root bridge
* **Root path cost** costo totale per raggiungere il root
* **bridge identifier** identificatore del bridge che ha trasmesso BPDU
* **port identifier** identificatore della port da cui è stata trasmessa la BPDU

### Formato dei pacchetti
* **Message Age**: tempo trascorso dalla generazione della BPDU
* **Max Age**: se message age supera questo limite la BPDU viene scartata.
* **Hello Time**: tempo che intercorre fra la generazione di due BPDU
* **Forward Delay**: tempo di permanenza nello stato di listening prima di passare allo stato di learning e nello stato di learning prima di passare allo stato forwarding.
* **Topology Change (TC)**: flag impostato dal root bridge in tutte le BPDU generate in seguito a ricezione di un Topology Change Notification BPDU o in seguito a un cambiamento di topologia.
* **Topology Change Acknowledgment (TCA)**: flag messo a uno dal designated bridge della LAN in seguito a ricezione di una TCN BPDU.

# Wireless
* LAN (Local Area Network) wifi
* MAN (Metropolitan Area Network) entro i limiti urbani
* PAN (Personal area network) entro i 10 metri

Due modalità di utilizzo:
* Ogni client è associato a una stazione base(Bridge)-->Infrastruttura
* rete di computers associati tra loro-->reti ad hoc

## Wireless LAN
Le LAN wireless hanno prestazioni minori rispetto alle LAN wired, non sono quindi alternative ma coprono nuove esigenze. Il throughput è condiviso siccome il canale è multi-accesso
### Lo strato fisico di 802.11
Con velocità limitata, 3 tecniche:
* Infrarosso
* Frequency Hopping Spread Spectrum (FHSS)
* Direct Sequence Spred Spectrum (DSSS)
### Lo strato fisico 802.11b
Usa la tecnica di modulazione HighRate-DSSS con schema di modulazione Completary Code Keying CCK. La velocità di 11Mb/s dichiarata è dimezzata dall'overhead introdotto dal protocollo MAC CSMA/CA. Lo spettro è suddiviso in 14 canali parzialmente sovrapposti, per evitare interferenze sono utilizzati 2 gruppi di canali.
### Lo strato fisico 802.11a
Per la codifica si utilizza la tecnica OFDM (Orthogonal Frequency-Division Multiplexing). Ogni canale da 20MHz è suddiviso in 52 portanti da 300KHz. La trasmissione ortogonale consente di ridurre l'interferenza tra canali adiacenti parzialmente sovrapposti. Utilizza 8 canali da 20MHz attorno a 5.2GHz raggiungendo una velocità di 54Mb/s.
### Lo strato fisico 802.11g
utilizza la frequenza di 802.11b, con cui è backward-compatible, e la modulazione OFDM su 52 portanti come 802.11a, ma utilizza i 14 canali da 22MHz attorno a 2.4GHz di 802.11b.
### Lo strato fisico 802.11n
Opera a 2.4 e 5.4 Ghz con canali raddoppiati utilizza OFDM con modulazione 64QAM. Miglioramenti grazie alla tecnologia MIMO (Multiple Input Multiple Output) 4 antenne. Utilizzando canali da 40GHz e 2 antenne MIMO si raggiunge una velocità attorno ai 300Mb/s.
### Lo strato fisico 802.11ac
opera solo a 5 GHz con canali più larghi ( 80 o 160 MHz), più antenne Mimo (fino a 8) e una modulazione fino a 256-QAM. La velocità massima per flusso (banda 160Mhz , 256 QAM, 1 antenna Mimo) è di circa
800 Mbps.
## Il protocollo MAC di 802.11
Le sue funzioni principali sono di consentire la consegna affidabile dei frame, controllare l'accesso e la Sicurezza. Ha due modalità di funzionamento: A contesa DCF e senza contesa PCF.
### Intervalli tra frame
#### DCF e PCF convivono nella stessa cella grazie ad una assegnazione dei tempi di attesa. 
* **DCF**: gestione distribuita con CSMA/CA. Quando la stazione deve trasmettere manda un RTS, quindi attende il CTS dal destinatario ed invia i Frame. 

Per ogni frame inviato attiva un Timer e attende un ACK. Se non arriva l'ACK (CRC errato, ..) il protocollo si ripete. 

Al contrario delle reti wired, le reti wireless sono soggette a rumore e quindi inaffidabili. Se i frame sono troppo lunghi hanno poche probabilità di arrivare intatti a destinazione. Per questo 802.11 ammette frammentazione in parti piccole.

Una volta acquisito il canale (con RTS e CTS) più frammenti possono essere inviati in
sequenza (Fragment Burst); il NAV copre solo il primo frammento, mentre i frammenti
successivi sono garantiti dal tempo di SIFS.
* PCF: L'AP gestisce tutte le stazioni della sua cella. Un broadcast (Beacon Frame) viene inviato da 10 a 100 volte al secondo per sincronizzare le stazioni e rappresenta l'invito ad associarsi da parte di nuove stazioni, che rispondono con le caratteristiche della stazione. Le stazioni associate vengono abilitate a comunicare in un periodo senza contesa con un meccanismo di polling . Al termine l'AP invia un frame di fine del periodo di Nessuna Contesa e possono riprendere le contese (vedi figura). Tutte le implementazioni supportano DCF, mentre PCF e' opzionale.
#### SIFS (Short Inter Frame Space): Per separare i Frame di una singola trasmissione
#### PIFS (PCF IFS): Un eventuale AP può inviare i suoi Frame di controllo.
#### DIFS (DCF IFS). Se l’AP tace le stazioni possono tentare di acquisire il canale
### Il frame di 802.11
3 tipi di frame: Dati, Controllo(RTS, CTS, ACK), Management

Campi di un frame:
* **Frame control**: primo ottetto suddiviso in: **versione**; **tipo**(2 bit) specifica il tipo di frame (management00, controllo01, Dati10); **Sottotipo**(4 bit). Seguono 8 flag che se impostati a 1 hanno il seguente risultato: **Al DS** il frame è diretto al sistema di Distribuzione; **Dal DS** il frame proviene dal sistema di distribuzione; **Altri frammenti** seguono altri frammenti appartenenti allo stesso frame; **Ripetizione** questo frammento è la ripetizione di un frammento precedente; **risparmio energia** la stazione base mette una stazione in sleep; **Altri frame** il trasmettitore ha altri frame per il ricevitore; **WEP** il campo dati è crittografato con algoritmo WEP; **Ordinati** frammento appartenente alla classe di servizio StrictlyOrdered.
* **Duration**: consente di prevedere per quando tempo il mezzo resterà occupato
* **Address**: il frame contiene 4 indirizzi (MAC di origine e destinazione, AP di entrata e uscita)
* **Sequence**: consente di numerare i frammenti
* **Data**: è il payload lungo fino a 2312 byte
* **Checksum**: CRC-32

## MTU e frammentazione
Il payload può arrivare fino a 2313 byte è possibile definire una soglia di frammentazione tra  400 e 2313 byte. Questo valore è controllabile dall'utente (da 1500 quando wifi associato a ethernet), la frammentazione migliora le prestazioni perchè riduce la probabilità di errore.
## Servizi
Ogni LAN fornisce servizi classificabili in due categorie:
* **Servizi di distribuzione**: forniti dall'AP
* **Servizi di stazione**: devono essere assoluti da tutte le stazioni

I servizi sono gestiti ,mediante lo scambio di frame management. Un importante frame management è il Beacon inviato dall'access point a intervalli regolari contiene l'identificatore della cella Service Set IDentifier (SSID). In questo modo le stazioni sono a conoscenza degli access point attivi e possono inviare frame management per richiedere servizi.

### Servizi di distribuzione
* **Associazione**: quando una stazione entra nel raggio di azione di un AP invoca questo servizio per informare la stazione base della sua presenza e delle sue necessità.
* **Dissociazione**: Le stazioni e gli AP possono terminare una precedente associazione. Una stazione mobile dovrebbe utilizzare questo servizio prima di spegnersi o lasciare la cella.
* **Riassociazione**: Una stazione in moto può trasferire il controllo da un AP ad altro
* **Distribuzione**: L'AP smista i frame che lo raggiungono verso le stazioni della propria cella o verso altri AP, attraverso sistema di distribuzione
* **Integrazione**: gestisce traduzione dei frame 802.11 verso altri frame.

### Servizi di stazione
Dopo aver completato d'associazione sono utilizzati i seguenti servizi:
* **Autenticazione**:  Per evitare che i frame arrivino a stazioni non autorizzate la stazione deve identificarsi, dopo la base invia un frame challenge a cui una stazione deve rispondere con un frame di autenticazione. **A sistema aperto**  senza sicurezza o **A chiave condivisa** l'AP condivide con tutte le stazioni la chiave segreta. L'AP invia una stringa di prova (Challenge), la stazione codifica il challenge con la chiave e la invia all'AP.
* **Deautenticazione**: Quando una stazione vuole abbandonare la rete deve deautenticarsi
* **Riservatezza**: I dati trasmessivia radio possono essere ascoltati da chiunque all'interno dell'area di diffusione. Questo servizio gestisce la crittografia WEP dei frame attraverso l'algoritmo RC4 con chiavi a 64 o 128 bit.
* **Trasmissione**: Scambio di frame tra due stazioni a livello MAC sublayer.

## MAN wireless
velocità di trasmissione 70 Mbps, a un raggio fino a 50 Km. Utilizza frequenze non ISM.

La tecnologia e la sua evoluzione sono controllati da **WiMax Forum**.
### Lo strato fisico 802.16
Le onde viaggiano in linea retta e l'intensità diminuisce bruscamente la distanza. Abbiamo infatti 3 diversi schemi di modulazione: QPSK, QAM-16 e QAM-64 con tecnica di trasmissione OFDM
#### Il protocollo MAC di 802.16
Il livello data-link è suddiviso in 3 sotto-strati
* Il **livello più basso** (security) si occupa della cifratura dei payload
* Il **MAC common part** garantisce l'accesso al sistema, l'allocazione di banda, l'instaurazione e la manutenzione della connessione. Usa un algoritmo di sheduling. Una stazione deve competere una sola volta per entrare nella rete, gli viene poi allocato uno slot che può crescere o diminuire ma rimane sempre allocato alla stazione
* Il **MAC service specific** comunica con i livelli superiori fornendo diversi servizi: bit-rate costante, bit-rate variabile in tempo reale, bit-rate variabile in tempo non reale e best effort.

#### Formato dei frame 802.16
* **EC** indica che il payload è cifrato
* **Type** è il tipo di frame
* **CI** indica se esiste un CRC finale
* **EK** indica le chiavi di codifica utilizzate
* **Length** è la lunghezza complessiva dei frame
* **ConnID** indica la connessione di appartenenza al frame
* **Header CRC** è il CRC solo per l'header
* **Payload**
* **CRC** 

Providers WiMAX: Aria linkem WiMore

## Bluetooth e 802.15
Sistema senza fili a bassa potenza, raggio di 10 m, banda ISM a 2.4 Ghz. La banda è suddivisa in 79 canali e utilizza FHSS.

Un dispositivo bluetooth master può gestire simultaneamente la comunicazione fino a 7 nodi slave realizzando una Piconet. (2 nodi slave non possono comunicare tra loro).

Due piconet possono essere collegate tra loro mediante un nodo condiviso, formando una rete allargata chiamata ScatterNet.

802.15 è definita come WPAN ed è basata su Bluetooth v1.1. L'utilizzo di IPv4 su WPAN è scarso

# Backup
## WiMAX duplexing
può avvenire in TDD o FDD
* **TDD**: la tratta di down link e quella di up link operano nella stessa banda di frequenze in differenti tempi di connessione alternando la trasmissione del frame di down link e up link. questa alternanza è molto rapida. Il TDD è indicato per i servizi con traffico di tipo asimmetrico, come l'accesso a internet.
* **FDD**: I segnali di down link e up link sono trasmessi simultaneamente su due canali di frequenze diverse, questo determina un uso inefficiente delle risorse se il traffico fosse asimmetrico.

# Scopi e servizi del livello Network
Estende i servizi che il livello data-link offre a macchine connesse a macchine che non hanno una connessione diretta. Ha il compito di trasportare i pacchetti lungo tutto il percorso dal mittente al destinatario, attraversando i nodi di transito dove sono possibili scelte alternative per le linee di uscita. La funzione di collegamento di una linea di ingresso con una di uscita opportunamente scelta e svolta dai nodi è detta **Commutazione**. Le tecniche di commutazione più usate sono **Commutazione di circuito** e **Commutazione di pacchetto**.
## Commutazione di circuito (utilizzata dal provider di telefonia)
I nodi di transito sono i centralini di commutazione. All'apertura del canale fisico interviene l'algoritmo per la commutazione. Nella fase  di connessione vengono allocate le risorse necessarie.
* Il Ritardo è minimo nel trasferimento dati, ma elevato durante apertura e chiusura della connessione.
* Efficienza: le risorse allocate sono riservate anche se la connessione è inutilizzata questo avviene durante il trasferimento dati.
## Commutazione di pacchetto (utilizzata nelle reti di calcolatori)
La commutazione è frazionata in pacchetti, l'algoritmo interviene sui pacchetti. I nodi di transito esistenti sono: Hub, Bridge, Switch, Router e Gateway. Ci sono due tipi di commutazioni di pacchetto: a circuito vitale e a datagramma.
### A Circuito Virtuale
L'algoritmo interviene solo all'inizio per l'apertura del canale virtuale VC. Ogni router è marcato con l'etichetta del VC, i pacchetti seguono il percorso individuato. Implementazioni:
* ATM, la rete a pacchetto per la telefonia
* In internet è possibile creare isole a circuito virtuale con protocollo MPLS
* La versione 6 di IP supporta reti a circuito virtuale
### A datagramma
I pacchetti sono instradati in modo indipendente in base all'indirizzo di destinazione, questo instradamento è determinato dai router attraversati in base a tabelle di instradamento che ogni router costruisce dinamicamente tramite algoritmi di routing. Pacchetti della stessa connessione possono seguire strade diverse. Implementazioni principali: IPv4 e IPv6

## Routing
Si occupa dell'instradamento dei pacchetti in transito

Se la rete è **a datagramma** il routing è determinato per ogni pacchetto, il percorso migliore può cambiare nel tempo; se la rete è **a circuito virtuale** il routing viene determinato al momento del''attivazione del circuito, da quel momento tutti pacchetti seguono il percorso stabilito.

## Reti a circuito virtuale MPLS
MPLS consente di creare in Internet aree a commutazione di Label. Strato sotto il livello di rete che aggiunge il proprio header di 4 byte tra l'header di livello rete IP e quello di livello dati ppp o Ethernet. E' considerato protocollo di livello 2.5. I suoi canali principali sono: Label, Qos e TTL.

Richiede router specifici che supportano il protocollo. Il router di frontiera Edge determina il percorso aggiungendo l'header MPLS al pacchetto. Attraverso le etichette il primo pacchetto definisce un tunnel nella rete MPLS. I pacchetti successivi della stessa connessione seguono il percorso del primo.

##La famiglia dei protocolli TCP/IP
* IP svolge funzioni di rete e instradamento dei pacchetti.
* TCP (o UDP) svolge le funzioni di trasporto e di controllo della connessione end-to-end

## Gli standard di Internet: Internet Society e RFC
Dalla Internet Society dipende **l'internet Advisory Board** IAB, e si compone in due sottogruppi:
* Internet Research Task Force (IRTF): coordina le attività di ricerca
* Internet Engineering Task Force (IETF): coordina le attività di ingegnerizzazione e implementazione
### Tipi di RFC
* Informational (FYI)
* Best Current Practice (BCP)
* Standard (STD) 3 stati: Proposed Standard, Draft Standard, Standard

## ICANN e IANA
ICANN è l'ente no-profit che assegna gli indirizzi IP, l'identificatore di protocollo e gestisce il DNS di primo livello. IANA è una sua emanazione. La gestione è molto complessa sono state quindi individuate 5 organizzazioni denominate RIR che gestiscono le allocazioni a livello continentali (ARIN, APNIC, RIPE, LACNIC, AFRINIC).

## Principi culturali di Internet
* Assicurarsi che funzioni
* Mantenerlo semplice (nel dubbio, la soluzione più semplice)
* Fare scelte chiare (se si può fare in diversi modi sceglierne uno)
* Sfruttare la modularità
* Aspettarsi l'eterogeneità
* Evitare opzioni e parametri statici
* Mirare ad un buon progetto (non necessariamente perfetto)
* Essere rigorosi nell'invio e tolleranti nella ricezione
* Pensare alla scalabilità (IPv4 e IPv6..)
* Considerare le prestazioni e i costi

## IP
Interconnette più livelli di livello Data-link, fornisce un servizio per il trasporto di datagrammi tra mittente e destinatario, indipendentemente dalla loro rete di appartenenza.

Operazioni svolte:
* Lo stato di trasporto prende il flusso di dati e li **divide in datagrammi** che passa allo stato IP. La dimensione massima è di 64KB, ma generalmente vengono scelti datagrammi non superiori a 1500 Byte (per compatibilità con Ethernet).
* Il **datagramma di trasporto **(detto Segmento) **viene incorporato nella Trama IP e trasferito da un router all’altro fino a destinazione**.
* Il datagramma può subire una **frammentazione **nel caso di passaggio attraverso un livello data-link con dimensione massima (MTU) inferiore. I frammenti vengono riassemblati a destinazione. Alcuni MTU (byte): 802.3=1500, 802.11=2312, PPP=576(tipico), FibreChannel=2112
* Il **datagramma **(eventualmente riassemblato) **viene estratto dalla trama IP e passato al livello di trasporto**, che ricostruisce il flusso.
* QoS: La consegna e’ di tipo “Best Effort”.

### La trama IP
Il datagramma IP è costituito dall'intestazione IP seguita dal segmento del livello di trasporto. L'header ha una parte fissa e una opzionale variabile trasmessa in ordine big endian.

* **Version **(4 bit): i primi 4 bit di ogni pacchetto IP contengono il numero di versione.
* **HLEN **(4 bit) : dimensione dell’header espressa in parole di 4 byte (da 5 a 15)
* **Type of Service**(6 bit): Inizialmente per controllo della rete (priorità e segnalazioni); Con l'RFC 2474 diventa Servizi Differenziati per la codifica delle Classi di Servizio; In realtà Internet è “best effort”: questo campo è quasi sempre inutilizzato.
* **Total Lenght** (16 bit): Numero di byte totali header+dati (fino a 64K)
* **Identification** (16 bit): Tutti i frammenti di datagramma hanno lo stesso valore
* **DF **(1 bit): Don’t Fragment → ordina ai router di non frammentare
* **MF **(1 bit): More Fragments → 1 per tutti i frammenti tranne l’ultimo
* **Fragment Offset** (13 bit): Indica la posizione del frammento nel datagramma corrente, espressa in blocchi di 8 byte (max. 8192 frammenti).
* **TTL** (8 bit): Numero max di salti; si decrementa ad ogni passaggio. Quando arriva a 0 il pacchetto viene eliminato.

* **Protocol **(8 bit): Protocollo di livello superiore (ICMP=1,TCP=6, UDP=17, ..)
* **Header Checksum** (16 bit): Checksum dell’header viene ricalcolato da ogni router , perché il TTL cambia ad ogni salto; Aiuta a rilevare errori generati da locazioni di memoria difettose nei router; Somma tutte le sequenze di 16 bit (con l’aritmetica del complemento a 1) e poi prende il complemento a 1 del risultato.
* **Source e Destination Address** (32+32 bit): Indirizzi di sorgente e destinazione
* **Options**: Pensato per poter aggiungere estensioni non previste. Formato: Opt. code (1 byte) - Opt. Length (1byte) - Opt. Data (n Byte); 0 - End of Option List; 130 - Security: lista di reti vietate, non usato; 7 - Route record: ogni router aggiunge il proprio indirizzo; 68 - Time Stamp: ogni router aggiunge il proprio indirizzo e data/ora; 137 - Source routing: lista dei router da percorrere
* **Padding**: bit aggiunti per rendere il campo Options multiplo di 32 bit.

Indirizzi IP sono a 32 bit con notazione **dotted decimal** (4 decimali separati da punto). La sequenza è suddivisa in due parti per motivi di routing:
* **NETid**: identifica una rete liv 2. Utilizzata dai router per l'instradamento dei pacchetti
* **HOSTid**: distingue gli host della stessa rete

IANA si occupa della numerazione in modo gerarchico.

### Indirizzi IP per uso privato
Alcune reti sono riservate da ICANN per uso privato.
### IP subnetting
Consente un ulteriore livello di gerarchia per gli indirizzi IP: NET, SUBNET, HOST

Il NETMASK è un parametro di 32 bit, stabilisce la suddivisione:
* Bit a 1 in corrispondenza del campo NET o SUBNET
* Bit a 0 in corrispondenza del campo HOST

## CIDR
Soluzione temporanea in attesa di IPv6; assegna agli indirizzi IPv4 rimanenti in blocchi di dimensione variabile nella forma **netaddress/NetMaskBit**, il routing è più complicato.
## Supernetting (route aggregation)
consente di accorpare più reti contigue come se fossero un'unica rete, per ottimizzare i tempi di routing.
## Instradamento dei Datagrammi
La rete di appartenenza di un Host è fondamentale per determinare la modalità di consegna che può essere 
diretta o indiretta.
### Direct delivery
host sorgente e destinatario condividono la stessa rete. Trova l'indirizzo fisico del destinatario che associa all'IP del destinatario, inoltra poi il pacchetto al livello link indirizzando il destinatario
### Indirect delivery
Sorgente e destinatario appartengono a reti IP diverse. Individua il router da contattare consultando la propria **tabella di routing**, trova l'indirizzo fisico del router che associa all'IP del destinatario, poi inoltra il pacchetto al livello link indirizzando il router.

## Tabella di routing
è una tabella che contiene le destinazioni e i percorsi per raggiungerle.

Per effettuare delle ricerche nella tabella si utilizzano: l'IP di destinazione (IPdest), la rete di destinazione e Netmask di ciascuna riga della tabella.

### Procedura: IPdest AND MASK
Se il risultato coincide con la rete presa in esame la riga è quella corretta, una volta trovato il risultato il lookup si ferma e il datagramma viene instradato, se nessuna riga corrisponde si usa il router di default.

## NAT (Network Address Translation)
Dispositivo che consente agli host di una LAN di comunicare in Internet utilizzando un solo indirizzo pubblico. La linea verso internet possiede un indirizzo IP pubblico che viene visto dagli host della LAN come Default Router.

Le operazioni del NAT sono distinte in base alla direzione:
* **SNAT**: è la funzionalità che consente di manipolare l'indirizzo sorgente, utilizzato per consentire agli host di una LAN privata di uscire in internet. Quando un Host della LAN si rivolge al NAT per uscire in Internet il NAT trasforma l’indirizzo del mittente IP nell'indirizzo IP pubblico del NAT, quindi contatta il destinatario.
* **DNAT**:è utilizzata per manipolare l'indirizzo di destinazione. E' usata tipicamente per dirottare verso un host interno le richieste provenienti da Internet.

### Tabelle NAT
Possono essere statiche o dinamiche.
* **NAT Dinamico**:Quando un client della LAN si rivolge al NAT per contattare un server esterno, il NAT genera una entry dinamica associando IP/porta del client con la IP/porta del server quindi applica SNAT.
L'entry viene utilizzata per il DNAT sulla risposta del server
* **NAT Statico**: Se vogliamo avere un server interno che deve essere contattato da un client esterno dobbiamo istruire il NAT mediante una entry statica che associa una porta del NAT con IP/porta del server interno. Quando un client esterno contatta il NAT sulla porta viene consultata la entry statica e applicato DNAT. Viene inoltre creata una entry dinamica che verrà utilizzata per applicare SNAT sulla risposta.

### Problemi dell'architettura NAT
* Violazione dell'univocità degli indirizzi: migliaia di Host usano gli stessi indirizzi privati.
* IP non e’ più connection-less
* IP non e’ più stratificato: Il Layer IP non dovrebbe entrare nei layer superiori
* Un guasto al NAT pregiudica tutte le connessioni che lo attraversano.

NAT ha avuto una grande diffusione e ha ridotto la spinta verso IPv6

## Protocollo ARP
Ogni interfaccia di rete di un nodo possiede un indirizzo fisico, se utilizzata in internet almeno un indirizzo IP. Il protocollo **ARP **(Address Resolution Protocol) ha il compito di determinare l'indirizzo fisico di un nodo IP. Quando un nodo mittente deve contattare un destinatario in **Direct Delivery** di cui conosce solo l'indirizzo IP, utilizzerà il protocollo ARP.
* Il nodo sorgente invia un pacchetto con destinazione Broadcast sulla LAN contenente indirizzo IP del destinatario
* I terminali con indirizzo IP diverso ignoreranno il pacchetto, mentre il nodo in oggetto risponderà con un unicast inviando il proprio indirizzo fisico
* Ogni host mantiene la tabella (**ARP Cache**) con le corrispondenze ottenute. Ogni entry ha un tempo di vita di 20 minuti circa.

Il frame contiene:
* un campo codice 
* un indirizzo IP e indirizzo HW di partenza e destinazione

## Protocollo RARP
In alcune situazioni alcuni nodi IP al momento dell'attivazione della rete non conoscono il loro indirizzo IP. Esistono diverse soluzioni tra cui RARP, un protocollo ideato da SUN per risolvere il problema. Il client invia in modalità broadcast una richiesta in cui indica il suo indirizzo MAC e chiede se qualcuno conosce il suo IP. Un server RARP con tabella MAC-IP risponderà con l'informazione richiesta.

Gli svantaggi sono che: la richiesta Broadcast non passa i router, le associazioni MAC-IP sono statiche e non sono previste altre informazioni. RARP è reso obsoleto dal suo successore DHCP.

## Protocollo DHCP
Aggiunge nuovi servizi.
* Il server DHCP può fornire più informazioni al client: indirizzo IP, NetMask, Default Router, DNS server, NTP server...
* L'indirizzo IP può essere statico o dinamico
* Il server può risiedere in una LAN diversa dalla LAN del client

E' un protocollo applicativo: utilizza la porta 67/UDP per il server e la 68/UDP per il client.

### Funzionamento del DHCP
* Il client DHCP invia in modalità broadcast un pacchetto **DHCP Discover**
* Il server risponde con un pacchetto **DHCP Offer** che contiene l'indirizzo richiesto più eventuali altre informazioni
* Il client accetta la prima risposta che ottiene e invia in broadcast un **DHCP Request** in cui dice da quale server ha ricevuto l'indirizzo.
* Infine il server manda un **DHCP ACK** al client x conferma.

#### Rinnovo
Il server gestisce una tabella in cui gli indirizzi IP possono essere associati staticamente a indirizzi MAC oppure possono essere “affittati” dinamicamente al momento della richiesta. Il “leasing” ha un termine, il client deve chiederne un eventuale rinnovo, altrimenti l’indirizzo viene ritirato ed assegnato ad un altro client.

## Protocollo ICMP
è un protocollo di servizio IP per lo scambio di messaggi di errore o di controllo che consentono agli host e ai router di accorgersi di eventuali malfunzionamenti della rete. Spedisce i messaggi di notifica dell'errore al mittente del datagramma per il quale si è verificato l'errore.
### Formato del frame ICMP
è costituito da un'intestazione e da un'area dati. La prima è composta da tre campi: TIPO, CODICE, CHECKSUM.

# IPv6
Necessità di un nuovo layer IP:
* Supportare molti miliardi di host
* Semplificare il routing per avere backbone veloci
* Offrire meccanismi di sicurezza
* Offrire qualità di servizio (multimedialità)
* Gestire bene multicast e broadcast
* Consentire la mobilità
* Consentire future evoluzioni e garantire compatibilità col passato

Viene scelta SIPP che prende il nome di IPv6

## Indirizzi IPv6
Lo spazio degli indirizzi (16 byte)
* **Notazione**: 8 quaterne di numeri esadecimali separati da ":".
* **Notazione compatta**: è possibile omettere gli zeri iniziali di ogni quaterna. Gruppi di 4 zeri possono essere sostituiti con ::
* **indirizzi broadcast**: non esistono in IPv6
* **Indirizzi speciali**: Loopback ::1
* **indirizzi multicasting**: indirizzi assegnati a più interfacce
* **indirizzi anycast**: indirizzi assegnati a più interfacce, il pacchetto anycast viene consegnato solo all'interfaccia più vicina
* **indirizzi IPv6 in URL**: devono essere scritti tra parentesi quadre

## indirizzi Global Unicast
* **IANA 2000::/3**: Gli indirizzi Unicast globali di IPv6 hanno prefisso 001 (2000::/3) e sono gestiti da IANA. IANA ha frammentato questo spazio in diverse reti piu' piccole che ha poi assegnato in gestione alle RIR continentali (APNIC, ARIN, RIPE, LACNIC e AFRINIC)
* **RIPE 2001:600::/23**: La rete 2001:0600::/23 (2001:06xx: e 2001:07xx:) e' stata assegnata a RIPE, che ha suddiviso in reti piu' piccole (tipicamente /32).
* **GARR 2001:760::/32**: La rete 2001:760::/32 e' stata assegna da RIPE a GARR, che ha suddiviso in reti piu' piccole (/48).
* **UNIPR 2001:760:2E04::/48**: Il GARR ha assegnato la rete 2001:760:2E04::/48 a UNIPR e la rete 2001:760:4207::/48 a INFN-Parma.

## InterfaceID
Le reti assegnate alle strutture per le reti locali sono a 64 bit, gli ultimi 64 bit dell'indirizzo IPv6 possono essere assegnati in vari modi:
* Autoconfigurati partendo dai 48 bit del MAC address
* Assegnati via DHCPv6
* Configurati manualmente
* Autogenerati con numeri pseudo-random

### Interface ID da MAC-48
* Gli indirizzi MAC 48 bit utilizzati da Ethernet (MAC-48) sono gestiti da IEEE e non si esauriranno prima del 2100.
* IEEE gestisce anche una numerazione a 64 bit, EUI-64 (Extended Unique Identifier) che viene utilizzata in IPv6 come IntefaceID.
* La numerazione MAC-48 e' integrata in EUI-64 inserendo 16 bit (FFFE) al centro.
* Ind-ID pone ad 1 il bit 7 di EUI-64.

### Indirizzi Link-Local
Per link si intende una rete di livello 2. Nodi sullo stesso link sono detti neighbor (vicini). Un indirizzo link locale è destinato ai terminali della stessa rete locale. Hanno come prefisso 1111 1110 10. I pacchetti con questa destinazione non attraverseranno mai un router. E’ un tipo di indirizzo attribuito inizialmente alle interfacce IPv6 con configurazione automatica e viene utilizzato per il processo di Neighbor Discovery.

### Indirizzi Site-local
Il site è un gruppo di link gestiti da un'unica entità. Gli indirizzi Site-local sono indirizzi per **uso privato** hanno come prefisso 1111 1110 11.Rispetto a un indirizzo Link-local cambia il prefisso di formato, aggiungendo la possibilità e la convenienza di suddividere lo spazio di indirizzi in sotto-reti. A differenza dagli indirizzi Link-local non sono configurati automaticamente.

### Indirizzi Multicast 
Serve a identificare e a raggiungere un gruppo di nodi simultaneamente. Il prefisso di formato è 1111 1111 (ovvero FF) a cui seguono 4 bit di opzione, 4 bit di ambito e 112 bit per identificare il gruppo.
### Indirizzi Anycast
Sono degli indirizzi con le caratteristiche di quelli unicast che, in base al contesto, sono attribuiti a più interfacce di rete differenti, appartenenti ad altrettanti componenti di rete distinti. Anycast deve essere supportato dai router, i quali devono gestire lo stesso range di indirizzi IP annunciati da luoghi differenti.
### Altri indirizzi IP
* **Loopback**: 0:0:0:0:0:0:0:1 (oppure ::1) identifica lo stesso nodo, come 127.0.0.1 in IPv4. Per controllare se lo stack IPv6 funziona: ping6 ::1
* **IPv4 compatibile**: Permettono di inserire indirizzi IPv4 in indirizzi IPv6 anteponendo 96 zeri: Esempio: 10.0.0.1 -> ::A001, vale anche la notazione ::10.0.0.1

## La trama IPv6
Differenze con Ipv4:
* La frammentazione e' stata rimossa perché IPv6 determina dinamicamente la dimensione del datagramma.
* Il campo Checksum è stato eliminatoperché la sua elaborazione riduce le prestazioni.
* Il campo Protocol e' stato rimosso perché questa info è contenuta nel Next Header.

## Header fields
* **Version**: 0110
* **Traffic class**: è un nuovo campo utilizzato per sopportare la QoS basata sulle classi. Corrisponde al type service di IPv4 utilizzato solo sperimentalmente.
* **Flow Label**: label switching basata sui flussi
* **Payload Length**: lunghezza payload senza intestazione
* **Next header**: per snellire l'intestazione molti campi sono resi opzionali mediante header
* **Hop Limit**: Era il TTL
* **Source address**
* **Destination address**

### Header Type
* Code (0)--> **Hop-By-Hop options** – Informazioni per i router attraversati
* Code (43)--> **Routing Header** – Lista di router da visitare nell'ordine indicato
* Code (44)--> **Fragmentation Header** – In alcuni casi la frammentazione e' necessaria
* Code (50)--> **Encapsulating Security Payload (ESP – IPsec)** – Cifratura del datagramma
* Code (51)--> **Authentication Header (AH – IPsec)** – Integrita' del datagramma
* Code (60)--> **Destination Options** – Informazioni per il destinatario
* Code (1)--> **ICMPv4**
* Code (58)--> **ICMPv6**
* Code (6)--> **TDP**
* Code (17)--> **UCP**

### ICMPv6
Formato del pacchetto:
* **Type**: indica il tipo 
* **Code**: specifica meglio il tipo  
* **Checksum**: dell'intero pacchetto

Equivale a ICMP per IPv4 con altre funzionalità:
#### Path MTU discovery
è un protocollo basato su ICMPv6 che consente di determinare l'MTU ottimale per connessioni TCP.
* Il nodo manda il primo pacchetto con una dimensione pari all'MTU del proprio link
* Se riceve un messaggio ICMPv6 “Packet too big” (tipo 2) manda un nuovo pacchetto
con le dimensioni indicate nel messaggio
* Ripete finché non trova più errori
#### Neighbor discovery (equivalente in IPv6 di ARP)
Sostituisce ARP per determinare l'indirizzo LAN. 
* Usa pacchetti ICMPv6 anziché ARP, multicast anziché broadcast
* Per ottenere un indirizzo fisico di un altro nodo:

1. Calcola l'indirizzo **Solicited-Node (multicast)** corrispondente all'indirizzo IPv6 del
destinatario, formato aggiungendo gli ultimi 24 bit dell'indirizzo IP (ultime 6 cifre
esadecimali del dest) al prefisso ff02::1:ff00:/104

2.  **Invia **all'indirizzo multicast un pacchetto ICMPv6 “**Neighbor Solicitation**” (125)

3.  Il destinatario **risponde **con un pacchetto ICMPv6 “**Neighbor Advertisement**” (136)

4.  Il nodo **memorizza **l'indirizzo della **Neighbor Cache**
#### Router Discovery
In IPv4 il default router deve essere configurato manualmente o via DHCP. Con IPv6 gli host possono individuare automaticamente i router in un link. Questo avviene attraverso 2 messaggi ICMPv6: **Router Solicitation (RS, type 133) e Router Advertisement (RA, type 124)**

Quando un host entra in Link manda un Router Solicitation in multicast all'indirizzo
[FF02::2] e ogni router risponde con un Router Advertisement contenente il suo indirizzo e
altre informazioni necessarie per il routing.

### DHCPv6 (statefull anticonfiguration)
Questo protocollo consiste nello scambio dei seguenti segmenti UDP:
* Il client manda un **Solicit** dalla porta 546 a 547.
* Il server risponde con un **Advertise** unicast dalla porta 547 a 546
* Il client risponde con un **Request** dalla porta 546 a 547
* Il server completa il protocollo con un **Reply** unicast dalla porta 547 verso 546.

### Stateless autoconfiguration (RFC 2462)
Combinando il protocollo di router discovery con l'autoconfigurazione degli indirizzi Linklocal (FE80:0000:0000:0000:EUI64address) e' possibile assegnare un indirizzo Global unicast in modalità plug & play, senza la necessità di avere un servizio DHCP. Al momento del boot l'host ottiene dalla rete il default router ed il prefisso IPv6, quindi genera il Global address combinando LinkPrefix:EUI64address
* Adatto per i client (i server devono essere configurati manualmente)
* Il nome del DNS deve essere ottenuto in altro modo (esempio DHPCv6)
* L'indirizzo non viene automaticamente registrato nel DNS.

## Backup
### Mobile IP
Come mantenere lo stesso Home Address anche quando l'host è fuori sede:
* Ogni host mobile (HM) deve poter usare il proprio IP ovunque si trovi
* No modifiche al SW degli host fissi e al SW dei router
* No deviazioni alla maggior parte dei pacchetti diretti agli HM 

L'HM in sede deve mettere a disposizione un Home Agent (HA) che mantiene l'indirizzo dello stesso IP dell'HM. L'host mobile riceve un IP nella LAN in cui è ospitato, che registra presso l'HA. Quando l'HA riceve un pacchetto per l'HM lo invia via tunnel all'indirizzo temporaneo (incapsulamento). L'HM risponde direttamente a mittente indicando l'indirizzo home come mittente (routing triangolare).

### IPv6: Indirizzi Global Unicast
Gli indirizzi Unicast globali di IPv6 hanno prefisso 001. Ovvero iniziano con 2xxx: o 3xxx: 

Gli indirizzi vengono assegnati con uno schema gerarchico

# Router
Quando mittente e destinatario appartengono a 2 reti diverse la consegna è indiretta e la commutazione dei pacchetti è eseguita da nodi di transito denominati Router. I router sono dotati di:
* 2 o più linee di collegamento
* una **tabella di routing (RT)** che contiene le informazioni riguardo la porta di uscita per le destinazioni dei frame. 
* **Protocolli di routing (RP)** utilizzati per lo scambio di informazioni necessarie per determinare la tipologia della rete
* **Algoritmi di routing (RA)** si preoccupano di scegliere lungo quale linea di uscita vanno instradati i pacchetti in arrivo. Sono usati per il calcolo della tabella di routing in base alla tipologia della rete.

## Algoritmo Shortest Path First
La topologia della rete può essere rappresentata da un grafo pesato non orientato. Il peso attribuito ad ogni arco viene determinato mediante l’attribuzione di una metrica che tiene conto vari parametri di rete. Per il principio di ottimalità il cammino minimo che un nodo deve percorrere per raggiungere qualsiasi altro nodo del grafo è un albero detto “Sink Tree” (a partire dalla destinazione) o Source Tree (a partire dall'origine). Si conoscono diversi algoritmi per elaborare il percorso più breve tra due nodi. Il più utilizzato è stato ideato da Dijkstra nel 1959 ed è noto con il nome di **Shortest Path First (SPF)**.

## Protocolli di Routing
I RP stabiliscono le modalità di comunicazione tra i router per la costruzione della topologia di rete. Possono essere statici o dinamici (adattivi).
### 1. Statico
La topologia e tabella di routing vengono definite in fase di setup della rete. In caso di variazioni (inserimento o eliminazione di nodi o collegamenti) è necessario l’intervento dell’operatore.
### 2. Dinamico
La topologia della rete è costruita dinamicamente in modo automatico. 
* **Routing Dinamico Centralizzato**: un nodo centrale raccoglie le informazioni sullo stato della rete; calcola (RA) la tabella per ogni nodo e la spedisce; sono tabelle consistenti, ma abbiamo un punto di criticità.
* **Routing Dinamico Distribuito**: i nodi si scambiano informazioni sullo stato della rete; ogni nodo calcola la propria tabella sulla base delle informazioni ricevute; ci sono tre categorie di protocolli: **Distance Vector, Link State e Gerarchici**.

## Flooding
è un algoritmo di routing in cui ogni pacchetto entrante è spedito verso tutte le linee di uscita eccetto quella da cui è arrivato. Viene utilizzato nei bridge per l'invio di broadcast, nella fase di autoapprendimento e come parte degli algoritmi di tipo **Distance Vector**. 

### Protocolli Distance Vector
Nel grafo ogni coppia di nodi ha una distanza che dipende dalla metrica utilizzata. Potrebbe dipendere da  velocità, latenza e Throughput del canale; la distanza di un percorso potrebbe dipendere dalla somma delle singole distanze o dal numero di salti.

**Nel protocollo Distance Vector (DV) ogni nodo invia ai primi vicini l'elenco delle distanze (a lui note) con tutti gli altri nodi (invia il DV), periodicamente e ogni volta che c'è un cambiamento**

Le distanze con i primi vicini sono misurate, mentre tutte le altre distanze sono derivate dalle informazioni ricevute. Ogni volta che un router calcola una nuova tabella di instradamento la invia agli IS adiacenti sotto forma di DV. La tabella contiene una entry per ogni nodo presente in rete. Ogni entry è composta da quattro parametri: Indirizzo, hops, Costo, linea. Il DV inviato contiene Indirizzo, hopd, costo di ogni entry.

Il router che riceve il DV prima di tutto verifica se ci sono delle modifiche dal precedente e in caso affermativo aggiorna i campi hops e costo sommando 1 a tutti gli hops e sommando il costo della linea da cui è arrivato il messaggio al campo costo. Il passo successivo è l'aggiornamento della propria tabella tramite un processo di **fusione** di tutti i Distance Vector a lui pervenuti da ogni linea attiva. Durante questa fase sono esaminate le entry con lo stesso indirizzo di destinazione e scartate quelle con costo maggiore. A parità di costo si seleziona quella che ha il **minor numero di hops**. Il protocollo è semplice ma a lenta convergenza: l'informazione della topologia si propaga lentamente.

## RIP protocol
è la prima implementaione di un protocollo DV. Ne esistono 3 versioni: RIPv1 che usa il routing classful; RIPng un estensione del protocollo RIPv1 per supportare IPv6; RIPv2 che usa il routing classless. Le sue caratteristiche sono:
* Metrica basata sulla minimizzazione degli hops 
* Nodi RIP attivi annunciano i loro percorsi ogni 30 secondi e quando si verificano cambiamenti di topologia
* Noti RIP passivi che aggiornano senza annunciare

## Protocolli Link State
è un protocollo di routing con cui un nodo determina e mantiene aggiornata la topologia della rete da cui calcola la tabella di routing applicando un RA. Il protocollo si sviluppa nelle seguenti fasi:
* **Scoperta dei vicini**: invio di un pacchetto hello su tutte le linee.
* **Misurazione costo linea**: invio di un echo ai router che hanno risposto
* **Costruzione di un pacchetto**:con le informazioni ricavate nella fase 2 ossia identità del trasmittente, numero di sequenza, età e lista di vicini con relativo ritardo misurato
* **Distribuzione periodica del LSP a tutti i nodi di rete** con un numero di sequenza, utilizzando il flooding. Se arriva un pacchetto con un numero di sequenza inferiore al numero più alto visto fino a quel momento, il pacchetto viene scartato.
* **Ogni nodo** dopo aver ricevuto gli LSP da tutti gli altri, costruisce la tipologia della rete e applica un RA per il calcolo della tabella.

## OSPF
è un protocollo IGP di tipo Link State Packet ed è raccomandato da IEFT per internet.
* Ciascun router emette periodicamente (default 10 s) dei pacchetti Hello multicast (244.0.0.5) , per valutare possibili modifiche topologiche
* Ogni Router costruisce un pacchetto con l’elenco delle linee attive e dei loro costi ( 1/ larghezza di banda della linea)
* Invia in flooding pacchetti Link State Update (LS-Update) multicast 244.0.0.5
* Questi vengono riscontrati con un Link State Ack (LS-Ack)
* Se, in base ai pacchetti di update ricevuti, si sono verificate modifiche della topologia ricalcola la tabella di routing con l’algoritmo Shostest Path First (SPF)
* scalabilità: Il calcolo del SPF ha complessità O(NlogN), dove N è il numero di router e reti; Il problema viene risolto suddividendo un AS in aree.

## Protocolli gerarchici
Se abbiamo reti di grandi dimensioni non è possibile gestire le tabelle di routing per l'intera rete quindi il routing deve essere gerarchico:
* La rete è ripartita in aree chiamate Autonomous-system
* I router all'interno di un area possono effettuare l'instradamento in una sola area
* per destinazioni fuori dall'area inviano i pacchetti a dei router che sono a conoscenza della topologia  esterna dell'area, questi router chiamati router "di bordo" si occupano solamente dell'instardamento dei pacchetti fra aree.

## Protocolli di routing in internet
In TCP/IP sono suddivisi in due classi: **Exterior Router** e **Interior Router**. I primi interconnettono due insiemi di reti distinti. Ogni insieme di reti gestito da una singola autorità amministrativa è un Autonomous System e i router interni ad essi sono gli Interior.

Un sistema è detto **autonomo** poichè libero di scegliere un'architettura di instradamento interna, deve raccogliere informazioni su tutte le sue reti e progettare uno più gateway, gli **Exterior Router** che passino le informazioni di raggiungibilità ad altri sistemi autonomi. Gli Exterior router utilizzano protocolli denominati EGP (Exterior Gateway Protocol) gli interior router scambiano informazioni di instradamento tramite gli IGP (Interior Gateway Protocol).

**I protocolli IGP più usati sono RIP (Distance Vector), OSPF (Link State), BGP (Border Gateway Portocol) utilizza Protocollo Path Vector--> che invece di propagare i costi propaga la sequenza di AS da attraversare per arrivare a destinazione**.

# BACKUP

## Formato del pacchetto RIP
Intestazione comune:
* Command 1=Request (chiede informazioni) 2=Response
* Version RIPv1 o RIPv2
* ZERO Riservato per usi futuri

Una Request viene normalmente inviata quando un router inizia le operazioni allo
scopo di ottenere dai suoi vicini il valore iniziale delle tabelle di routing.

I pacchetti di tipo Response contengono fino a 25 entry del tipo:
* IP Address l'indirizzo di una network di destinazione (fino a 50)
* Address Family Tipicamente IP
* Metric Contiene il valore della metrica che nel caso del RIP è l'Hop count