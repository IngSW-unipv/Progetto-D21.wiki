
_Si presenta come un'architettura client-server suddivisa, a sua volta, in due ulteriori architetture rispettivamente per il client e per il server._

# CLIENT
Il client presenta una architettura a strati, in quanto esso presenta sostanzialmente due strati: 
1. uno dedicato alla GUI 
2. un altro dedicato al Networking. 

In particolare, in questo caso, si basa sul modello di tipo thin-client (il server si occupa di sincronizzare tutti i client ed esegue la maggior parte delle elaborazioni). Il client, di conseguenza, si occupa di mostrare le informazioni agli utenti. La classe GUIController funge da Facade poiché si occupa di istanziare oggetti dell'interfaccia grafica senza esporre il meccanismo alla base (delegato alla classe NetworkThread).

# SERVER
_L'architettura in questione è del tipo MVC._

## VIEW
La classe GUIForm si occupa di mostrare i dati relativi a ciò che sta accadendo sul server. Possiede tre diversi campi:
* giocatori connessi e il loro stato (online, in partita, in coda);
* giocatori in coda (con i parametri della partita selezionati);
* messaggi di logging;

## CONTROL
Questa sezione consiste in un Logger e dalla classe LinkedHashMapListModel (che implementa JList e contiene una HashMap per memorizzare i giocatori) che vanno a legare la GUI e le informazioni contenute nel server;

## MODEL
### Classe ListenerThread
Questa classe consiste in un thread che sta in ascolto sulla porta assegnata al server, quando una nuova connessione viene rilevata viene creato il socket associato e questo viene passato alla classe WorkerThread che si occuperà di gestire il nuovo client connesso. Questo meccanismo ci permette di gestire multiple connessioni contemporaneamente.

### Classe WorkerThread
Questa classe gestisce il singolo client connesso al server, è in grado di interpretare i messaggi che arrivano al server da parte del client ed agire di conseguenza ad esempio:
* salva il nickname degli utenti
* li aggiunge alla coda per il matchmaking
* invia gli inviti ai giocatori richiesti

### Classe Queue
Questa classe memorizza i giocatori che si sono messi in coda per giocare e una volta che li ha abbinati secondo i parametri selezionati da essi istanzia nuove partite tramite la classe GameThread 

### Classe GameThread
Questa classe istanzia delle classi Game che sono le partite effettive. Il NetorkThread dei singoli giocatori farà riferimento ad un GameThread comune tra le coppie per "comunicare" con la partita in corso