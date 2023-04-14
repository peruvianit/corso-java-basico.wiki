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