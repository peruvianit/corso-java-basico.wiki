**L’ereditarietà** in **Java** è un meccanismo che permette di definire una nuova classe basata su una classe esistente. <ins>La nuova classe eredita tutti i campi e i metodi della classe esistente e può aggiungere i propri campi e metodi</ins>.\
**L’ereditarietà** viene realizzata tramite la parola chiave **“extends”** seguita dal nome della classe nella dichiarazione della classe.

Per esempio, la classe Veicolo potrebbe essere definita come una classe base per tutte le classi di veicoli come Auto, Moto, Bicicletta ecc. La classe Veicolo potrebbe contenere i campi e i metodi comuni a tutti i veicoli come il numero di ruote, la velocità massima, il peso ecc. Le classi derivate come Auto o Moto possono ereditare questi campi e metodi e aggiungere i propri campi e metodi specifici.

Esempio di come si può utilizzare l’ereditarietà per la classe Veicolo:
```java
public class Veicolo {
    private int numeroRuote;
    private int velocitaMassima;
    private int peso;

    public Veicolo(int numeroRuote, int velocitaMassima, int peso) {
        this.numeroRuote = numeroRuote;
        this.velocitaMassima = velocitaMassima;
        this.peso = peso;
    }

    public int getNumeroRuote() {
        return numeroRuote;
    }

    public void setNumeroRuote(int numeroRuote) {
        this.numeroRuote = numeroRuote;
    }

    public int getVelocitaMassima() {
        return velocitaMassima;
    }

    public void setVelocitaMassima(int velocitaMassima) {
        this.velocitaMassima = velocitaMassima;
    }

    public int getPeso() {
        return peso;
    }

    public void setPeso(int peso) {
        this.peso = peso;
    }
}

public class Auto extends Veicolo {
    private String marca;
    private String modello;

    public Auto(int numeroRuote, int velocitaMassima, int peso, String marca, String modello) {
        super(numeroRuote, velocitaMassima, peso);
        this.marca = marca;
        this.modello = modello;
    }

    public String getMarca() {
        return marca;
    }

    public void setMarca(String marca) {
        this.marca = marca;
    }

    public String getModello() {
        return modello;
    }

    public void setModello(String modello) {
        this.modello = modello;
    }
}
```

Nell’esempio sopra la classe Auto eredita tutti i campi e i metodi della classe Veicolo e aggiunge due nuovi campi: marca e modello.

> La parola chiave **“super”** in Java è correlata all’ereditarietà. L’ereditarietà è un concetto importante di programmazione orientata agli oggetti. Consente di utilizzare le proprietà e i metodi della classe già esistente in una nuova classe. La parola chiave **“super”** viene utilizzata per chiamare una funzione o un metodo nella superclasse.

# Classe Astratta
Una **classe astratta** è una classe che non può essere istanziata direttamente, ma può essere utilizzata come classe base per altre classi. Una classe astratta può contenere metodi astratti (senza implementazione) e metodi concreti (con implementazione).

Esempio di utilizzo della classe astratta Veicolo:
```java
abstract class Veicolo {
    private String targa;
    private String marca;
    private String modello;

    public Veicolo(String targa, String marca, String modello) {
        this.targa = targa;
        this.marca = marca;
        this.modello = modello;
    }

    public String getTarga() {
        return targa;
    }

    public void setTarga(String targa) {
        this.targa = targa;
    }

    public String getMarca() {
        return marca;
    }

    public void setMarca(String marca) {
        this.marca = marca;
    }

    public String getModello() {
        return modello;
    }

    public void setModello(String modello) {
        this.modello = modello;
    }

    public abstract void accelera();
}
```
In questo esempio, abbiamo definito la **classe astratta** Veicolo, che contiene i campi dati targa, marca e modello, nonché i relativi metodi getter e setter. <ins>Inoltre, abbiamo definito il metodo astratto accelera(), che deve essere implementato dalle sottoclassi</ins>.