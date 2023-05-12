Le **classi generiche** in Java sono una funzionalità introdotta a partire dalla versione 5 del linguaggio, che permettono di definire classi, interfacce e metodi che possono lavorare con diversi tipi di dati. In altre parole, una classe generica è una classe parametrica, il cui tipo di dato è definito al momento della sua istanziazione.

Le **classi generiche** sono definite utilizzando un parametro di tipo, rappresentato da una lettera maiuscola tra parentesi angolari "<>" dopo il nome della classe. Ad esempio, la classe ArrayList è una classe generica che può contenere oggetti di qualsiasi tipo, definita come **ArrayList<E>**, dove "E" rappresenta il tipo degli elementi contenuti nella lista.

esempio di classe generica:
```java
ArrayList<String> lista = new ArrayList<String>();
ArrayList<Integer> lista = new ArrayList<Integer>();
ArrayList<Persona> lista = new ArrayList<Persona>();
```

Le classi generiche consentono di scrivere codice più flessibile e riutilizzabile, poiché possono essere utilizzate con una vasta gamma di tipi di oggetti. Inoltre, l'utilizzo di classi generiche può ridurre gli errori di compilazione, poiché i tipi di oggetti che vengono utilizzati sono controllati a tempo di compilazione.

esempio di una classe generica:

```java
public class MyClass<T> {
   private T myObject;

   public void setObject(T obj) {
      myObject = obj;
   }

   public T getObject() {
      return myObject;
   }
}
```
In questo esempio, la classe MyClass è una classe generica definita utilizzando il parametro di tipo "T". La classe ha due metodi, setObject e getObject, che consentono di impostare e recuperare un oggetto di tipo T. Il tipo di oggetto T viene definito quando la classe viene istanziata. Ad esempio, se si vuole utilizzare la classe MyClass con oggetti di tipo String, si può istanziare la classe in questo modo:
```java
MyClass<String> myString = new MyClass<String>();
```

In questo modo, si crea un'istanza di MyClass con il parametro di tipo "String". Ciò significa che il metodo setObject accetterà solo oggetti di tipo String, e il metodo getObject restituirà sempre un oggetto di tipo String.

# Extends

L'uso dell'**extends** in una classe generica è un modo per limitare i tipi di oggetti che possono essere utilizzati con quella classe generica. Si utilizza l'**extends** per definire un limite superiore **(upper bound)** al tipo di oggetti che la classe generica può contenere.

Per esempio, se si ha una classe generica MyClass e si vuole limitare il tipo di oggetti che può contenere ad oggetti che estendono la classe Number, si può scrivere la definizione della classe in questo modo:
```java
public class MyClass<T extends Number> {
    // codice della classe
}
```
In questo caso, l'**extends Number** indica che il parametro di tipo T deve estendere la classe Number. Quindi, la classe generica MyClass può essere utilizzata solo con oggetti che estendono la classe Number, come ad esempio Integer, Double, Float, etc.

Si può anche utilizzare l'**extends** per limitare il tipo di oggetti che una classe generica può utilizzare ad un'interfaccia. Per esempio, se si vuole creare una classe generica MyClass che possa contenere solo oggetti che implementano l'interfaccia Comparable, si può scrivere la definizione della classe in questo modo:

```java
public class MyClass<T extends Comparable<T>> {
    // codice della classe
}
```
In questo caso, l'**extends Comparable<T>** indica che il parametro di tipo T deve implementare l'interfaccia **Comparable<T>**. Quindi, la classe generica MyClass può essere utilizzata solo con oggetti che implementano l'interfaccia Comparable, come ad esempio String, Integer, Double, etc.

L'uso dell'**extends** in una classe generica consente di definire limiti superiori sui tipi di oggetti che possono essere utilizzati con quella classe, rendendo il codice più sicuro e limitando gli errori di compilazione. Inoltre, l'uso dell'**extends** consente di utilizzare le funzionalità delle classi o delle interfacce superiori, consentendo un maggiore riutilizzo del codice.

# Metodi generici

I **metodi generici** in Java sono un tipo di metodo che consentono di scrivere un metodo che può lavorare con diversi tipi di oggetti, in modo simile alle classi generiche. Invece di definire un metodo specifico per ogni tipo di oggetto con cui si vuole lavorare, è possibile creare un metodo generico che possa funzionare con una vasta gamma di tipi di oggetti.

I **metodi generici** sono definiti utilizzando un parametro di tipo, rappresentato da una lettera maiuscola tra parentesi angolari "<>" dopo il nome del metodo. Ad esempio, un metodo generico per calcolare la somma di due numeri potrebbe essere definito come** public <T extends Number> T sum(T a, T b)**, dove "T" rappresenta il tipo degli oggetti che si desidera sommare.

La sintassi di un metodo generico è simile a quella di un metodo normale, ma include il parametro di tipo. Il parametro di tipo viene utilizzato all'interno del metodo per lavorare con oggetti di qualsiasi tipo. Ad esempio, il metodo sum sopra potrebbe essere implementato in questo modo:

```java
public <T extends Number> T sum(T a, T b) {
   return (T) (a.doubleValue() + b.doubleValue());
}
```
In questo esempio, il parametro di tipo "T" <ins>è limitato ad estendere la classe Number</ins> utilizzando **extends Number**. Questo significa che il metodo funziona solo con oggetti che estendono la classe Number, come Integer, Double, Float, etc. Il metodo restituisce un valore di tipo T, che può essere qualsiasi tipo di oggetto che estende la classe Number.

L'utilizzo di metodi generici può rendere il codice più flessibile e riutilizzabile, poiché consente di scrivere un solo metodo che può funzionare con diversi tipi di oggetti. Inoltre, l'utilizzo di **metodi generici** può ridurre gli errori di compilazione, poiché i tipi di oggetti che vengono utilizzati sono controllati a tempo di compilazione.

# Tipo Class<?>

In Java, il tipo **Class<?>** viene utilizzato per rappresentare una classe in modo generico, senza specificare il tipo degli oggetti che essa contiene. Questo tipo può essere utilizzato in molte situazioni, ad esempio per passare una classe come parametro a un metodo generico o per ottenere informazioni sulla struttura di una classe in modo dinamico.

In particolare, **Class\<?>** può essere utilizzato per ottenere informazioni sui campi, i metodi e i costruttori di una classe utilizzando la reflection. Ad esempio, il metodo getDeclaredFields() della classe **Class\<?>** restituisce un array di oggetti Field che rappresentano i campi dichiarati nella classe, mentre il metodo getDeclaredMethods() restituisce un array di oggetti Method che rappresentano i metodi dichiarati nella classe.

Esempio di come utilizzare **Class<?>** per ottenere informazioni sui campi di una classe:

```java
public static void printFields(Class<?> clazz) {
    Field[] fields = clazz.getDeclaredFields();
    for (Field field : fields) {
        System.out.println(field.getName() + " - " + field.getType());
    }
}
```
In questo esempio, il metodo printFields prende in input un oggetto **Class<?>** e utilizza il metodo getDeclaredFields() per ottenere un array di oggetti Field che rappresentano i campi della classe. Il metodo itera poi su questo array e stampa il nome e il tipo di ciascun campo.

Si può utilizzare questo metodo per ottenere informazioni sui campi di qualsiasi classe, ad esempio:

```java
public class MyClass {
    private int myInt;
    private String myString;
    
    // ... altri campi e metodi ...
}

public static void main(String[] args) {
    MyClass myObj = new MyClass();
    printFields(myObj.getClass());
}
```
In questo esempio, viene creato un oggetto di tipo MyClass e il metodo printFields viene chiamato passando il tipo di myObj come parametro. Il metodo stampa il nome e il tipo di ciascun campo della classe MyClass.

# Vantaggi

1. **Riusabilità del codice**: Le classi generiche consentono di scrivere codice riusabile e generico, che può essere utilizzato con diversi tipi di dati senza dover riscrivere il codice per ogni tipo di dato.
2. **Sicurezza del tipo**: Utilizzando le classi generiche, il compilatore di Java esegue il controllo statico del tipo dei dati, garantendo che il codice sia corretto dal punto di vista del tipo. Ciò elimina la possibilità di errori di runtime causati da errori di casting o da tipi di dati imprevisti.
3. **Migliore performance**: Utilizzando le classi generiche, il codice può essere ottimizzato per migliorare le prestazioni. Ad esempio, le operazioni di ricerca e ordinamento possono essere eseguite più velocemente utilizzando algoritmi specifici per il tipo di dato.
4. **Migliore leggibilità del codice**: Utilizzando le classi generiche, il codice diventa più leggibile e comprensibile, poiché le classi generiche descrivono in modo esplicito i tipi di dati che vengono utilizzati.
5. **Migliore manutenibilità del codice**: Utilizzando le classi generiche, il codice diventa più facile da mantenere e modificare, poiché il comportamento della classe può essere modificato senza dover modificare il codice per ogni tipo di dato.

In generale, l'utilizzo delle classi generiche in Java consente di scrivere codice più sicuro, leggibile, manutenibile e riutilizzabile, migliorando così la qualità del software e la produttività del programmatore.