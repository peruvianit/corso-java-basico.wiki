Il **polimorfismo** in Java è la capacità di un oggetto di una classe di essere utilizzato come un oggetto di un’altra classe che è sua sottoclasse o che implementa la sua interfaccia. In altre parole, il **polimorfismo** consente di scrivere un codice che può essere applicato a oggetti di diverse classi.

Ad esempio, se abbiamo una classe Veicolo e due sottoclassi Auto e Moto, possiamo creare un array di Veicolo e riempirlo con oggetti Auto e Moto. In questo modo possiamo utilizzare metodi della classe Veicolo per accedere ai metodi delle sottoclassi.

Esempio di codice che utilizza la classe Veicolo:
```java
public class Veicolo {
    public void muovi() {
        System.out.println("Il veicolo si muove");
    }
}

public class Auto extends Veicolo {
    public void muovi() {
        System.out.println("L'auto si muove");
    }
}

public class Moto extends Veicolo {
    public void muovi() {
        System.out.println("La moto si muove");
    }
}

public class Main {
    public static void main(String[] args) {
        Veicolo[] veicoli = new Veicolo[2];
        veicoli[0] = new Auto();
        veicoli[1] = new Moto();

        for (Veicolo v : veicoli) {
            v.muovi();
        }
    }
}
```
In questo esempio abbiamo creato una classe Veicolo con un metodo muovi(). Abbiamo poi creato due sottoclassi Auto e Moto che estendono la classe Veicolo e sovrascrivono il metodo muovi(). Infine abbiamo creato un array di Veicolo e lo abbiamo riempito con oggetti Auto e Moto. Nel ciclo for utilizziamo il metodo muovi() della classe Veicolo per accedere ai metodi delle sottoclassi.