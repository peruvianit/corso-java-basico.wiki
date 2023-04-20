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

Il comando **System.out.print()** è un metodo di **Java** che consente di stampare un output sulla console. Questo metodo può gestire i caratteri **speciali** e **gli emoticonos** in modo corretto se si utilizza la codifica **UTF-8**.

La codifica **UTF-8** è una codifica di caratteri Unicode che utilizza da 1 a 4 byte per rappresentare ogni carattere. Ciò significa che può rappresentare tutti i caratteri **Unicode**, inclusi quelli speciali e gli emoticonos.

Per esempio, se si vuole stampare un emoticono come 😊, si può scrivere il seguente codice:
```java
System.out.print("Questo è un emoticono: \uD83D\uDE0A");
```
Il risultato sarà:
```java
Questo è un emoticono: 😊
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