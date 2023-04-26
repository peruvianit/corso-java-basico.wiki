I **getter** e i **setter** sono metodi che vengono utilizzati per proteggere i dati all’interno delle classi in Java. I metodi **getter** restituiscono il valore di una variabile di istanza, mentre i metodi **setter** ne impostano o aggiornano il valore. In questo modo, i dati sono protetti e non possono essere modificati dall’esterno della classe.

Per esempio, se hai una classe “Veicolo ” con una variabile di istanza “tipo”, puoi creare un metodo **getter** chiamato “getTipo()” che restituisce il valore della variabile “tipo”. In questo modo, puoi accedere al valore della variabile “tipo” dall’esterno della classe.

Un metodo **setter** invece, come ad esempio “setTipo(String tipo)”, viene utilizzato per impostare il valore della variabile di istanza “tipo”. In questo modo, puoi modificare il valore della variabile “tipo” dall’esterno della classe.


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