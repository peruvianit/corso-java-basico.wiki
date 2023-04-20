Per leggere dati dalla tastiera in Java, puoi utilizzare la classe **“Scanner”** del package **“java.util”**. Ecco un esempio di codice:

```java
import java.util.Scanner;

public class InputExample {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Inserisci un intero: ");
        int num = scanner.nextInt();

        System.out.print("Inserisci una stringa: ");
        String str = scanner.next();

        System.out.println("Hai inserito l'intero " + num + " e la stringa " + str);
    }
}
```

In questo esempio, abbiamo creato una classe chiamata “InputExample” che utilizza la classe **“Scanner”** per leggere un intero e una stringa dalla tastiera.

Il metodo “nextInt()” della classe **“Scanner”** viene utilizzato per leggere l’intero dalla tastiera, mentre il metodo “next()” viene utilizzato per leggere la stringa.