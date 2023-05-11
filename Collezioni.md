![Collezioni](https://github.com/peruvianit/corso-java-basico/blob/main/wiki/collections-00.jpg)

In Java, una collezione è un oggetto che contiene un insieme di elementi, con la capacità di aggiungere, rimuovere e accedere agli elementi. Java fornisce diverse classi di collezioni come parte del suo framework di libreria standard. Le collezioni in Java sono utilizzate per gestire insiemi di oggetti, come ad esempio elenchi di elementi o dati di tipo tabellare. Alcune delle classi di collezioni più comuni in Java includono:

1. **ArrayList**: una lista di oggetti, che può espandersi o contrarsi a seconda della necessità.
2. **LinkedList**: una lista collegata di oggetti, con un puntatore al primo elemento della lista.
3. **HashSet**: un insieme di oggetti, senza alcun ordine definito.
4. **TreeSet**: un insieme di oggetti ordinati in modo crescente o decrescente.
5. **HashMap**: una mappa di oggetti, con una coppia chiave-valore per ogni elemento.
6. **TreeMap**: una mappa di oggetti ordinati in modo crescente o decrescente basata sulla chiave.

Oltre a queste, Java fornisce anche altre classi di collezioni, come Vector, Stack e Hashtable, che sono state incluse per retrocompatibilità con vecchi codici, ma generalmente si consiglia di utilizzare le classi di collezioni più recenti come ArrayList, HashSet, HashMap, ecc. per la loro maggiore efficienza e flessibilità.

Le collezioni in Java implementano l'interfaccia "**Collection**" o una delle sue sottointerfacce come "**List**", "**Queue**" e "**Set**". L'interfaccia "**Collection**" fornisce un insieme di metodi comuni per tutte le collezioni, come ad esempio "add", "remove" e "size", mentre le sottointerfacce specificano ulteriori comportamenti o restrizioni.

Di seguito sono elencate le principali interfacce di collezione in Java:

* **Collection**: l'interfaccia di base per tutte le collezioni Java. Specifica i metodi fondamentali come "add", "remove", "contains" e "size".
* **List**: un tipo di collezione ordinata che consente elementi duplicati. Specifica i metodi per l'accesso agli elementi in base all'indice, come "get", "set" e "indexOf".
* **Set**: un tipo di collezione non ordinata che non consente elementi duplicati. Specifica i metodi per determinare se un elemento è presente nella collezione, come "contains" e "isEmpty".
* **Queue**: un tipo di collezione che rappresenta una coda di elementi, dove l'elemento più vecchio viene rimosso per primo. Specifica i metodi per l'aggiunta e la rimozione degli elementi, come "offer", "poll" e "peek".
* **Map**: una collezione che rappresenta una mappa di coppie chiave-valore. Specifica i metodi per aggiungere, rimuovere e accedere agli elementi tramite la chiave, come "put", "remove" e "get".

Tutte queste interfacce definiscono i metodi fondamentali che devono essere implementati dalle classi che le implementano. Le classi di collezioni standard di Java come "**ArrayList**", "**HashSet**" e "**HashMap**" implementano queste interfacce e forniscono l'implementazione dei loro metodi.