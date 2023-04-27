Le **funzioni** in **Java** sono chiamate **metodi**. Un **metodo** è un blocco di codice che viene eseguito solo quando viene chiamato.

La sintassi per la definizione di un metodo è la seguente:
```java
tipo_di_dato nome_del_metodo (lista_di_parametri) {
  // blocco di codice da eseguire
  return valore_di_ritorno;
}
```
Il <ins>tipo di dato indica il tipo di valore che il metodo restituisce</ins>. Il **nome del metodo** è il nome che si vuole assegnare al metodo. La **lista di parametri** è l’elenco dei parametri che il metodo accetta. Il blocco di codice è il codice che viene eseguito quando il metodo viene chiamato. Il **valore di ritorno** è il valore che il metodo restituisce.

Esempio di funzione:
```java
public void accelera(double incrementoVelocita) {
    velocita += incrementoVelocita;
}
```
In questo esempio il metodo “accelera” che accetta un parametro “incrementoVelocita” e aumenta la velocità del veicolo di tale valore.

Ci sono diversi vantaggi nell’utilizzo di funzioni in **Java**:

1. **Riutilizzo del codice**: le funzioni consentono di scrivere il codice una volta e riutilizzarlo in più parti del programma.
2. **Facilità di manutenzione**: le funzioni consentono di suddividere il codice in blocchi più piccoli e gestibili, semplificando la manutenzione del codice.
3. **Leggibilità del codice**: le funzioni consentono di suddividere il codice in blocchi più piccoli e leggibili, semplificando la comprensione del codice.
4. **Riduzione della complessità**: le funzioni consentono di suddividere il codice in blocchi più piccoli e gestibili, riducendo la complessità del codice.

# Funzioni ricorsive

Le **funzioni ricorsive** sono funzioni che richiamano se stesse. In Java, una **funzione ricorsiva** è una funzione che chiama se stessa per risolvere un problema. Questo tipo di funzioni può essere molto utile per risolvere problemi complessi in modo efficiente.

Ad esempio, una **funzione ricorsiva** potrebbe essere utilizzata per calcolare il fattoriale di un numero. Il fattoriale di un numero è il prodotto di tutti i numeri interi positivi da 1 a quel numero. Ad esempio, il fattoriale di 5 è 5 x 4 x 3 x 2 x 1 = 120.

Esempio per calcolare il fattoriale di un numero utilizzando una **funzione ricorsiva**:

```java
public static int factorial(int n) {
    if (n == 0) {
        return 1;
    } else {
        return n * factorial(n - 1);
    }
}
```

In questo esempio, la funzione factorial richiama se stessa con un valore decrementato di uno fino a quando non raggiunge il caso base (quando n è uguale a zero). Quando viene raggiunto il caso base, la funzione restituisce il valore 1 e **la chiamata ricorsiva** viene risolta.

> le **funzioni ricorsive** possono essere meno efficienti delle soluzioni iterative per alcuni problemi. Possono causare <ins>problemi di stack overflow</ins> se non sono scritte correttamente.