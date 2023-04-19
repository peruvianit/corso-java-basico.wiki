Il metodo **toString()** è un metodo della classe Object di **Java** che restituisce una rappresentazione in formato stringa dell’oggetto su cui viene chiamato. Questo metodo può essere sovrascritto dalle classi figlie per fornire una rappresentazione più significativa dell’oggetto.

Il metodo **hashCode()** invece restituisce un valore intero che rappresenta l’**hash** code dell’oggetto su cui viene chiamato. Questo valore viene utilizzato dalle strutture dati come le tabelle **hash** <ins>per identificare l’oggetto in modo univoco</ins>.

Esempio di come utilizzare i metodi **toString()** e **hash()** in **Java**:
```java
public class Veicolo {
    private String marca;
    private String modello;
    private int anno;

    public Veicolo(String marca, String modello, int anno) {
        this.marca = marca;
        this.modello = modello;
        this.anno = anno;
    }

    @Override
    public String toString() {
        return "Veicolo{" +
                "marca='" + marca + '\'' +
                ", modello='" + modello + '\'' +
                ", anno=" + anno +
                '}';
    }

    @Override
    public int hashCode() {
        final int prime = 31;
        int result = 1;
        result = prime * result + ((marca == null) ? 0 : marca.hashCode());
        result = prime * result + ((modello == null) ? 0 : modello.hashCode());
        result = prime * result + anno;
        return result;
    }
}
```
In questo esempio, abbiamo definito una classe Veicolo con tre attributi: marca, modello e anno. Abbiamo poi sovrascritto i metodi **toString() e hash()** per restituire una rappresentazione in formato stringa dell’oggetto e il suo codice hash rispettivamente.

Il metodo **toString()** restituisce una stringa che contiene il valore degli attributi dell’oggetto, mentre il metodo **hash()** restituisce un intero che rappresenta il codice **hash** dell’oggetto.