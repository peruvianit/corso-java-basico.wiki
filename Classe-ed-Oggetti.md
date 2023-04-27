# Principi OOP

La programmazione **orientata agli oggetti (OOP)** è un paradigma di programmazione che prevede di raggruppare in un’unica entità (la classe) sia le strutture dati che le procedure (o funzioni) che operano su di esse, creando per l’appunto un “oggetto” software dotato di proprietà (dati) e metodi (procedure) che possono essere invocati.

I quattro principi di base della programmazione orientata agli oggetti sono:
* **l'incapsulamento**: il raggruppamento di dati e codice insieme come una singola unità per nascondere i dettagli di implementazione agli utenti e rendere le classi più robuste, indipendenti e riusabili. 
* **l’ereditarietà**: un meccanismo che consente di creare una nuova classe a partire da una classe esistente.
* **il polimorfismo**: la capacità di un oggetto di assumere molte forme. 
* **l’astrazione**: la capacità di concentrarsi sui dettagli importanti di un oggetto e ignorare i dettagli non importanti. 

# Classe

In **Java**, una **classe** è un modello o un prototipo che definisce le variabili e i metodi comuni a tutti gli oggetti di quella classe. Un **oggetto è un’istanza di una classe**.

Ad esempio, se si ha una classe “Veicolo”, si possono creare oggetti “Ferrari”, “Fiat”, “Renault”, ecc. che condividono le stesse variabili e i metodi definiti nella **classe** “Veicolo”.

![Classe ed Oggetti](https://github.com/peruvianit/corso-java-basico/blob/main/wiki/class-object-00.jpg)

La sintassi per la definizione di una **classe** è la seguente:
```java
class Veicolo{
  // variabili di istanza
  // costruttori
  // metodi
}
```
Il nome della **classe** è il nome che si vuole assegnare alla **classe**. Le **variabili di istanza** sono le variabili che appartengono all’oggetto. I **costruttori** sono i metodi che vengono chiamati quando viene creato un nuovo oggetto. I **metodi** sono le funzioni che appartengono all’oggetto.
