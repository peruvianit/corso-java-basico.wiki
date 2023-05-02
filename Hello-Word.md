Ecco un esempio di codice per il classico **“Hello World”** in Java:

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

In questo esempio, abbiamo creato una classe chiamata **“HelloWorld”** che contiene un metodo chiamato “main”. Il metodo “main” è il punto di ingresso del programma e viene eseguito quando si avvia il programma.

All’interno del metodo “main”, abbiamo utilizzato il metodo “**println**” della classe “**System**” per stampare la stringa **“Hello, World!”** sulla console.

Il comando **System.out.print()** è un metodo di **Java** che consente di stampare un output sulla console. Questo metodo può gestire i caratteri **speciali** e **le emoticons** in modo corretto se si utilizza la codifica **UTF-8**.

La codifica **UTF-8** è una codifica di caratteri Unicode che utilizza da 1 a 4 byte per rappresentare ogni carattere. Ciò significa che può rappresentare tutti i caratteri **Unicode**, inclusi quelli speciali e le emoticons.

Per esempio, se si vuole stampare un emoticon come 😊, si può scrivere il seguente codice:
```java
System.out.print("Questa è un emoticon: \uD83D\uDE0A");
```
Il risultato sarà:
```java
Questa è un emoticon: 😊
```
# Indentazione 

L’**indentazione** del codice è una tecnica di buona programmazione per migliorare la leggibilità del codice sorgente. Consiste nell’utilizzare degli **spazi** o **tabulazioni** per distinguere gerarchicamente le diverse parti del codice sorgente. Grazie all’**indentazione** è più facile capire a colpo d’occhio se un’istruzione appartiene a un blocco di una struttura logica del programma (condizionata, di controllo o iterativa) e gli annidamenti. In questo modo, il codice sorgente è più leggibile e comprensibile per gli sviluppatori.\
Tuttavia, <ins>una convenzione comune è quella di utilizzare quattro spazi per l’indentazione</ins>. 

```java
public class HelloWorld {
4 ->public static void main(String[] args) {
8 ->    System.out.println("Hello, World!");
4 ->}
}
```

# Commenti

In Java ci sono due tipi di **commenti**: il commento su una sola riga che inizia con due barre oblique “//” e il commento su più righe che inizia con "/\*" e termina con "\*/".La differenza principale tra i due tipi di commenti è che il commento su una sola riga viene utilizzato per commentare una sola riga di codice, mentre il commento su più righe viene utilizzato per commentare più righe di codice.\
I **commenti** sono utilizzati per rendere il codice più leggibile e comprensibile. Inoltre, i commenti possono aiutare a spiegare il funzionamento del codice e a documentare il codice per gli altri programmatori.

Esempio di codice Java con commenti su una riga e su più righe:

```java
public class Main {
    public static void main(String[] args) {
        // Questa riga di codice stampa "Ciao mondo" sulla console
        System.out.println("Ciao mondo");

        /*
        * Questo è un commento su più righe.
        * Viene utilizzato per commentare più righe di codice.
        */
    }
}
```

> Quando si compila un programma Java, i **commenti** vengono ignorati dal compilatore e non vengono inclusi nel file di classe generato. I **commenti** vengono utilizzati solo per scopi di documentazione e non influiscono sul funzionamento del programma.

# Formattazione

Ci sono diversi modi per formattare le stringhe in Java. Alcuni dei metodi più comuni includono:

* **String.format()**: questo metodo accetta una stringa di formato e un elenco di argomenti che verranno formattati e restituiti come una nuova stringa.
* **System.out.printf()**: questo metodo funziona allo stesso modo di **String.format()**, ma invece di restituire una nuova stringa, stampa la stringa formattata sulla console.
* **La classe Formatter**: questa classe fornisce un’interfaccia per la formattazione delle stringhe simile a quella di **printf()** in C.

Uno dei modi più comuni è utilizzare il metodo **String.format()** e il flag “0”. Ad esempio, se vuoi formattare un numero intero con almeno 5 cifre, puoi usare il seguente codice:
```java
int num = 42;
String formatted = String.format("%05d", num);
System.out.println(formatted); // output: 00042
```
In questo esempio, la stringa di formato “%05d” indica che il numero deve essere formattato con almeno 5 cifre, riempiendo gli spazi vuoti con zeri.

Se vuoi formattare un numero con spazi invece di zeri, puoi utilizzare lo stesso metodo **String.format()** e il flag " ". Ad esempio:
```java
int num = 42;
String formatted = String.format("% 5d", num);
System.out.println(formatted); // output: "   42"
```
In questo esempio, la stringa di formato “% 5d” indica che il numero deve essere formattato con almeno 5 cifre, riempiendo gli spazi vuoti con spazi.

Per formattare una stringa in Java utilizzando **System.out.println**, è possibile utilizzare il metodo **printf()** di System.out. Il metodo **printf()** accetta una stringa di formato e un elenco di argomenti che verranno formattati e stampati sulla console.

Ad esempio, per stampare una stringa con un valore intero formattato come una stringa a 3 cifre con zeri iniziali, è possibile utilizzare il seguente codice:

```java
int value = 42;
System.out.printf("Value: %03d", value);
```

Questo codice stamperà “Value: 042” sulla console.

Alcuni esempi di formattazione con **System.out.printf()** per tutti i tipi primitivi in Java:
```java
// interi
int num = 42;
System.out.printf("%d", num); // output: 42

// interi con zeri iniziali
int num = 42;
System.out.printf("%05d", num); // output: 00042

// numeri in virgola mobile
double pi = Math.PI;
System.out.printf("%.2f", pi); // output: 3.14

// caratteri
char c = 'a';
System.out.printf("%c", c); // output: a

// booleani
boolean b = true;
System.out.printf("%b", b); // output: true
```
