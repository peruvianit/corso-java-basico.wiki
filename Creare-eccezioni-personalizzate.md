In Java, è possibile creare eccezioni personalizzate per gestire situazioni specifiche all’interno del proprio codice. Per creare una nuova eccezione personalizzata, è necessario creare una nuova classe che estenda la classe **Exception** o una delle sue sottoclassi.

# Checked
Ad esempio, se si vuole creare un’eccezione personalizzata per gestire il caso in cui un utente inserisce un valore negativo in un campo di input numerico, si può creare una nuova classe chiamata **NegativeNumberException** che estende la classe **Exception**. La classe **NegativeNumberException**di tipo ([checked](https://github.com/peruvianit/corso-java-basico/wiki/Checked-Unchecked#checked)) potrebbe avere un costruttore che accetta una stringa come parametro per fornire un messaggio di errore personalizzato.
```java
public class NegativeNumberException extends Exception {
    public NegativeNumberException(String message) {
        super(message);
    }
}
```

Per generare un’eccezione personalizzata all’interno del proprio codice, si può utilizzare la parola chiave **throw** seguita dall’istanza dell’eccezione personalizzata. Ad esempio:

```java
public void stampaNumero(int numero) throws NegativeNumberException{
    if (numero < 0) {
        throw new NegativeNumberException("Il numero deve essere positivo");
    }

    System.out.println("Il numero è " + numero);

}
```
# Unchecked
Per utilizzare lo stesso esempio con un’eccezione non controllata ([unchecked](https://github.com/peruvianit/corso-java-basico/wiki/Checked-Unchecked#unchecked)), è necessario estendere la classe **RuntimeException**, è possibile farlo come segue:

```java
public class NegativeNumberException extends RuntimeException {
    public NegativeNumberException(String message) {
        super(message);
    }
}
```

Per generare un’eccezione personalizzata  non controllata all’interno del proprio codice, <ins>non serve utilizzare</ins> la parola chiave **throw**. Ad esempio:

```java
public void stampaNumero(int numero){
    if (numero < 0) {
        throw new NegativeNumberException("Il numero deve essere positivo");
    }

    System.out.println("Il numero è " + numero);

}
```