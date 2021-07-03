# ARCHITETTURA
_Si presenta come un'architettura client-server suddivisa, a sua volta, in due ulteriori architetture rispettivamente per il client e per il server._

## CLIENT
Il client presenta una architettura a strati, in quanto esso presenta sostanzialmente due strati: 
1. uno dedicato alla GUI 
2. un altro dedicato al Networking. 

In particolare, in questo caso, si basa sul modello di tipo thin-client (il server si occupa di sincronizzare tutti i client ed esegue la maggior parte delle elaborazioni). Il client, di conseguenza, si occupa di mostrare le informazioni agli utenti. La classe GUIController funge da Facade poiché si occupa di istanziare oggetti dell'interfaccia grafica senza esporre il meccanismo alla base (delegato alla classe NetworkThread).