La **sovraccarica di metodi** in **Java** è una funzionalità che consente di definire più metodi con lo stesso nome ma con parametri diversi all’interno della stessa classe. Questo significa che è possibile definire due o più metodi all’interno della stessa classe che condividono lo stesso nome ma hanno dichiarazioni di parametri diverse. Ad esempio, se si ha una classe Veicolo, si potrebbe definire un metodo chiamato “accelera” che accetta un parametro di tipo int per la velocità e un altro metodo chiamato “accelera” che accetta un parametro di tipo float per la velocità massima.
```java
public class Veicolo {
    public void accelera(int velocita) {
        System.out.println("Accelerazione a " + velocita + " km/h");
    }

    public void accelera(float velocitaMassima) {
        System.out.println("Accelerazione a " + velocitaMassima + " km/h");
    }
}
```
In questo modo, quando si chiama il metodo “accelera”, il compilatore Java selezionerà automaticamente il metodo corretto in base ai parametri passati al metodo. Questo processo viene definito sovraccarico di metodo.

Regole principali per la sovraccarica dei metodi in **Java**:

* I metodi devono avere lo stesso nome all’interno della stessa classe.
* Due o più metodi possono essere sovraccaricati sulla base di firme diverse, ovvero il numero di parametri, i tipi di dati dei parametri e la sequenza dei parametri devono essere diversi.
* I metodi sovraccaricati possono avere tipi di ritorno diversi, ma questo non è sufficiente per la sovraccarica del metodo.
* I metodi sovraccaricati possono avere modificatori di accesso diversi.
* I metodi sovraccaricati possono lanciare eccezioni diverse.