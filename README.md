# Java Fundamentals Practice

## English

A historical collection of Java exercises completed while following a course by [Píldoras Informáticas](https://www.pildorasinformaticas.es/course/java-desde-0/). The examples explore foundational concepts including variables, conditionals, loops, strings, methods and object-oriented programming. They are learning exercises, not a single application.

The Eclipse project is in `PrimerProyecto`; Java source files are under `PrimerProyecto/src`. Some examples request input or open a graphical dialog. The existing `bin` folder contains historical compiled files.

### Run an example

Install a JDK, create an output directory, then compile and run an example from the repository root:

```bash
mkdir -p build
javac -encoding ISO-8859-1 -d build PrimerProyecto/src/PrimeraClase.java
java -cp build PrimeraClase
```

Some source files use the ISO-8859-1 encoding. All 21 source files were compiled together with that encoding using JDK 24 during this documentation update; individual interactive behavior was not fully tested. Examples in packages such as `auto` and `Practicas` must be run with their package-qualified class names.

## Italiano

Una raccolta storica di esercizi Java realizzati seguendo un corso di [Píldoras Informáticas](https://www.pildorasinformaticas.es/course/java-desde-0/). Gli esempi esplorano concetti di base come variabili, condizioni, cicli, stringhe, metodi e programmazione orientata agli oggetti. Sono esercizi didattici, non un'unica applicazione.

Il progetto Eclipse si trova in `PrimerProyecto`; i file sorgente Java sono in `PrimerProyecto/src`. Alcuni esempi richiedono dati in ingresso o aprono una finestra di dialogo. La cartella `bin` contiene file compilati storici.

### Eseguire un esempio

Installa un JDK, crea una cartella di output, quindi compila ed esegui un esempio dalla radice del repository:

```bash
mkdir -p build
javac -encoding ISO-8859-1 -d build PrimerProyecto/src/PrimeraClase.java
java -cp build PrimeraClase
```

Alcuni file sorgente usano la codifica ISO-8859-1. Durante l'aggiornamento della documentazione, tutti i 21 file sorgente sono stati compilati insieme con questa codifica usando JDK 24; il comportamento interattivo dei singoli esempi non è stato verificato completamente. Gli esempi nei package `auto` e `Practicas` devono essere eseguiti indicando anche il nome del package.
