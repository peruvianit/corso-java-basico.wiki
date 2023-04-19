In **Java** esistono quattro diversi tipi di modificatori di accesso:

* **Privato (private)**: un membro privato è accessibile nell’ambito della classe.
* **Predefinito (default)**: un membro senza modificatore di accesso è anche noto come package-private.
* **Protetto (protected)**: un membro protetto è accessibile all’interno di tutte le classi dello stesso pacchetto e delle sottoclassi degli altri pacchetti.
* **Pubblico (public)**: un membro pubblico è accessibile ovunque.

<br>

| Modificatore di accesso        | Classe| Package | Sottoclasse | Pubblico 
|--------------|:---------:|:----------:|:---------:|:----------:|
| Privato | Si | No | No| No |
| Predefinito| Si | Si | No| No |
| Protetto | Si | Si | Si | No |
| Pubblico | Si | Si |Si | Si |

<br>

```java
public class Veicolo {

    private String modello;
    int anno;
    protected String proprietario;
    public String targa;

    public Veicolo(String modello, int anno, String proprietario, String targa) {
        this.modello = modello;
        this.anno = anno;
        this.proprietario = proprietario;
        this.targa = targa;
    }

    private void metodoPrivato() {
        System.out.println("Questo è un metodo privato.");
    }

    void metodoDefault() {
        System.out.println("Questo è un metodo predefinito.");
    }

    protected void metodoProtetto() {
        System.out.println("Questo è un metodo protetto.");
    }

    public void metodoPubblico() {
        System.out.println("Questo è un metodo pubblico.");
    }
}
```
In questo esempio, abbiamo definito una **classe Veicolo** <ins>con quattro membri che utilizzano i diversi tipi di modificatori di accesso</ins>. La **variabile modello** è privata e quindi può essere acceduta solo all’interno della classe Veicolo. La **variabile anno** non ha alcun modificatore di accesso ed è quindi predefinita, il che significa che può essere acceduta all’interno dello stesso pacchetto. La **variabile proprietario** è protetta e può essere acceduta all’interno dello stesso pacchetto e dalle sottoclassi degli altri pacchetti. Infine, la **variabile targa** è pubblica e può essere acceduta ovunque.
