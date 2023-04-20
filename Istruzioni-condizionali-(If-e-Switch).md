Le **istruzioni condizionali** sono una categoria di istruzioni che consentono di eseguire blocchi di codice alternativi in base ad una condizione, consentendo ad uno script di prendere, in un certo senso, delle decisioni. Il linguaggio **Java** utilizza due istruzioni condizionali: **if e switch**.

L’istruzione if esegue il primo blocco di istruzioni se la condizione è soddisfatta, altrimenti esegue il secondo blocco di istruzioni dopo la chiave **ELSE**. La componente **ELSE** <ins>è comunque facoltativa e può anche mancare</ins>.

L’istruzione **switch** invece <ins>consente di selezionare uno dei tanti blocchi di codice da eseguire</ins> in base al valore di una variabile.

Esempio di utilizzo delle istruzioni condizionali in **Java**:

# Istruzione : if
```java
    int velocita = 100;
    if (velocita  > 100) {
      System.out.println("Attenzione! Stai superando il limite di velocità.");
    } else {
      System.out.println("Stai rispettando il limite di velocità.");
    }
```
Nell’esempio sopra, l’istruzione **if** viene utilizzata per controllare se la variabile velocita è maggiore di 100. Se la condizione è vera, viene stampato “Attenzione! Stai superando il limite di velocità.”, altrimenti viene stampato “Stai rispettando il limite di velocità.”.

# Istruzione : switch
```java

    int velocita = 80;

    switch (velocita) {
        case 0:
            System.out.println("Il veicolo è fermo.");
            break;
        case 20:
            System.out.println("Il veicolo sta andando a 20 km/h.");
            break;
        case 50:
            System.out.println("Il veicolo sta andando a 50 km/h.");
            break;
        case 80:
            System.out.println("Il veicolo sta andando a 80 km/h.");
            break;
        default:
            System.out.println("Il veicolo sta andando a una velocità diversa.");
    }
```

L’istruzione **switch** invece viene utilizzata per selezionare uno dei tanti blocchi di codice da eseguire in base al valore della variabile day. In questo caso, se il valore della variabile day è uguale a 5, viene stampato “Martedì”.


# Istruzione : operatore ternario

In **Java**, è possibile utilizzare l’istruzione **if else** in una singola linea di codice. Questo è noto come operatore ternario.

L’operatore ternario ha la seguente sintassi:

```java
variabile = (condizione) ? espressione1 : espressione2;
```
Se la condizione è vera, viene assegnato il valore dell’espressione1 alla variabile, altrimenti viene assegnato il valore dell’espressione.

Ad esempio:

```java
String tipoVeicolo = "auto";
int numeroRuote = tipoVeicolo.equals("moto") ? 2 : 4;
```

In questo esempio, se il tipo di veicolo è “moto”, la variabile numeroRuote viene impostata su 2, altrimenti viene impostata su 4.
