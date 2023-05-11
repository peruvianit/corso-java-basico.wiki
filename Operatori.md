Ecco una lista degli **operatori** Java:

# Operatori aritmetici

* (addizione)
* (sottrazione)
* (moltiplicazione)
* / (divisione)
* % (modulo)
* ++ (incremento)
* -- (decremento)

Gli **operatori aritmetici** sono utilizzati per eseguire operazioni matematiche di base come l’addizione, la sottrazione, la moltiplicazione, la divisione e modulo. Ad esempio, se si ha un veicolo che ha percorso 100 km e si vuole aggiungere altri 50 km al percorso totale, si può utilizzare l’operatore di addizione “+”. Quindi il nuovo percorso totale sarà 150 km.

Esempio di codice Java che utilizza gli **operatori aritmetici** per calcolare la velocità media di un veicolo:
```java
int distanza = 100; // km
int tempo = 2; // ore
double velocitaMedia = distanza / tempo;

System.out.println("Velocità media: " + velocitaMedia + " km/h");
```
In questo esempio, la distanza percorsa dal veicolo è di 100 km e il tempo impiegato è di 2 ore. L’operatore di divisione “/” viene utilizzato per calcolare la velocità media del veicolo in km/h.

# Operatori di assegnazione
* = (assegnazione)
* += (addizione e assegnazione)
* -= (sottrazione e assegnazione)
* *= (moltiplicazione e assegnazione)
* /= (divisione e assegnazione)
* %= (modulo e assegnazione)

Gli **operatori di assegnazione** in Java sono utilizzati per assegnare un valore a una variabile. Esempi di operatori di assegnazione utilizzando come concetto i veicoli:
```java
// Assegnazione singola
String veicolo = "auto";

// Somma e assegnazione
int velocita = 50;
velocita += 10; // velocita = velocita + 10;

// Sottrazione e assegnazione
int distanza = 100;
distanza -= 20; // distanza = distanza - 20;

// Moltiplicazione e assegnazione
double prezzo = 10000;
prezzo *= 0.9; // prezzo = prezzo * 0.9;

// Divisione e assegnazione
int passeggeri = 5;
passeggeri /= 2; // passeggeri = passeggeri / 2;

// Resto e assegnazione
int postiDisponibili = 10;
postiDisponibili %= 3; // postiDisponibili = postiDisponibili % 3;
Nell’esempio sopra, la variabile “veicolo” viene inizializzata con il valore “auto”. Gli operatori di assegnazione “+=”, “-=”, “*=”, “/=” e “%=” vengono utilizzati per eseguire l’operazione indicata e assegnare il risultato alla variabile corrispondente.
```
# Operatori di confronto
* == (uguale a)
* != (diverso da)
* \> (maggiore di)
* < (minore di)
* \>= (maggiore o uguale a)
* <= (minore o uguale a)

Gli **operatori di confronto** in Java sono utilizzati per confrontare due valori e restituire un valore **booleano (vero o falso)** che indica se il confronto è vero o falso. Esempi di operatori di confronto utilizzando come concetto i veicoli:
```java
// Uguaglianza
String veicolo1 = "auto";
String veicolo2 = "auto";
boolean uguali = veicolo1 == veicolo2; // true

// Differenza
int velocita1 = 50;
int velocita2 = 60;
boolean diversi = velocita1 != velocita2; // true

// Maggiore
double prezzo1 = 10000;
double prezzo2 = 9000;
boolean maggiore = prezzo1 > prezzo2; // true

// Minore
int passeggeri1 = 5;
int passeggeri2 = 7;
boolean minore = passeggeri1 < passeggeri2; // true

// Maggiore o uguale
int distanza1 = 100;
int distanza2 = 100;
boolean maggioreOuguale = distanza1 >= distanza2; // true

// Minore o uguale
int postiDisponibili1 = 10;
int postiDisponibili2 = 12;
boolean minoreOuguale = postiDisponibili1 <= postiDisponibili2; // true
Nell’esempio sopra, gli operatori di confronto “==”, “!=”, “>”, “<”, “>=” e “<=” vengono utilizzati per confrontare i valori delle variabili corrispondenti e restituire un valore booleano che indica se il confronto è vero o falso.
```
# Operatori logici
* && (AND logico)
* || (OR logico)
* ! (NOT logico)

Gli **operatori logici** in Java sono utilizzati per combinare due o più espressioni booleane e restituire un valore **booleano (vero o falso)** che indica se la combinazione è vera o falsa. Esempi di operatori logici utilizzando come concetto i veicoli:

| Operatore | Descrizione | Valore 1 | Valore 2 | Risultato |
|:---------:|-----------|:---------:|:---------:|:---------:|
| **&&**| AND logico | true | true | true |
| **&&**| AND logico | false | true | false |
| **&&**| AND logico | true | false | false |
| **&&**| AND logico | false | false | false |
| **\|\|**| OR logico | true | true | true |
| **\|\|**| OR logico | true | false | true |
| **\|\|**| OR logico | false | true | true |
| **\|\|**| OR logico | false | false | false |
| **!**| NOT logico | true |  | false |
| **!**| NOT logico | false |  | true |

```java
// AND logico
String marca = "Fiat";
int anno = 2010;
boolean risultato = marca.equals("Fiat") && anno > 2000; // true

// OR logico
String modello = "Panda";
boolean risultato2 = modello.equals("Panda") || anno > 2020; // true

// NOT logico
boolean risultato3 = !marca.equals("Ford"); // true
```
Nell’esempio sopra, gli operatori logici **“&&”**, **“\|\|”** e **“\!”** vengono utilizzati per combinare le espressioni booleane corrispondenti e restituire un valore booleano che indica se la combinazione è vera o falsa.