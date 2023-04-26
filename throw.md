In Java, la clausola **throw** viene utilizzata per lanciare un’eccezione in modo esplicito da un metodo o da un blocco di codice. Si può lanciare sia un’eccezione controllata che una non controllata. La clausola **throw** viene utilizzata principalmente per lanciare eccezioni personalizzate.**“throw”** può lanciare solo eccezioni che appartengono alla classe **“Throwable”**.

# Eccezione controllata
```java
import java.io.File;
import java.io.FileNotFoundException;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) throws FileNotFoundException {
        File file = new File("file.txt");
        Scanner sc = new Scanner(file);
    }
}
```
In questo esempio, il metodo main lancia un’eccezione controllata **FileNotFoundException** che deve essere gestita o propagata. La parola chiave **throws** viene utilizzata per propagare l’eccezione al chiamante.

# Eccezione non controllata

```java
public class Throw{
    public static void main(String[] args) {
        try {
            int[] numbers = {1, 2, 3};
            System.out.println(numbers[10]);
        } catch (Exception e) {
            throw e;
        }
    }
}
```
In questo esempio, il programma cerca di accedere all’elemento con indice 10 dell’array numbers, che non esiste. Questo genera un’eccezione di tipo **ArrayIndexOutOfBoundsException**. La clausola catch cattura l’eccezione e la rilancia (**throw**) al chiamante.