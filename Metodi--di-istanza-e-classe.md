I metodi in ambiente di una classe **Java** sono le funzioni della classe che definiscono il comportamento della classe. In **Java** esistono due tipi di metodo: 
* i **metodi di istanza**: valgono soltanto in alcune istanze e oggetti specifici.
* i **metodi di classe**.  valgono per tutte le istanze della classe.

# **Metodi di istanza**
```java
public class Veicolo{

  public void accelera()
  public void frena()
  public Veicolo ruotaDestra()
  public void ruotaSinistra()

}
```

# **Metodi di classe**
```java
public class Veicolo{

  // Questo metodo stampa il numero totale di veicoli creati.
  public static void stampaNumeroVeicoli()

  // Questo metodo stampa le informazioni di tutti i veicoli passati come parametro.
  public static void stampaVeicoli(Veicolo[] veicoli)

  // Questo metodo crea un nuovo veicolo con le informazioni passate come parametro e lo restituisce.
  public static Veicolo creaVeicolo(String marca, String modello, int anno)

  // Questo metodo elimina il veicolo passato come parametro.
  public static void eliminaVeicolo(Veicolo veicolo)

}
```
Per creare un **metodo**, questo deve essere inserito dentro una **classe**. Per prima cosa si deve specificare il tipo di dato di output che il metodo restituirà.
