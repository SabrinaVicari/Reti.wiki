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


