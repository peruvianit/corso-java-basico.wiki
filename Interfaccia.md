**Un’interfaccia** in Java è un insieme di nomi di metodi astratti che possono essere implementati su più classi. Per dichiarare una classe che implementa **un’interfaccia** in Java, si utilizza la parola chiave **implements**. **L'interfacce** sono utilizzate per definire un contratto tra le classi che le implementano. Ogni classe che implementa **l’interfaccia** definisce i metodi in modo diverso dalle altre classi che implementano la stessa **interfaccia**. In altre parole, quando una classe implementa un’**interfaccia**, si impegna a fornire un’implementazione per tutti i metodi definiti nell’**interfaccia**.

L'**interfacce** non possono essere usate per creare oggetti, sono classi astratte con metodi senza corpo.

Esempio di come utilizzare **l’interfaccia** Veicolo:
```java
interface Veicolo {
    void accelera();
    void frena();
}

class Auto implements Veicolo {
    public void accelera() {
        System.out.println("L'auto accelera.");
    }

    public void frena() {
        System.out.println("L'auto frena.");
    }
}

class Moto implements Veicolo {
    public void accelera() {
        System.out.println("La moto accelera.");
    }

    public void frena() {
        System.out.println("La moto frena.");
    }
}

public class Main {
    public static void main(String[] args) {
        Auto auto = new Auto();
        Moto moto = new Moto();

        auto.accelera();
        auto.frena();

        moto.accelera();
        moto.frena();
    }
}
```
In questo esempio, abbiamo definito **l’interfaccia** Veicolo con i metodi **accelera()** e **frena()**. Abbiamo poi creato due classi, Auto e Moto, che implementano l’interfaccia Veicolo. Ogni classe definisce i metodi in modo diverso, ma entrambe implementano i metodi definiti nell’interfaccia.

# Differenze tra un'interfaccia e una classe astratta
**L'interfacce** e le classi astratte sono entrambe utilizzate per definire un contratto tra le classi che le implementano. Tuttavia, ci sono alcune differenze tra le due:

* Una classe astratta può fornire un’implementazione parziale dei metodi definiti al suo interno, mentre un’interfaccia non può fornire alcuna implementazione.
* Una classe può estendere solo una classe astratta, ma può implementare più di un’interfaccia.
* Una classe astratta può avere costruttori, mentre un’interfaccia non può.
* In generale, si utilizza una classe astratta quando si vuole fornire un’implementazione di base per un insieme di classi correlate, mentre si utilizza un’interfaccia quando si vuole definire un contratto comune tra classi che non sono necessariamente correlate.
