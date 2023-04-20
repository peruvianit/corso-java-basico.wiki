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
