Per lavorare con i **file**, la prima cosa da fare è creare degli oggetti che siano ad essi collegati direttamente. Una volta stabilito questo legame, ogni operazione di IO (**Input – Output**) che faremo sull’oggetto si ripercuoterà sul disco.

Tutte le classi per lavorare con i file si trovano nel pacchetto **java.io**, dove vengono anche memorizzate le classi per lavorare con i flussi di input e output. A rigor di termini, in Java, il lavoro con i file avviene principalmente attraverso flussi di input / output di byte e caratteri.La classe File interagisce direttamente con file e file system.

Ci sono molte classi per lavorare con i file in Java. Ad esempio:

# FileInputStream 

La classe FileInputStream in Java viene utilizzata per leggere i dati da un file di testo o binario. Questa classe estende la classe **InputStream** e fornisce metodi per leggere i dati dal file.

Per utilizzare la classe **FileInputStream**, è necessario creare un oggetto **FileInputStream** specificando il nome del file da leggere. Il metodo **read()** viene quindi utilizzato per leggere i dati dal file.

Esempio di utilizzo della classe FileInputStream in Java:

```java
import java.io.*;

public class ReadFile {
    public static void main(String[] args) {
        try {
            FileInputStream file = new FileInputStream("file.txt");
            int data = file.read();
            while (data != -1) {
                System.out.print((char) data);
                data = file.read();
            }
            file.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

In questo esempio, la classe **FileInputStream** viene utilizzata per leggere i dati da un file di testo chiamato “file.txt”. Il metodo read() viene utilizzato per leggere i dati dal file e restituisce -1 quando si raggiunge la fine del file. Il ciclo while viene utilizzato per leggere tutti i dati dal file e stamparli a video.

# FileOutputStream
La classe **FileOutputStream** in Java viene utilizzata per scrivere i dati su un file di testo o binario. Questa classe estende la classe **OutputStream** e fornisce metodi per scrivere i dati sul file.

Per utilizzare la classe **FileOutputStream**, è necessario creare un oggetto **FileOutputStream** specificando il nome del file su cui scrivere. Il metodo write() viene quindi utilizzato per scrivere i dati sul file.

Esempio di utilizzo della classe **FileOutputStream** in Java:

```java
import java.io.FileOutputStream;
import java.io.IOException;

public class WriteToFile {
    public static void main(String[] args) {
        try {
            FileOutputStream fos = new FileOutputStream("output.txt");
            String str = "Hello World!";
            byte[] b = str.getBytes();
            fos.write(b);
            fos.close();
        } catch (IOException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```
In questo esempio, viene creato un oggetto **FileOutputStream** per scrivere i dati sul file “output.txt”. Viene quindi creato un array di byte contenente la stringa “Hello World!” e i dati vengono scritti sul file utilizzando il metodo **write()**.

# BufferedReader
La classe **BufferedReader** di Java è utilizzata per leggere i dati da un flusso di input di caratteri. Questa classe è una classe di alto livello che semplifica la lettura dei dati da un flusso di input di caratteri. La classe **BufferedReader** legge i dati dal flusso di input e li memorizza in un buffer interno. Questo buffer interno viene utilizzato per migliorare le prestazioni della lettura dei dati dal flusso di input.

La classe **BufferedReader** è una sottoclasse della classe **Reader** e deve essere inizializzata fornendo un reader (lettore) di stream di input. Tale lettore è rappresentato da un’istanza della classe **FileReader**.

Esempio di utilizzo della classe BufferedReader in Java:
```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class ReadFileWithBufferedReader {
    public static void main(String[] args) {
        try {
            BufferedReader br = new BufferedReader(new FileReader("input.txt"));
            String line;
            while ((line = br.readLine()) != null) {
                System.out.println(line);
            }
            br.close();
        } catch (IOException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```
In questo esempio, viene creato un oggetto **BufferedReader** per leggere i dati dal file “input.txt”. Il metodo **readLine()** viene utilizzato per leggere una riga alla volta dal file e memorizzarla nella variabile line. Il ciclo while viene utilizzato per leggere tutte le righe del file e stamparle a video.

# BufferedWriter

La classe **BufferedWriter** di Java è utilizzata per scrivere i dati in un flusso di output di caratteri. Questa classe è una classe di alto livello che semplifica la scrittura dei dati in un flusso di output di caratteri. La classe **BufferedWriter** scrive i dati nel flusso di output e li memorizza in un buffer interno. Questo buffer interno viene utilizzato per migliorare le prestazioni della scrittura dei dati nel flusso di output.

La classe **BufferedWriter** è una sottoclasse della classe **Writer** e deve essere inizializzata fornendo un writer (scrittore) di stream di output. Tale scrittore è rappresentato da un’istanza della classe **FileWriter**.

Esempio di utilizzo della classe BufferedWriter in Java:
```java
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Main {
    public static void main(String[] args) {
        try {
            BufferedWriter writer = new BufferedWriter(new FileWriter("output.txt"));
            writer.write("Hello World!");
            writer.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```
In questo esempio, viene creato un nuovo oggetto **BufferedWriter** che scrive i dati nel file “output.txt”. Viene quindi scritta la stringa “Hello World!” nel file e il writer viene chiuso.

## Chiusura file utilizzando finally

Puoi chiudere un file utilizzando la clausola **“finally”** del blocco **“try-catch”**. In questo modo, il file verrà chiuso anche se si verifica un’eccezione durante l’esecuzione del programma. Ecco un esempio di come utilizzare la clausola **“finally”** per chiudere un file:

```java
import java.io.FileWriter;
import java.io.IOException;

public class Main {
    public static void main(String[] args) {
        FileWriter writer = null;
        try {
            writer = new FileWriter("output.txt");
            writer.write("Hello World!");
        } catch (IOException e) {
           e.printStackTrace();
        } finally {
            try {
                writer.close();
            } catch (IOException e) {
                e.printStackTrace();
            }
        }
    }
}
```
In questo esempio, viene creato un nuovo oggetto **FileWriter** che scrive i dati nel file “output.txt”. Viene quindi scritta la stringa “Hello World!” nel file. Infine, il writer viene chiuso utilizzando la clausola **“finally”**.

## Chiusura file utilizzando try-with-resources

In Java, è possibile utilizzare la clausola **“try-with-resources”** per chiudere automaticamente un file dopo averlo aperto e scritto o letto i dati al suo interno. La clausola **“try-with-resources”** è disponibile a partire da Java 7.

Esempio di come utilizzare la clausola **“try-with-resources”** per chiudere automaticamente un file:

```java
try (FileWriter writer = new FileWriter("output.txt")) {
    writer.write("Hello World!");
} catch (IOException e) {
    e.printStackTrace();
}
```
In questo esempio, viene creato un nuovo oggetto **FileWriter** che scrive i dati nel file “output.txt”. Viene quindi scritta la stringa “Hello World!” nel file. Infine, il writer viene chiuso automaticamente utilizzando la clausola **“try-with-resources”**.