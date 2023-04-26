Java è un linguaggio di programmazione orientato agli oggetti ad alto livello <ins>**sviluppato da Sun Microsystems nel 1995**</ins>. Il linguaggio **Java** è stato creato a partire da ricerche effettuate alla **Stanford University** agli inizi degli anni novanta. **Java** è stato annunciato ufficialmente il **23 maggio 1995** a **SunWorld**.

>Un **linguaggio di programmazione ad alto livello** è un linguaggio di programmazione progettato per essere più facilmente compreso e memorizzato dall’uomo. Alcuni esempi di linguaggi di programmazione ad alto livello sono **C++, Java e Python**.\
I vantaggi dei linguaggi di programmazione ad alto livello sono molteplici:
>* Più facilmente compresi e memorizzati dall’uomo. 
>* Sono facili da programmare e mantenere. 
>* Forniscono tempi di sviluppo molto contenuti.
>
>Un **linguaggio di basso livello** è un linguaggio di programmazione che consente di scrivere programmi direttamente in codice macchina. Un esempio di linguaggio di basso livello è l’**assembler**.

Esempio di codice assembler per stampare “Hello World!” su schermo:

```assembler
section .data
    msg db 'Hello World!',0xa
    len equ $-msg

section .text
    global _start

_start:
    ; scrive il messaggio su stdout
    mov eax, 4
    mov ebx, 1
    mov ecx, msg
    mov edx, len
    int 0x80

    ; esce dal programma
    mov eax, 1
    xor ebx, ebx
    int 0x80
```

Questo codice definisce una stringa **“Hello World!”** nella sezione .data, quindi scrive la stringa su stdout usando la funzione di sistema write (chiamata tramite l’interruzione 0x80). Infine, il programma esce chiamando la funzione di sistema exit.

**Java** è stato uno dei primi linguaggi di programmazione ad essere integrato con HTML e JavaScript. Java è stato creato per essere un linguaggio di programmazione indipendente dalla piattaforma. Ciò significa che il codice **Java** può essere eseguito su qualsiasi piattaforma che supporta la JVM **([Java virtual machine](https://github.com/peruvianit/corso-java-basico/wiki/JVM-(Java-virtual-machine)))**.
**Java** viene utilizzato per sviluppare applicazioni desktop, applicazioni web e applicazioni mobili. Java è anche utilizzato per lo sviluppo di applet, che sono piccoli programmi che vengono eseguiti all’interno di un browser web. **Java** è stato utilizzato per sviluppare una vasta gamma di applicazioni, tra cui giochi, applicazioni aziendali e applicazioni scientifiche.