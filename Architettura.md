
_Si presenta come un'architettura client-server suddivisa, a sua volta, in due ulteriori architetture rispettivamente per il client e per il server._

# CLIENT
Il client presenta una architettura a strati, in quanto esso presenta sostanzialmente due strati: 
1. uno dedicato alla GUI 
2. un altro dedicato al Networking. 

In particolare, in questo caso, si basa sul modello di tipo thin-client (il server si occupa di sincronizzare tutti i client ed esegue la maggior parte delle elaborazioni). Il client, di conseguenza, si occupa di mostrare le informazioni agli utenti. La classe GUIController funge da Facade poiché si occupa di istanziare oggetti dell'interfaccia grafica senza esporre il meccanismo alla base (delegato alla classe NetworkThread).

# SERVER
_L'architettura in questione è del tipo MVC._

## VIEW
La classe GUIForm si occupa di mostrare i dati relativi a ciò che sta accadendo sul server. Possiede diversi campi:
* giocatori connessi e il loro stato (online, in partita, in coda);
* giocatori in coda (con i parametri della partita selezionati);
* messaggi di logging;

## CONTROL
Questa classe viene aggiornata dal Logger e dalla classe LinkedHashMapListModel (che implementa JList e contiene una HashMap per memorizzare i giocatori).

## MODEL
### Classe Listener
