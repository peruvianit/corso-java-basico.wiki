Le **classi Wrapper** in Java sono classi che consentono di incapsulare i [Tipi dati primitivi](https://github.com/peruvianit/corso-java-basico/wiki/Tipi-dati-primitivi) in oggetti. In questo modo, i tipi di dati primitivi possono essere utilizzati come oggetti. Le classi Wrapper forniscono anche metodi di utilità per lavorare con i tipi di dati primitivi.

In Java, le classi **Wrapper** possono essere utilizzate per valorizzare **null**. Ad esempio, se si utilizza il tipo di dato primitivo int e si vuole assegnare un valore nullo a una variabile di questo tipo, non è possibile farlo. Tuttavia, se si utilizza la classe **Wrapper** **Integer** al posto del tipo di dato primitivo **int**, è possibile assegnare un valore nullo alla variabile.

# Gerarchia di classi Wrapper:

![Gerarchia di Classi Wrapper](https://github.com/peruvianit/corso-java-basico/blob/main/wiki/class-wrapper-00.jpg)

# Boxing, unboxing e autoboxing

Il **boxing** è la conversione di un tipo primitivo in un oggetto **wrapper** corrispondente. **L’autoboxing** e **l’unboxing** sono due funzionalità introdotte in Java 5 che permettono di semplificare la conversione tra i tipi primitivi e le loro classi **wrapper** corrispondenti.\
**L’autoboxing** è la conversione automatica che il compilatore Java effettua tra i tipi primitivi e le loro classi **wrapper** corrispondenti. **L’unboxing** è l’operazione inversa, ovvero la conversione di un oggetto **wrapper** in un tipo primitivo. 

Esempio di autoboxing e unboxing:

```java
public class AutoboxingUnboxingExample {
    public static void main(String[] args) {
        // Autoboxing
        int i = 10;
        Integer integer = i;

        // Unboxing
        Integer integer2 = new Integer(10);
        int i2 = integer2;
    }
}
```
Nell’esempio sopra, la variabile i di tipo primitivo int viene convertita automaticamente in un oggetto Integer utilizzando l’**autoboxing**. Invece, la variabile integer2 di tipo Integer viene convertita in un tipo primitivo int utilizzando l’**unboxing**.
