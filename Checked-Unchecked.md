In Java, **le eccezioni** sono oggetti che rappresentano situazioni anomale che si verificano durante l’esecuzione di un programma. Quando si verifica una situazione anomala, il metodo in cui si è verificata **l’eccezione** genera un oggetto **eccezione** e lo lancia. L’oggetto **eccezione** viene quindi passato al metodo chiamante.\
In Java, le **eccezioni** sono divise in due categorie: 
* **checked**: estendono della classe Execption.
* **unchecked**: estendono la classe RuntimeException o Error. 
![checked/unchecked](https://github.com/peruvianit/corso-java-basico/blob/main/wiki/checked-unchecked-00.jpg)
>La classe **Throwable** è la superclasse di tutti gli errori e le eccezioni nel linguaggio Java. Solo gli oggetti che sono istanze di questa classe (o di una delle sue sottoclassi) vengono lanciati dalla Java Virtual Machine o possono essere lanciati con la parola chiave **throw**.\
Le due sottoclassi dirette di **Throwable** sono **Exception** ed **Error**.\
La classe **Exception** in Java è una classe predefinita che rappresenta le eccezioni che possono essere generate durante l’esecuzione di un programma Java. Le eccezioni sono oggetti che rappresentano condizioni anomale che si verificano durante l’esecuzione di un programma.\
La classe **Error** dovrebbe essere riservata per situazioni anomale legate a malfunzionamenti della macchina virtuale Java; in genere, queste non dovrebbero essere gestite, perché corrispondono a situazioni che per definizione si considerano irrecuperabili.
# Checked

Le **eccezioni checked** sono quelle che devono essere gestite dal metodo chiamante e che si riferiscono a condizioni recuperabili. 

Esempio di un metodo frena per la classe Veicolo che gestisce una **eccezione checked**:

```java
public class Veicolo {
    public void frena() throws Exception {
        // codice per frenare il veicolo
        throw new Exception("Errore durante la frenata");
    }
}
```

In questo esempio, il metodo frena() della classe Veicolo lancia un’**eccezione** di tipo Exception. <ins>La parola chiave **“throws”** indica che il metodo può generare un’eccezione e che questa eccezione deve essere gestita dal chiamante del metodo</ins>.

# Unchecked

Al contrario, le **eccezioni unchecked** sono quelle che non possono essere gestite dal metodo chiamante e si riferiscono a condizioni non recuperabili, generalmente dovute ad errori di programmazione (_queste **eccezioni** non sono controllate a tempo di compilazione e possono essere lanciate in qualsiasi momento durante l’esecuzione del programma_).

Esempio di un metodo frena che gestisce una **eccezione unchecked** in Java:

```java
public class Veicolo {
    public void frena() {
        // codice per frenare il veicolo
        throw new RuntimeException("Errore durante la frenata");
    }
}
```
In questo esempio, il metodo frena() della classe Veicolo lancia un’**eccezione** di tipo RuntimeException. <ins>Questo tipo di eccezione è **unchecked** e non richiede che il chiamante del metodo gestisca l’eccezione.</ins>