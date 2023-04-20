Un **ArrayList** è una classe di Java che rappresenta una lista ordinata di elementi che possono essere duplicati. A differenza degli array, gli **ArrayList** sono dinamici e possono essere ridimensionati automaticamente quando necessario. Inoltre, gli **ArrayList** forniscono metodi per l’aggiunta e la rimozione di elementi dalla lista.

> **ArrayList** è una classe generica, il che significa che può contenere <ins>oggetti di qualsiasi tipo</ins>.\
Una **classe generica** in Java è una classe che può essere usata come base per creare una varietà di classi più specifiche. La definizione di una classe generica si esprime con la sintassi: **ClassName<T>** dove **T** è un tipo utilizzabile nella classe e nei suoi metodi. I tipi generici ci permettono di definire classi e metodi con attributi e parametri di tipo astratto. In questo modo possiamo scrivere una sola classe o metodo che gestisce un qualsiasi tipo di dato.

Esempio di come utilizzare la classe Veicolo con ArrayList:

```java
import java.util.ArrayList;

public class Main {
  public static void main(String[] args) {
    // Creazione di un nuovo ArrayList
    ArrayList<Veicolo> veicoli = new ArrayList<Veicolo>();

    // Aggiunta di elementi all'ArrayList
    veicoli.add(new Veicolo("Auto"));
    veicoli.add(new Veicolo("Moto"));
    veicoli.add(new Veicolo("Bici"));

    // Stampa degli elementi dell'ArrayList
    for (Veicolo v : veicoli) {
      System.out.println(v.getTipo());
    }
  }
}

class Veicolo {
  private String tipo;

  public Veicolo(String tipo) {
    this.tipo = tipo;
  }

  public String getTipo() {
    return this.tipo;
  }
}
```
Ecco una lista dei metodi più utilizzati dall’oggetto **ArrayList**:

* **add(Object o)**: Aggiunge l’elemento specificato alla fine di questa lista.
* **add(int index, Object element)**: Inserisce l’elemento specificato in questa lista in una posizione specifica.
* **clear()**: Rimuove tutti gli elementi da questa lista.
* **contains(Object o)**: Restituisce true se questa lista contiene l’elemento specificato.
* **get(int index)**: Restituisce l’elemento nella posizione specificata in questa lista.
* **indexOf(Object o)**: Restituisce l’indice della prima occorrenza dell’elemento specificato in questa lista, o -1 se questa lista non contiene l’elemento.
* **isEmpty()**: Restituisce true se questa lista non contiene elementi.
* **remove(int index)**: Rimuove l’elemento nella posizione specificata in questa lista.
* **remove(Object o)**: Rimuove la prima occorrenza dell’elemento specificato da questa lista, se presente.
* **set(int index, Object element)**: Sostituisce l’elemento nella posizione specificata in questa lista con l’elemento specificato.
* **size()**: Restituisce il numero di elementi in questa lista.
