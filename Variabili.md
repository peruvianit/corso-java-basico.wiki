In **Java**, una **variabile** è un contenitore che memorizza un valore. Ogni variabile ha un tipo associato che definisce le caratteristiche dei valori che la **variabile** può assumere. Ad esempio, una variabile di tipo **numerico** può contenere il valore 42 ma non il **testo** "quarantadue". In **Java** si distinguono tre tipi di variabili: **variabili locali, variabili di istanza e variabili di classe**.

Le **variabili** locali sono dichiarate all’interno di un metodo e sono utilizzate solo all’interno del metodo stesso. Le **variabili** di istanza sono dichiarate all’interno di una classe ma all’esterno dei metodi e sono utilizzate da tutti i metodi della classe. Le **variabili** di classe sono dichiarate all’interno di una classe ma all’esterno dei metodi e sono utilizzate da tutti i metodi della classe.

In Java, le **variabili** devono essere dichiarate in formato **“lowerCamelCase”**. Questo significa che il nome della **variabile** deve iniziare con una lettera minuscola e le parole successive devono iniziare con una lettera maiuscola. Ad esempio:
```java
String marca;
String modello;
int annoDiProduzione;
```

In Java, ci sono alcuni caratteri che non sono permessi quando si dichiarano le **variabili**. Ad esempio, non è possibile utilizzare spazi o caratteri speciali come punti interrogativi o asterischi nei nomi delle variabili.

Il nome della **variabile** deve iniziare con una lettera minuscola o una lettera maiuscola e può contenere solo lettere, numeri e il carattere di sottolineatura “_”. Inoltre, il nome della variabile non può essere una parola chiave riservata di **Java**.

Ecco un elenco delle parole chiave riservate di **Java**:

|<!-- -->|<!-- -->|<!-- -->|<!-- -->|<!-- -->|<!-- -->|<!-- -->|<!-- -->|<!-- -->|
|:-------------:|:----------:|:-----------:|:-------------:|:----------:|:-----------:|:-------------:|:----------:|:-----------:|
| abstract | assert | boolean | break | byte | case | catch | char | class | 
| const | continue | default | do | double | else | enum | extends | final |
| finally | float | for | goto | if | implements | import | instanceof | int |
| interface | long | native | new | null | package | private | protected | public |
| return | short | static | strictfp | super | switch | synchronized | this | throw |
| throws | transient | try | void | volatile| while 
  
alcuni consigli per scegliere un buon nome per una variabile in **Java**:

* Usa nomi descrittivi e significativi che riflettano il contenuto della **variabile**.
* Usa nomi che siano facili da leggere e pronunciare.
* Usa la convenzione di denominazione Java: il nome della variabile dovrebbe iniziare con una lettera minuscola e le parole successive dovrebbero iniziare con una lettera maiuscola **(notazione lowerCamelCase)**.
* Evita di usare parole chiave riservate di Java come nomi di variabili.

# Constante
Una **costante** è un valore che non può essere modificato una volta assegnato. Per definire costanti in Java è possibile utilizzare il modificatore **“final”**. Una variabile dichiarata **final** si comporta come una costante. 

Esempio di come si definisce una costante:
```java
final int COSTANTE = 10;
```
In questo esempio, “COSTANTE” è il nome della costante e “10” è il valore assegnato ad essa. La parola chiave **“final”** indica che la variabile non può essere modificata.