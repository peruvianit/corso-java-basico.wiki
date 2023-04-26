Il blocco try-catch-finally è un costrutto del linguaggio Java che consente di gestire le eccezioni che possono essere generate durante l’esecuzione di un programma. Il blocco **try** contiene il codice che potrebbe generare un’eccezione e il blocco **catch** contiene il codice che gestisce l’eccezione. Il blocco **finally** viene eseguito sempre dopo il blocco try-catch, indipendentemente dal fatto che sia stata generata un’eccezione o meno.

Il blocco **finally** viene utilizzato per eseguire del codice che deve essere eseguito in ogni caso, ad esempio per chiudere una connessione al database o un file.

Esempio di blocco try-catch-finally:
```java
try {
    // codice che potrebbe generare un'eccezione
} catch (Exception e) {
    // gestione dell'eccezione
} finally {
    // codice che viene eseguito sempre alla fine del blocco try-catch
}
```

Esempio di blocco try-catch-finally utilizzando l’apertura di un file in Java:

```java
import java.io.File;
import java.io.FileNotFoundException;
import java.util.Scanner;

public class File {
    public static void main(String[] args) {
        File file = new File("nomefile.txt");
        Scanner scanner = null;
        try {
            scanner = new Scanner(file);
            while (scanner.hasNextLine()) {
                String line = scanner.nextLine();
                System.out.println(line);
            }
        } catch (FileNotFoundException e) {
            e.printStackTrace();
        } finally {
            if (scanner != null) {
                scanner.close();
            }
        }
    }
}
```
In questo esempio, il blocco **try** contiene il codice che apre il file e legge le righe del file. Se il file non viene trovato, viene generata un’eccezione FileNotFoundException. Il blocco **catch** gestisce l’eccezione e stampa lo stack trace. Infine, il blocco **finally** chiude lo scanner per evitare perdite di memoria.