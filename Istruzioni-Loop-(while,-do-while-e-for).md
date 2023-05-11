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
} (velocita < 100)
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

# Break e Continue

Le parole chiave **break** e continue sono due istruzioni di controllo di flusso in Java che vengono utilizzate all’interno dei cicli (**for, while, do-while**) per modificare il comportamento del ciclo stesso.

La parola chiave **break** viene utilizzata per interrompere l’esecuzione del ciclo corrente e uscire dal ciclo. In altre parole, quando viene eseguita l’istruzione **break**, il controllo viene trasferito alla prima istruzione successiva al ciclo.

La parola chiave **continue**, invece, viene utilizzata per saltare l’iterazione corrente del ciclo e passare alla successiva. In altre parole, quando viene eseguita l’istruzione continue, il controllo viene trasferito alla condizione di controllo del ciclo.

Esempio utilizzando la parola chiave **break**:
```java
int velocita = 0;

while (true) {
    System.out.println("La velocità del veicolo è " + velocita);
    velocita += 10;
    if (velocita >= 100) {
        break;
    }    
}
```
In questo esempio, la variabile velocita viene inizializzata a 0. Il **ciclo while** viene eseguito finché la velocità del veicolo è inferiore a 100. Ad ogni iterazione del ciclo, la velocità viene incrementata di 10. La velocità viene stampata a video ad ogni iterazione del ciclo. Quando la velocità raggiunge o supera il valore di 100, il ciclo viene interrotto utilizzando la parola chiave break.

Invece lo stesso esempio utilizzando il ciclo for e la parola chiave continue:
```java
for (int velocita = 0; velocita < 100; velocita += 10) {
    if (velocita == 30 || velocita == 70) {
        continue;
    }
    System.out.println("La velocità del veicolo è " + velocita);    
}
```
In questo esempio, la variabile velocita viene inizializzata a 0. Il **ciclo for** viene eseguito finché la velocità del veicolo è inferiore a 100. Ad ogni iterazione del ciclo, la velocità viene incrementata di 10. Se la velocità è uguale a 30 o a 70, il ciclo salta l’iterazione corrente utilizzando la parola chiave continue. La velocità viene stampata a video ad ogni iterazione del ciclo.

