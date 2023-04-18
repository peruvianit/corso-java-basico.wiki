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