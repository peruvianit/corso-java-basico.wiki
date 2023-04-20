In **Java**, una stringa è un oggetto che rappresenta una sequenza di caratteri. Le stringhe in Java sono rappresentate come sequenze di caratteri Unicode e possiamo crearle e manipolarle grazie alla classe String. La classe String è messa a disposizione nel core di Java (**java.lang.String**).

Ecco alcuni dei metodi della classe **String** in Java:

* **length()**: restituisce la lunghezza della stringa
* **concat(String str)**: restituisce una nuova stringa che rappresenta la concatenazione delle due stringhe
* **charAt(int index)**: restituisce il carattere presente all’indice specificato
* **compareTo(String anotherString)**: confronta due stringhe lessicograficamente
* **contains(CharSequence s)**: restituisce true se la stringa contiene la sequenza specificata di caratteri o di CharSequence
* **replace(char oldChar, char newChar)**: restituisce una nuova stringa in cui ogni occorrenza del vecchio carattere è sostituita dal nuovo carattere
* **split(String regex)**: divide questa stringa intorno alla corrispondenza dell’espressione regolare specificata
* **toLowerCase()**: restituisce una nuova stringa con tutti i caratteri della stringa originale convertiti in minuscilo
* **toUpperCase()**: restituisce una nuova stringa con tutti i caratteri della stringa originale convertiti in maiuscolo
* **indexOf(String str)**: restituisce l’indice della prima occorrenza della sottostringa specificata all’interno di questa stringa. Se la sottostringa non è presente, il metodo restituisce -1
* **substring(int beginIndex)**: restituisce una sottostringa di questa stringa che inizia con l’indice specificato e si estende fino alla fine della stringa
* **substring(int beginIndex, int endIndex)**: restituisce una sottostringa di questa stringa che inizia all’indice specificato e si estende fino all’indice specificato
* **equals()**: viene utilizzato per confrontare due stringhe e determinare se sono uguali. Questo metodo restituisce un valore booleano come risultato del confronto. Se le due stringhe contengono gli stessi caratteri nello stesso ordine, il metodo equals() restituisce true.

# La classe **StringBuilder**
>  E' utilizzata invece della classe **String** quando si desidera creare una stringa modificabile. La classe **String** è immutabile in **Java**, il che significa che una volta creata non può essere modificata. Quando si concatenano due stringhe **Java**, viene creato un nuovo oggetto **String** nel pool delle stringhe.
> D’altra parte, la classe **StringBuilder** è mutabile in **Java** e rappresenta una sequenza modificabile di caratteri. Ciò significa che è possibile modificare il contenuto di un oggetto **StringBuilder** dopo la sua creazione.
>Inoltre, la classe **StringBuilder** è più efficiente della classe **String** quando si tratta di concatenare molte stringhe insieme. Ciò è dovuto al fatto che la classe **StringBuilder** non crea un nuovo oggetto ogni volta che viene concatenata una nuova stringa.

Esempio di utilizzo della classe **StringBuilder** per creare una stringa contenente informazioni sui veicoli:
```java
StringBuilder veicoli = new StringBuilder();
veicoli.append("Auto");
veicoli.append(", Moto");
veicoli.append(", Bici");
System.out.println(veicoli);
```
Questo codice crea un nuovo oggetto **StringBuilder** e lo usa per creare una **stringa** contenente informazioni sui veicoli che include auto, moto e bici. Il metodo **append()** viene utilizzato per aggiungere ciascun veicolo alla stringa.
