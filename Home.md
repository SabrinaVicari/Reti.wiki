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

# STRUTTURA FISICA DELLA RETE
La rete ha nodi terminali dove risiede l’applicazione e di transito di servizio interni alla rete.
Due nodi adiacenti comunicano direttamente mediante canale fisico link che li interconnette. Quelli terminali comunicano mediante un canale virtuale, quelli di transito commutano i dati tra un canale fisico e il successivo.
