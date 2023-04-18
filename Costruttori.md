In Java, **i costruttori** sono metodi speciali utilizzati per inizializzare gli oggetti. Il **costruttore** deve avere lo stesso nome della **classe** e non può avere un altro nome. Il **costruttore** crea una nuova istanza (oggetto) della **classe** e <ins>inizializza lo stato dell’oggetto appena creato</ins>. Nel costruttore non si deve specificare il tipo del valore di ritorno e non è possibile nemmeno usare void.

In **Java**, i costruttori possono essere suddivisi in 3 tipi:

1. **Costruttore No-Arg**: è un costruttore senza argomenti.
2. **Costruttore parametrizzato**: è un costruttore con argomenti.
3. **Costruttore predefinito**: è un costruttore senza argomenti che viene fornito implicitamente dal compilatore se non viene definito alcun costruttore.

Per usare un **costruttore** in **Java**, devi prima creare una **classe**. Un **costruttore** è un metodo speciale che viene chiamato quando viene creato un oggetto. Il **costruttore** ha lo stesso nome della classe e non ha un tipo di ritorno.

Per invocare il costruttore, usa l’operatore **new**. Ad esempio, se hai una classe chiamata Veicolo vuoi creare un nuovo oggetto di quella **classe**, puoi farlo in questo modo:
```java
Veicolo  ferrari = new Veicolo ();
```

Questo chiama il **costruttore** di Veicolo e crea un nuovo oggetto di quella **classe**.I vantaggi dell’uso dei costruttori sono che consentono di inizializzare gli oggetti con valori predefiniti. Inoltre, i costruttori possono essere utilizzati per eseguire altre operazioni di inizializzazione necessarie per l’oggetto.

Esempio di costruttore in Java con la classe Veicolo:
```java
public class Veicolo {
  private String tipo;
  private String modello;
  private int anno;

  public Veicolo(String tipo, String modello, int anno) {
    this.tipo = tipo;
    this.modello = modello;
    this.anno = anno;
  }

  public String getTipo() {
    return tipo;
  }

  public void setTipo(String tipo) {
    this.tipo = tipo;
  }

  public String getModello() {
    return modello;
  }

  public void setModello(String modello) {
    this.modello = modello;
  }

  public int getAnno() {
    return anno;
  }

  public void setAnno(int anno) {
    this.anno = anno;
  }
}
```
In questo esempio, la classe Veicolo ha tre variabili di istanza: tipo, modello e anno. Il **costruttore** della classe prende tre parametri: tipo, modello e anno. Quando viene creato un nuovo oggetto della classe Veicolo, il **costruttore** viene chiamato automaticamente e inizializza le variabili di istanza con i valori passati come parametri.
