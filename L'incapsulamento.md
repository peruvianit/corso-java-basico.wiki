**L’incapsulamento** in **Java** è uno dei quattro concetti di programmazione orientata agli oggetti che consiste nel raggruppare dati (variabili) e codice (metodi) insieme come una singola unità. **L’incapsulamento** nasconde i dettagli di implementazione agli utenti e rende le classi più robuste, indipendenti e riusabili. In **Java**, l’incapsulamento si realizza attraverso il concetto di classe, che contiene variabili e metodi che gestiscono i dati. Le variabili di una **classe** sono nascoste alle altre classi e si accede a esse solo tramite i metodi della stessa **classe**.

Esempio di utilizzo di **incapsulamento** per la classe **Veicolo**:
```java
public class Veicolo {
  private String modello;
  private int anno;
  private String colore;

  public Veicolo(String modello, int anno, String colore) {
    this.modello = modello;
    this.anno = anno;
    this.colore = colore;
  }

  public String getModello() {
    return modello;
  }

  public int getAnno() {
    return anno;
  }

  public String getColore() {
    return colore;
  }

}
```

In questo esempio, abbiamo dichiarato le variabili di istanza modello, anno e colore come private e abbiamo fornito i metodi getter per accedere a queste variabili. In questo modo, gli utenti della classe Veicolo non possono accedere direttamente alle variabili di istanza, ma devono utilizzare i metodi getter.

Alcuni vantaggi dell’**incapsulamento**:

* **Riduzione della complessità**: aiuta a ridurre la complessità del codice, nascondendo i dettagli di implementazione agli utenti della classe.

* **Miglioramento della sicurezza**: aiuta a migliorare la sicurezza del codice, impedendo agli utenti della classe di accedere direttamente alle variabili di istanza.

* **Miglioramento della manutenibilità**: aiuta a migliorare la manutenibilità del codice, consentendo di modificare l’implementazione interna della classe senza influire sul codice che utilizza la classe.

* **Miglioramento della riusabilità**: aiuta a migliorare la riusabilità del codice, consentendo di utilizzare la classe in diversi contesti senza dover modificare il codice che utilizza la classe.