In Java, il casting è il processo di **conversione di un tipo** di dato in un altro. Ci sono due tipi di casting in Java: 
* il **widening casting** (automatico) 
* il **narrowing casting** (manuale).

# widening casting

Il **widening casting** converte un tipo di dato più piccolo in uno più grande. Ad esempio, se hai una variabile di tipo int e vuoi assegnarla a una variabile di tipo double, puoi utilizzare il **widening casting**.

Esempio di widening casting:
```java
int numeroIntero = 10;
double numeroDouble = numeroIntero; // widening casting
```
In questo esempio, abbiamo una variabile di tipo int chiamata “numeroIntero” e una variabile di tipo double chiamata “numeroDouble”. Utilizzando il **widening casting**, assegniamo il valore della variabile “numeroIntero” alla variabile “numeroDouble”. In questo modo, il valore della variabile “numeroIntero” viene convertito in un valore di tipo double.

# narrowing casting

Il **narrowing casting** invece converte un tipo di dato più grande in uno più piccolo. Ad esempio, se hai una variabile di tipo double e vuoi assegnarla a una variabile di tipo int, puoi utilizzare il **narrowing casting**.

Esempio di narrowing casting in Java:
```java
double numeroDouble = 10.5;
int numeroIntero = (int) numeroDouble; // narrowing casting
```
In questo esempio, abbiamo una variabile di tipo double chiamata “numeroDouble” e una variabile di tipo int chiamata “numeroIntero”. Utilizzando il **narrowing casting**, assegniamo il valore della variabile “numeroDouble” alla variabile “numeroIntero”. In questo modo, il valore della variabile “numeroDouble” viene convertito in un valore di tipo int.

È importante notare che il **narrowing casting** può causare la perdita di informazioni. Ad esempio, se il valore della variabile “numeroDouble” è 10.5 e lo convertiamo in un valore di tipo int, il risultato sarà 10 e perderemo la parte decimale.