Per quanto a un profano un grafo possa sembrare un simpatico disegno fatto di archi e nodi, non  è difficile pensare che agli occhi di un gamer questo assuma inequivocabilmente una forma e un significato: dungeon. 

I nodi diventano stanze, e gli archi diventano le porte che le fanno comunicare. Con un innegabile vantaggio: che esiste una relazione biunivoca tra la forma "umana" grafica e la sua rappresentazione nella memoria di un computer tramite un modello facilmente rappresentabile: la matrice delle adiacenze. E' un modello così importante che quando il vostro navigatore vi suggerisce un percorso, sta applicando degli algoritmi ben noti su una struttura del genere.

Senza fare eccessive elucubrazioni accademiche, possiamo definire una matrice delle adiacenze - per il caso nostro - come una tabella dove **la riga indica la stanza**, e le sue **celle di valore pari a 1 **indicano i suoi **collegamenti **con le stanze corrispondenti alle colonne. In altri termini, **se (x,y)= 1, allora la stanza x è collegata ad y**.

Ora, il "grafo" del dungeon ha alcune particolarità che dovremo rappresentare:
1) due stanze collegate tra loro sono raggiungibili in entrambi le direzioni l'una dall'altra. Pertanto, se (x,y)=1, allora (y,x)=1. Questo vuol dire che la matrice è simmetrica rispetto alla diagonale principale.

3) la diagonale principale non ci serve per rappresentare collegamenti tra stanze. E' chiaro che una stanza è sempre collegata con se stessa. Invece ci torna utile per assegnare a un nodo alcune proprietà tramite un numero. Possiamo infatti decidere che ogni stanza x può essere di uno tra 10 tipi (0-9), e tale informazione è registrata nella cella (x,x). Quindi, se (3,3)=7, allora la stanza 3 è di tipo 7.

2) per semplicità, le stanze saranno sempre di quattro lati, avranno al massimo una porta per lato,  avranno al massimo quattro porte in tutto (quindi una per lato), e non meno di due porte. Quest'ultima condizione ci risparmia di doverci mettere a controllare nodi isolati. Inoltre, se ogni nodo ha due archi, vuol dire che sarà sempre possibile raggiungerlo da qualunque posizione.

Di seguito, un'immagine di esempio per quanto detto fin qui.
![situazione grafo iniziale](https://francescoclementoni.files.wordpress.com/2019/03/simple.jpg)

4) Ultimo ma non ultimo: sebbene gli archi non siano orientati, come detto nel punto 1, occorre fare in modo che se si accede dalla stanza A alla stanza B attraverso una direzione, l'inverso accada tramite la direzione opposta. In altri termini, se dalla stanza A accedo alla stanza B attraverso la porta ad est, devo allora poter tornare alla stanza A dalla B andando verso ovest.

Come fare a rappresentare questo punto? Dandoci una regola: nello scandire gli archi di una stanza (ovvero, nel cercare gli uni di una riga), partiamo da dopo la diagonale e gli uni che verranno "attiveranno" in sequenza i punti cardinali: E, S, O, N. Quindi, se (1,5) è il primo uno che trovo dopo la diagonale principale, allora dalla stanza 1 accedo alla 5 andando ad E. 
La difficoltà, ora, sta nel capire la direzione opposta. Per questo abbiamo detto di contare "dopo la diagonale principale". Perchè la matrice è simmetrica, per cui ciò che sta prima della diagonale si trova anche dopo la stessa in posizione simmetrica.
Quindi, se **prima **della diagonale ho un 1 è perchè da qualche altra parte **dopo **la diagonale ho lo stesso uno. Se (3,1)=1 (e sta prima della diagonale) è perchè (1,3)=1 (dopo la diagonale).
Si tratta quindi di capire (1,3) a quale numero di 1 corrispondeva, e quindi a quale coordinata E-S-O-N, e fare la coordinata inversa. 
In immagine:
![punti cardinali](https://francescoclementoni.files.wordpress.com/2019/03/punticardinali.png)

Il disegno del grafo si fa percorrendo le righe, iniziando dalla 1 (stanza 1) , e tracciando prima un arco ad est per il primo uno (collegato al nodo in colonna), poi un arco sud per il secondo nodo avente 1, e così via.