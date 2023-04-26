La classe **“File”** nel package **“java.io”** permette di ottenere informazioni sui file, controllandone l’esistenza, la data di ultima modifica oppure la presenza dell’attributo di sola lettura. Tramite la stessa classe si ha accesso anche ad un insieme di operazioni sulle directory, come la creazione o la cancellazione.

Ad esempio, è possibile utilizzare la classe **“File”** per creare un nuovo file o una nuova directory, verificare se un file o una directory esistono già e ottenere informazioni sulle proprietà del file o della directory. Inoltre, è possibile utilizzare la classe **“File”** per eliminare un file o una directory.

Alcune delle operazioni che si possono fare sono:

* Creare una directory: ```java File dir = new File("nome_directory"); dir.mkdir();```
* Eliminare una directory vuota: ```java dir.delete(); ```
* Ottenere la lista dei file in una directory: ```java File[] files = dir.listFiles();```
* Ottenere la lista dei file in una directory che soddisfano un certo criterio: ```java File[] files = dir.listFiles(new FilenameFilter() { public boolean accept(File dir, String name) { return name.endsWith(".txt"); } });``` 
* Creare un file: ```java File file = new File("nome_file.txt"); file.createNewFile();```
* Verificare se un file è una cartella o un file in Java: ```java dir.isDirectory(); ```

La classe File di Java fornisce molti metodi per gestire i file. Ecco alcuni dei metodi più comuni:

* ```java canRead()```: restituisce true se il file è leggibile.
* ```java canWrite()```: restituisce true se il file è scrivibile.
* ```java delete()```: cancella il file.
* ```java exists()```: restituisce true se il file esiste.
* ```java getName()```: restituisce il nome del file.
* ```java length()```: restituisce la dimensione del file in byte.


