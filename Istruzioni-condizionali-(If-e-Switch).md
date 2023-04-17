Le **istruzioni condizionali** sono una categoria di istruzioni che consentono di eseguire blocchi di codice alternativi in base ad una condizione, consentendo ad uno script di prendere, in un certo senso, delle decisioni. Il linguaggio **Java** utilizza due istruzioni condizionali: **if e switch**.

L’istruzione if esegue il primo blocco di istruzioni se la condizione è soddisfatta, altrimenti esegue il secondo blocco di istruzioni dopo la chiave **ELSE**. La componente **ELSE** <ins>è comunque facoltativa e può anche mancare</ins>.

L’istruzione **switch** invece <ins>consente di selezionare uno dei tanti blocchi di codice da eseguire</ins> in base al valore di una variabile.

Esempio di utilizzo delle istruzioni condizionali in **Java**:

# Istruzione : if
```java
    int x = 5;
    if (x > 5) {
      System.out.println("x è maggiore di 5");
    } else {
      System.out.println("x è minore o uguale a 5");
    }
```
Nell’esempio sopra, l’istruzione **if** viene utilizzata per controllare se la variabile x è maggiore di 5. Se la condizione è vera, viene stampato “x è maggiore di 5”, altrimenti viene stampato “x è minore o uguale a 5”.

# Istruzione : switch
```java

    int day = 2;
    switch (day) {
      case 1:
        System.out.println("Lunedì");
        break;
      case 2:
        System.out.println("Martedì");
        break;
      case 3:
        System.out.println("Mercoledì");
        break;
      case 4:
        System.out.println("Giovedì");
        break;
      case 5:
        System.out.println("Venerdì");
        break;
      case 6:
        System.out.println("Sabato");
        break;
      case 7:
        System.out.println("Domenica");
        break;
      default:
        System.out.println("Valore non valido");
    }
  }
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
int x = 10;
String risultato = (x > 5) ? "x è maggiore di 5" : "x è minore o uguale a 5";
System.out.println(risultato);
```

In questo esempio, se la variabile x è maggiore di 5, viene assegnata la stringa “x è maggiore di 5” alla variabile risultato, altrimenti viene assegnata la stringa “x è minore o uguale a 5”.
