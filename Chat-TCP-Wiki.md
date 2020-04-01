# Chat TCP 

***
In classe abbiamo sviluppato un programma che ci permette di realizzare una chat attraverso l'uso del protocollo **TCP**, ossia un protocollo che si occupa della trasmissione dei pacchetti in modo affidabile e di semplificare la comunicazione dati all'interno di una rete tra mittente e destinatario, questa comunicazione rimane attiva anche in assenza di scambio di dati e viene esplicitamente chiusa quando non è più necessaria.

Il codice ci permette di collegare più client, con un unico server,che comunicano scambiandosi messaggi come in una chat. Il codice è stato scritto tramite l'ambiente di sviluppo **Netbeans**, utilizzando il linguaggio di programmazione **Java**.

La connessione avviene tramite la creazione di un **Socket**, ossia un canale di comunicazione tra un client e un socket,  e viene identificato da un indirizzo IP e da una porta.

##  Classi utilizzate

***
### Classi ClientTCP
* ClientTCP.java
* Listener.java

### Classi ServerTCP
* ServerTCP.java
* SocketWorker.java
* GestoreMex.java


## Funzionamento
***
Il Client si occupa di chiedere all'utente l'indirizzo IP e la porta del server con cui collegarsi. All'interno della classe **ClientTCP** viene avviato un **Thread** (un sotto processo che viene suddiviso in due o più parti, per venire poi eseguiti contemporaneamente) che è sempre in ascolto per i messaggi provenienti dal Server. 

La scrittura dei messaggi viene gestita grazie alle due classi **PrintWriter** e **BufferedReader** che si occupano della gestione dei flussi di caratteri. 

La classe **Listener** utilizzando il metodo Run(), si occupa di gestire i flussi di caratteri provenienti dal Server.

Se l'utente vuole uscire dalla chat, basta che invia come messaggio "exit" ed esso uscirà dalla connessione con il Server.

Il Server attende le richieste di collegamento da parte dei client che vengono gestite con la creazione di un socket per ogni connessione di un client. I socket per la gestione dei collegamenti sono gestiti dalla classe **SocketWorker** che grazie alle interfacce MessageReceived e SendMessage, gestisce i collegamenti dei vari client. 

Il Server richiede all'utente la porta sulla quale deve rimanere in ascolto dalle eventuali connessioni dei client. La comunicazione con i client viene gestita creando un socket attraverso la classe **ServerSocket**.