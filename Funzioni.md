Le **funzioni** in **Java** sono chiamate **metodi**. Un **metodo** è un blocco di codice che viene eseguito solo quando viene chiamato.

La sintassi per la definizione di un metodo è la seguente:
```java
tipo_di_dato nome_del_metodo (lista_di_parametri) {
  // blocco di codice da eseguire
  return valore_di_ritorno;
}
```
Il <ins>tipo di dato indica il tipo di valore che il metodo restituisce</ins>. Il **nome del metodo** è il nome che si vuole assegnare al metodo. La **lista di parametri** è l’elenco dei parametri che il metodo accetta. Il blocco di codice è il codice che viene eseguito quando il metodo viene chiamato. Il **valore di ritorno** è il valore che il metodo restituisce.

Esempio di funzione:
```java
public void accelera(double incrementoVelocita) {
    velocita += incrementoVelocita;
}
```
In questo esempio il metodo “accelera” che accetta un parametro “incrementoVelocita” e aumenta la velocità del veicolo di tale valore.

Ci sono diversi vantaggi nell’utilizzo di funzioni in **Java**:

1. **Riutilizzo del codice**: le funzioni consentono di scrivere il codice una volta e riutilizzarlo in più parti del programma.
2. **Facilità di manutenzione**: le funzioni consentono di suddividere il codice in blocchi più piccoli e gestibili, semplificando la manutenzione del codice.
3. **Leggibilità del codice**: le funzioni consentono di suddividere il codice in blocchi più piccoli e leggibili, semplificando la comprensione del codice.
4. **Riduzione della complessità**: le funzioni consentono di suddividere il codice in blocchi più piccoli e gestibili, riducendo la complessità del codice.