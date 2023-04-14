In **Java**, una variabile è un contenitore che memorizza un valore. Ogni variabile ha un tipo associato che definisce le caratteristiche dei valori che la variabile può assumere. Ad esempio, una variabile di tipo **numerico** può contenere il valore 42 ma non il **testo** "quarantadue". In **Java** si distinguono tre tipi di variabili: **variabili locali, variabili di istanza e variabili di classe**.

Le variabili locali sono dichiarate all’interno di un metodo e sono utilizzate solo all’interno del metodo stesso. Le variabili di istanza sono dichiarate all’interno di una classe ma all’esterno dei metodi e sono utilizzate da tutti i metodi della classe. Le variabili di classe sono dichiarate all’interno di una classe ma all’esterno dei metodi e sono utilizzate da tutti i metodi della classe.

Ci sono dati primitivi e non primitivi. I tipi di dati primitivi sono predefiniti in Java e hanno sempre un valore. I tipi non primitivi sono invece definiti dall’utente e possono essere **null**. Inoltre, i tipi primitivi iniziano con una lettera minuscola mentre i tipi non primitivi iniziano con una lettera maiuscola1.

Java definisce <ins>**8** tipi di dati primitivi</ins> che sono:

**byte**: tipo intero a 8-bit con segno; valori da -128 a 127\
**short**: tipo intero a 16-bit con segno; valori da -32.768 a 32.767\
**int**: tipo intero a 32-bit con segno; valori da -2.147.483.648 a 2.147.483.647\
**long**: tipo intero a 64-bit con segno; valori da -9.223.372.036.854.775.808 a 9.223.372.036.854.775.807\
**float**: tipo floating point a 32-bit; valori da ±1,4 x 10^-45 a ±3,4 x 10^38\
**double**: tipo floating point a 64-bit; valori da ±4,9 x 10^-324 a ±1,8 x 10^308\
**char**: tipo carattere Unicode a 16-bit; valori da ‘\u0000’ (o zero) a ‘\uffff’\
**boolean**: tipo logico che può assumere solo i valori true o false\

In Java, le variabili vengono dichiarate specificando il tipo di dato della variabile e il nome della variabile. Ad esempio, per dichiarare una variabile di tipo intero chiamata “numero”, si può scrivere:

```java
int numero;
```

In questo modo si dichiara una variabile di tipo intero chiamata “numero” che può contenere un valore intero.