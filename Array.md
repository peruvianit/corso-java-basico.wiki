In **Java**, un **array** è un contenitore che permette di gestire una sequenza di lunghezza fissa di elementi tutti del medesimo tipo. Il numero di elementi in un array, detto **lunghezza dell’array**, deve essere dichiarato al momento della sua allocazione e non può essere cambiato.
![Array](https://github.com/peruvianit/corso-java-basico/blob/main/wiki/array-00.jpg)\
Per dichiarare un **array** in Java, è necessario specificare il tipo degli elementi dell’**array** e la sua lunghezza. Ad esempio, per dichiarare un **array** di interi con una lunghezza di 5 elementi, si può utilizzare il seguente codice:
```java
int[] numeri = new int[5];
```
Per accedere agli elementi dell’**array**, si utilizza l’indice dell’elemento desiderato. Gli indici degli elementi dell’**array** partono da 0 e vanno fino alla lunghezza dell’**array** meno uno.

Per assegnare un valore a un elemento dell’**array**, devi utilizzare l’indice dell’elemento desiderato. Ad esempio, per assegnare il valore 10 al primo elemento dell’**array** numeri, si può utilizzare il seguente codice:
```java
numeri[0] = 10;
```
Per accedere al valore di un elemento dell’**array**, devi utilizzare l’indice dell’elemento desiderato. Ad esempio, per accedere al valore del primo elemento dell’**array** numeri, si può utilizzare il seguente codice:
```java
int primoNumero = numeri[0];
```