La classe **Map** in Java è un’interfaccia che rappresenta una mappa di coppie **chiave-valore**. In altre parole, una mappa è una collezione di coppie chiave-valore univoci, dove ogni chiave è associata a un valore.

Ci sono diverse implementazioni della classe **Map** in Java, come ad esempio **HashMap**, **TreeMap** e **LinkedHashMap**.

# HashMap

Per utilizzare l’oggetto **HashMap** di Java, è necessario creare un’istanza della classe **HashMap** e specificare il tipo di chiave e valore che si desidera utilizzare. Ad esempio:

```java
HashMap<String, Integer> map = new HashMap<String, Integer>();
```
In questo esempio, abbiamo creato un’istanza di **HashMap** che utilizza una chiave di tipo String e un valore di tipo Integer.

Per inserire elementi nell’**HashMap**, è possibile utilizzare il metodo put(). Ad esempio:
```java
map.put("chiaveUno", 1);
map.put("chiaveDue", 2);
map.put("chiaveTre", 3);
```
Per accedere agli elementi dell’**HashMap**, è possibile utilizzare il metodo get(). Ad esempio:
```java
Integer valore = map.get("chiaveUno");
```
Per verificare se una chiave è presente nell’**HashMap**, è possibile utilizzare il metodo containsKey(). Ad esempio:
```java
boolean presente = map.containsKey("chiaveUno");
```

# TreeMap

Per utilizzare l’oggetto **TreeMap** di Java, è necessario creare un’istanza della classe **TreeMap** e specificare il tipo di chiave e valore che si desidera utilizzare. Ad esempio:
```java
TreeMap<String, Integer> map = new TreeMap<String, Integer>();
```
In questo esempio, abbiamo creato un’istanza di **TreeMap** che utilizza una chiave di tipo String e un valore di tipo Integer.

Per inserire elementi nel **TreeMap**, è possibile utilizzare il metodo put(). Ad esempio:
```java
map.put("chiaveUno", 1);
map.put("chiaveDue", 2);
map.put("chiaveTre", 3);
```
Per accedere agli elementi del **TreeMap**, è possibile utilizzare il metodo get(). Ad esempio:

```java
Integer valore = map.get("chiaveUno");
```
Per verificare se una chiave è presente nel **TreeMap**, è possibile utilizzare il metodo containsKey(). Ad esempio:

```java
boolean presente = map.containsKey("chiaveUno");
```
# LinkedHashMap

Per utilizzare l’oggetto **LinkedHashMap** di Java, è necessario creare un’istanza della classe **LinkedHashMap** e specificare il tipo di chiave e valore che si desidera utilizzare. Ad esempio:
```java
LinkedHashMap<String, Integer> map = new LinkedHashMap<String, Integer>();
```
In questo esempio, abbiamo creato un’istanza di **LinkedHashMap** che utilizza una chiave di tipo String e un valore di tipo Integer.

Il **LinkedHashMap** è simile all’HashMap ma mantiene gli elementi nell’ordine in cui sono stati inseriti. Per inserire elementi nel **LinkedHashMap**, è possibile utilizzare il metodo put(). Ad esempio:

```java
map.put("chiaveUno", 1);
map.put("chiaveDue", 2);
map.put("chiaveTre", 3);
```
Per accedere agli elementi del **LinkedHashMap**, è possibile utilizzare il metodo get(). Ad esempio:

```java
Integer valore = map.get("chiaveUno");
```
Per verificare se una chiave è presente nel **LinkedHashMap**, è possibile utilizzare il metodo containsKey(). Ad esempio:

```java
boolean presente = map.containsKey("chiaveUno");
```

## Differenze principali tra HashMap, TreeMap e LinkedHashMap

Caratteristica | HashMap | TreeMap | LinkedHashMap
-- | -- | -- | --
Ordine degli elementi | Nessun ordine | Ordinati in base alla chiave | Inseriti nell’ordine
Velocità di inserimento e ricerca | Veloce | Più lento di HashMap ma più veloce di LinkedHashMap | Veloce
Velocità di iterazione sugli elementi | Più veloce di TreeMap e LinkedHashMap | Più veloce di HashMap e LinkedHashMap | Più lento di HashMap ma più veloce di TreeMap

# Iterazione

Esempio di iterazione di un **HashMap** in Java utilizzando come contesto una classe Veicolo:

```java
import java.util.HashMap;
import java.util.Map;

public class Veicolo {
    private String marca;
    private String modello;
    private int anno;

    public Veicolo(String marca, String modello, int anno) {
        this.marca = marca;
        this.modello = modello;
        this.anno = anno;
    }

    public static void main(String[] args) {
        Map<Integer, Veicolo> veicoli = new HashMap<>();
        veicoli.put(1, new Veicolo("Fiat", "Panda", 2010));
        veicoli.put(2, new Veicolo("Ford", "Fiesta", 2015));
        veicoli.put(3, new Veicolo("Renault", "Clio", 2018));

        for (Map.Entry<Integer, Veicolo> entry : veicoli.entrySet()) {
            System.out.println("Chiave: " + entry.getKey() + ". Valore: " + entry.getValue());
        }
    }
}
```
In questo esempio abbiamo creato una classe Veicolo con tre attributi: marca, modello e anno. Abbiamo poi creato un oggetto **HashMap** di tipo <Integer, Veicolo> e inserito tre oggetti Veicolo con chiavi 1, 2 e 3. Infine abbiamo iterato l’**HashMap** utilizzando un ciclo for-each e stampato la chiave e il valore di ogni elemento.

L’output dell’esempio è il seguente:

```java
Chiave: 1. Valore: Veicolo{marca='Fiat', modello='Panda', anno=2010}
Chiave: 2. Valore: Veicolo{marca='Ford', modello='Fiesta', anno=2015}
Chiave: 3. Valore: Veicolo{marca='Renault', modello='Clio', anno=2018}
```
Questo perché abbiamo stampato la chiave e il valore di ogni elemento dell’**HashMap** utilizzando un ciclo for-each.