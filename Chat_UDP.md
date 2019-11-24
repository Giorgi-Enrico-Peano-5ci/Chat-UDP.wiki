# Chat_UDP
##  Protocollo UDP
Lo User Datagram Protocol (UDP), nelle telecomunicazioni, è uno dei principali protocolli di rete della suite di protocolli Internet. È un protocollo di livello di trasporto a pacchetto, usato di solito in combinazione con il protocollo di livello di rete IP. L'UDP è un protocollo non orientato alla connessione. Viene utilizzato quando i dati inviati non necessitano di conferma oppure perchè la rete è ritenuta sicura. A differenza del TCP, l'UDP è un protocollo di tipo connectionless, inoltre non gestisce il riordinamento dei pacchetti né la ritrasmissione di quelli persi, ed è perciò generalmente considerato di minore affidabilità. In compenso è molto rapido (non c'è latenza per riordino e ritrasmissione) ed efficiente per le applicazioni "leggere" o time-sensitive. Ad esempio, è usato spesso per la trasmissione di informazioni audio-video real-time come nel caso delle trasmissioni Voip. Infatti, visto che le applicazioni in tempo reale richiedono spesso un bit-rate minimo di trasmissione, non vogliono ritardare eccessivamente la trasmissione dei pacchetti e possono tollerare qualche perdita di dati, il modello di servizio TCP può non essere particolarmente adatto alle loro caratteristiche.
L'UDP fornisce soltanto i servizi basilari del livello di trasporto, ovvero:
* multiplazione delle connessioni, ottenuta attraverso il meccanismo di assegnazione delle porte;
* verifica degli errori (integrità dei dati) mediante una checksum, inserita in un campo dell'intestazione (header) del pacchetto, mentre TCP garantisce anche il trasferimento affidabile dei dati, il controllo di flusso e il controllo della congestione.


## Programmazione Lato Client

Ho creato 4 classi, due per creare la connessione , una per creare l'interfaccia grafica e l'ultima (il main) per richiamare l'interfaccia e effettuare un lancio di essa.
Il main è gestito da un interfaccia grafica, costruita in modo da inviare un messaggio, seguito da un username, ed il server riceve i messaggio e salva l'username.
Inoltre ho implementato un login per permettere di effettuare una sorta di login per permettere di inviare messaggi con più client diversi.
Per permettere di inviare messaggio ho usato un DatagramoSocket per creare la connessione. Dopodichè ho creato un DatagramPacket per la creazione di un pacchetto contenente un buffer, l'indirizzo è il numero di porta che viene inviato con il buffer precedentemente creato. Per inviare il pacchetto usiamo il comando send.
Infine con i comandi getPort e getAddress risale al mittente.

## Programmazione Lato Server

Ho creato 3 classi, uaa per creare la connessione , una per creare l'interfaccia grafica e l'ultima (il main) per richiamare l'interfaccia e effettuare un lancio di essa. Il main è gestito da un interfaccia grafica.
Con l'utilizzo di un DatagramSocket creo un socket in ascolto sulla porta inserita.
Anche qua creo un datagrampacket per la crezione di un pacchetto e con l'utilizzo del comando receive riceve il pacchetto inviato dal Client.