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

# Array Bidimensionale

Un **array bidimensionale** in Java è un array che contiene altri array. In altre parole, è una matrice di elementi dello stesso tipo. Ad esempio, un **array bidimensionale** di interi può essere creato nel seguente modo:
```java
int[][] numeri = new int[3][3];
```

In questo caso abbiamo creato un **array bidimensionale** di interi chiamato “numeri” che contiene 9 elementi nulli (cioè non inizializzati). Per assegnare valori agli elementi dell’array, dovresti creare un nuovo oggetto per ogni elemento e assegnarlo all’array. Ad esempio:

```java
numeri[0][0] = 1;
numeri[0][1] = 2;
numeri[0][2] = 3;
numeri[1][0] = 4;
numeri[1][1] = 5;
numeri[1][2] = 6;
numeri[2][0] = 7;
numeri[2][1] = 8;
numeri[2][2] = 9;
```
In questo caso abbiamo assegnato valori agli elementi dell’array corrispondenti.

| | [0] | [1] | [2] |
|---|:-:|:-:|:-:|
|numeri[0]|1 | 2| 3 |
|numeri[1]|4 | 5 | 6 |
|numeri[2]| 7 | 8 | 9 |

# Inizializzazione
Ci sono diversi modi per **inizializzare** un array. Alcuni esempi:

* Dichiarare e inizializzare un array di una singola dimensione:
```java
int[] numeri = {1, 2, 3, 4, 5};
```

* Dichiarare e inizializzare un array multidimensionale:
```java
int[][] numeri = {{1, 2}, {3, 4}, {5, 6}};
```

* Dichiarare un array di una singola dimensione e inizializzarlo successivamente:
```java
int[] numeri;
numeri = new int[]{1, 2, 3, 4, 5};
```

* Dichiarare un array multidimensionale e inizializzarlo successivamente:
```java
int[][] numeri;
numeri = new int[][]{{1, 2}, {3, 4}, {5, 6}};
```