_Portata: Applicazione (o sito) Forza 4_

_Livello: Obiettivo giocatore_ 

_Attore primario: giocatore_

_Stakeholders e interessi:_
_I giocatori vogliono giocare una partita divertente e che rispetti le loro aspettative_



**Primo caso d’uso: Partita contro avversario specifico**

Scenario principale di successo
1)	Il giocatore inserisce il proprio nickname.
2)      Il giocatore sceglie il proprio stato (online, afk...).
3)	Il giocatore richiede l’inizio di un nuovo gioco scegliendo una modalità (scelta durata partita + scelta durata turno) e ricerca il nickname del giocatore avversario se quest'ultimo è pronto.
4)	Il giocatore inizia il gioco nel momento in cui l’avversario accetta la richiesta di matching.
5)	La partita termina se un giocatore vince (consulta il regolamento per i requisiti di vittoria), se scade il timer per la partita o se un giocatore abbandona il match.


**Secondo caso d’uso: Partita multiplayer a turni online**

Scenario principale di successo
1)	Il giocatore inserisce il proprio nickname.
2)      Il giocatore sceglie il proprio stato (online, afk...).
3)	Il giocatore richiede l’inizio di un nuovo gioco scegliendo una modalità (scelta durata partita + scelta durata turno ), viene messo in coda per un avversario semi-casuale (entrambi in attesa, ranking, preferenze sulla partita).
4)	Il giocatore inizia il gioco nel momento in cui l’avversario accetta la richiesta di matching.
5)	La partita termina se un giocatore vince (consulta il regolamento per i requisiti di vittoria), se scade il timer per la partita o se un giocatore abbandona il match.

Requisiti speciali:
-	Multiplayer asincrono (più partite contemporaneamente)
-	Ranking 

Estensione:
-	Salvataggio mosse nel caso di crash di sistema
