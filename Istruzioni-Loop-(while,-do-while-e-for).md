In **Java**, <ins>ci sono tre tipi di istruzioni loop</ins>: il ciclo **while**, il ciclo **do-while** e il ciclo **for**.

# Ciclo while
Il ciclo **while** viene utilizzato quando non si conosce il numero di iterazioni necessarie per eseguire un blocco di codice. La sintassi del ciclo **while** è la seguente:
```java
int velocita = 0;

while (velocita < 100) {
    System.out.println("La velocità del veicolo è " + velocita);
    velocita += 10;
}
```
In questo esempio, la variabile velocita viene inizializzata a 0. Il ciclo while viene eseguito finché la velocità del veicolo è inferiore a 100. Ad ogni iterazione del ciclo, la velocità viene incrementata di 10. La velocità viene stampata a video ad ogni iterazione del ciclo.

# Ciclo do-while
Il ciclo **do-while** è simile al ciclo **while**, ma la differenza è che il blocco di codice viene eseguito almeno una volta prima di verificare la condizione. La sintassi del ciclo **do-while** è la seguente:
```java
int velocita = 0;
do {
    System.out.println("La velocità del veicolo è " + velocita);
    velocita += 10;
} 
```
In questo esempio, la variabile velocita viene inizializzata a 0. Il ciclo **do-while** viene eseguito finché la velocità del veicolo è inferiore a 100. Ad ogni iterazione del ciclo, la velocità viene incrementata di 10. La velocità viene stampata a video ad ogni iterazione del ciclo.

# Ciclo for
Il ciclo **for** viene utilizzato quando si conosce il numero di iterazioni necessarie per eseguire un blocco di codice. La sintassi del ciclo **for** è la seguente:
```java
for (int velocita = 0; velocita < 100; velocita += 10) {
    System.out.println("La velocità del veicolo è " + velocita);
}
```
In questo esempio, la variabile velocita viene inizializzata a 0. Il ciclo **for** viene eseguito finché la velocità del veicolo è inferiore a 100. Ad ogni iterazione del ciclo, la velocità viene incrementata di 10. La velocità viene stampata a video ad ogni iterazione del ciclo.
