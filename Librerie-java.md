In Java, una libreria è un insieme di classi e metodi che possono essere utilizzati per risolvere un particolare problema o per svolgere una particolare attività. Le **librerie Java** sono suddivise in due categorie principali: 
* librerie standard
* librerie di terze parti

# librerie standard

Le **librerie standard** Java sono incluse nella distribuzione di Java e sono disponibili per tutti i programmatori Java. Queste librerie includono classi e metodi per l’input/output, la gestione delle stringhe, la gestione delle date e delle ore, la gestione delle eccezioni e molto altro ancora.

Elenco dei package più importanti di cui le **librerie standard** Java dispongono:

* **java.lang**: contiene le classi per il linguaggio come System e String.
* **java.io**: contiene le classi per l’input/output in Java.
* **java.net**: contiene le classi per le connessioni come Socket.
* **java.util**: contiene le classi di utilità come Date.
* **java.awt**: contiene le classi per le interfacce grafiche.

# librerie di terze parti

Le **librerie di terze parti** sono sviluppate da altri programmatori Java e possono essere utilizzate per risolvere problemi specifici o per svolgere attività specifiche. Queste librerie possono essere scaricate da Internet e incluse nei propri progetti Java.

Alcune delle **librerie di terze parti** più utilizzate in Java sono:

* **Apache Commons**: una raccolta di librerie open source che forniscono funzionalità comuni come la manipolazione delle stringhe, la gestione delle date e delle ore e la gestione delle eccezioni.
* **Google Guava**: una raccolta di librerie open source che forniscono funzionalità comuni come la manipolazione delle stringhe, la gestione delle date e delle ore e la gestione delle eccezioni.
* **Jackson**: una libreria open source per la serializzazione e deserializzazione di oggetti JSON.
* **JUnit**: un framework di test unitario per il linguaggio di programmazione Java.
* **Log4j**: un framework di registrazione per il linguaggio di programmazione Java.

Ci sono molti vantaggi nell’utilizzare le **librerie di terze parti** in Java. Ecco alcuni dei vantaggi principali:

* **Risparmio di tempo:** le librerie di terze parti possono aiutare a risparmiare tempo nella scrittura del codice.
* **Migliore qualità del codice**: le librerie di terze parti sono spesso testate e utilizzate da molti programmatori, il che significa che sono generalmente più affidabili e di migliore qualità rispetto al codice scritto da zero.
* **Funzionalità avanzate**: le librerie di terze parti possono fornire funzionalità avanzate che non sono disponibili nelle librerie standard Java.
* **Supporto della comunità**: le librerie di terze parti sono spesso supportate da una comunità di sviluppatori che possono fornire assistenza e risolvere i problemi.

# importare le librerie

In Java, la parola chiave **“import”** viene utilizzata per importare classi da altri pacchetti. L’istruzione di importazione viene utilizzata per rendere disponibili le classi di un pacchetto in un altro pacchetto. Ad esempio, se si desidera utilizzare la classe Scanner del pacchetto **java.util** in un programma Java, è necessario importare la classe utilizzando l’istruzione di **import**.

```java
import java.util.Scanner;

public class Scanner{
    public static void main(String[] args) {
        Scanner myObj = new Scanner(System.in);
        System.out.println("Ingressa il tuo nome");

        String nome= myObj.nextLine();
        System.out.println("Il tuo nome è : " + nome);
    }
}
```

# package

Un **package** è un meccanismo per organizzare classi correlate e interfacce in un singolo spazio dei nomi. I **package** consentono di creare una gerarchia di pacchetti e di classi che possono essere utilizzati per organizzare il codice in modo logico e coerente.\
Per creare un **package** , è sufficiente definire delle classi che appartengono ad esso utilizzando l’espressione 
```java 
package nome_package;
``` 

e inserendo le stesse in opportune directory (in cui il separatore ‘.’ va sostituito con ‘/’).

Ad esempio, se si vuole creare un package chiamato **com.example.mio_package**, è necessario creare una directory chiamata **com**, all’interno della quale creare una directory chiamata **example**, e all’interno di quest’ultima creare una directory chiamata **mio_package**.

In ogni file .java che appartiene al package, è necessario inserire la dichiarazione del **package** come prima istruzione.

```java
package com.example.mio_package

public class MiaClasse {
    // corpo della classe
}
```

i vantaggi dei package sono:

* **Raggruppamento logico delle classi**: le classi che appartengono allo stesso package sono logicamente correlate tra loro e forniscono funzionalità simili.
* **Riduzione delle collisioni di nomi**: l’utilizzo dei package consente di evitare collisioni di nomi tra classi con lo stesso nome appartenenti a package diversi.
* **Controllo degli accessi**: i membri di una classe possono essere dichiarati pubblici o privati, ma anche protetti o visibili solo all’interno del package.
* **Riuso del codice**: i package possono essere utilizzati per organizzare librerie di classi riutilizzabili in diversi progetti.
