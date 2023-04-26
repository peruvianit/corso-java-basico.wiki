La clausola **throws** in Java viene utilizzata per indicare che un metodo può generare un’eccezione di un determinato tipo. In altre parole, la clausola throws viene utilizzata per dichiarare le eccezioni controllate che possono essere lanciate dal metodo.
```java
public class Main {
    public static void main(String[] args) throws Exception { 
        Main.generaEccezione();
    } 

    public static void generaEccezione() throws Exception{ 
        throw new Exception("Questa è una eccezione"); 
    }
}
```

output

```terminal
Exception in thread "main" java.lang.Exception: Questa è una eccezione
	at Main.generaEccezione(Main.java:7)
	at Main.main(Main.java:3)
```
