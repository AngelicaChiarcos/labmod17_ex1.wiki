**Modellazione di un pelacarote**

**Introduzione**
Inserisco immagini di riferimento
![](https://github.com/AngelicaChiarcos/labmod17_ex1/blob/master/img/ref/piano%201.jpg)
![](https://github.com/AngelicaChiarcos/labmod17_ex1/blob/master/img/ref/bottom.jpg)


**Modellazione del manico**
Creo un ellisse (dimensione usata: 60x45 circa, mantenere queste proporzioni) usando come riferimento l'immagine bottom.
Estrudo l'ellisse seguendo la traccia dell'immagine di riferimento (la mia dimensione è di circa 1030). Ricorda di inserire molti segmenti perchè serviranno per modellare il buco presente nel manico (io ne ho inserite una ventina)
Seleziono le facce dell'ellisse e, partendo da quella sopra, faccio una piccola estrusione (molto piccola). Quindi la seconda faccia ellittica che si è creata la scalo (comando r) mantenendo le proporzioni. 
![](https://github.com/AngelicaChiarcos/labmod17_ex1/blob/master/img/tutorial/faccia%20sopra%20estrusa.png)
La faccia inferiore subisce la stessa estrusione, più lunga ma non esageratamente. Scalo la seconda faccia ellittica che si è creata. L'effetto deve essere più "pieno" rispetto alla faccia superiore.
![](https://github.com/AngelicaChiarcos/labmod17_ex1/blob/master/img/tutorial/faccia%20sotto%20estrusa.png)
Per fare il buco lavoro sui segmenti. Seleziono i vertici e li modello seguendo la foto di riferimento. Dovrebbe venire una specie di rettangolo dagli angoli quasi arrotondati (cosa impossibile modellando i vertici). Per renderli rotondi quindi applico TurboSmooth.
![](https://github.com/AngelicaChiarcos/labmod17_ex1/blob/master/img/tutorial/buco.png)

**Modellazione dei bracci**
Con lo strumento linea seguo la traccia dell'immagine di riferimento (lavoro sulla vista FRONT). Creo quindi una linea pressochè curva. Utilizzo lo strumento extrude sulla linea (non troppo, io ho impostato il parametro 7,0, ricordiamoci che questi bracci non devono essere più larghi del manico stesso) (anche qui ricordo di dividere in più segmenti per facilitare un lavoro successivo). Quindi lavoro su questo oggetto ottenuto e applico lo strumento Shell (lo trovo nei modificatori). E' fondamentale perchè dà spessore a questa linea (non troppo, ho usato come dimensioni 0,6 perchè è un oggetto con uno spessore molto piccolo).
![](https://github.com/AngelicaChiarcos/labmod17_ex1/blob/master/img/tutorial/braccio%20linea.png)
![](https://github.com/AngelicaChiarcos/labmod17_ex1/blob/master/img/tutorial/extrude.png)
![](https://github.com/AngelicaChiarcos/labmod17_ex1/blob/master/img/tutorial/braccio%20shell.png)
Faccio la stessa cosa con l'altro braccio. Teniamo presente che uno dei due si attacca al manico, l'altro no ed è quindi leggermente più corto. Ripeto le stesse operazioni.
![](https://github.com/AngelicaChiarcos/labmod17_ex1/blob/master/img/tutorial/bracci%20finiti.png)
Il braccio più lungo, alla base dove si attacca al manico, subisce una modifica: avendo diviso in segmenti, seleziono le facce ai lati (la base di questo braccio quindi si restringe).
![](https://github.com/AngelicaChiarcos/labmod17_ex1/blob/master/img/tutorial/parte%20superiore%20seleziono%20le%20facce%20e%20poi%20extrude.png)
Quindi estrudo questi lati verso l'interno (il poligono dentro è sempre vuoto). Cancello le facce esterne.
![](https://github.com/AngelicaChiarcos/labmod17_ex1/blob/master/img/tutorial/dopo%20aver%20fatto%20extrude%20elimino%20le%20facce.png)

**Modellazione della lama**
Creo un piano. Lo divido in 3 segmenti in altezza e una quindicina circa in larghezza. Lavoro sui vertici esattamente come ho fatto per creare il buco nel manico. Quindi, seguendo lo stesso procedimento, cancello le facce selezionate creando di fatto il buco nella lama. Ovviamente questo è possibile seguendo l'immagine di riferimento. 
Gli angoli di questa lama sono arrotondati, perciò modifico i 4 vertici. 
Seleziono le facce superiori e inferiori. Con lo strumento move le sposto per creare la leggera curvatura (operazione da ripetere con entrambi i lati, ovvero sopra e sotto. In mezzo il buco non va assolutamente mosso.
Seleziono il piano ottenuto e uso di nuovo Shell. Applico uno spessore veramente piccolo (0,..).
Dato che ho ottenuto una figura spigolosa mentre in realtà è tondeggiante, applico Smooth.
![](https://github.com/AngelicaChiarcos/labmod17_ex1/blob/master/img/tutorial/lama.png)

**Modellazione dei bulloni**
Tutti i bulloni sono dei cilindri estrusi. 
Bulloni attaccati alla lama: usando l'immagine di riferimento cerco di dare le dimensioni più simili possibili all'immagine. Essi devono sporgere leggermente in fuori e anche verso la lama interna. Quindi li faccio di una lunghezza necessaria a questa operazione e li inserisco in mezzo ai bracci.

Bulloni nella parte inferiore: anche questi sono semplici bulloni estrusi. Tuttavia una delle due facce va ulteriormente estrusa e modellata come ho fatto in principio con la base del manico. Deve sembrare una superficie quasi tondeggiante.
Uso Smooth.
![](https://github.com/AngelicaChiarcos/labmod17_ex1/blob/master/img/tutorial/bulloni.png)



Ogni volta devo convertire gli oggetti creati in Editable Poly.
Per unire tutti questi elementi tra loro devo lavorare su diverse viste (le ho usate tutte). Usando move quindi applico la base dei due bracci in mezzo alla faccia superiore del manico, seguo le immagini di riferimento per capire dove inserire i bulloni e la lama e controllo sempre che siano uniti tra loro. E' utile per questo usare le viste top, front e left.
Attacco i vari poligoni tra loro ed è pronto.
![](https://github.com/AngelicaChiarcos/labmod17_ex1/blob/master/img/tutorial/finito.png)
