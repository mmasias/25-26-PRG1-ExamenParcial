# Examen Parcial - Guillermo-Castaneda

**Usuario GitHub:** Guillermo-Castaneda
**Fecha:** 4 de noviembre de 2025
**Retos tenidos en cuenta:** Reto 003

---

## Instrucciones

A continuación encontrarás fragmentos de código extraídos de tus entregas. Cada fragmento contiene una o más situaciones relacionadas con los conceptos vistos en clase.

Para cada pregunta debes:
1) Identificar a qué se refiere la observación
2) Explicar si es o no un error y por qué
3) Proponer la corrección

Nota: Responde 5 de las 10 preguntas (en función a lo indicado en el examen).


---

## Pregunta 1

Archivo: `Reto003.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/db74bf694d2a3fc707a9a6294d833d20a47131e1/entregas/Casta%C3%B1eda.Guillermo/Reto003.java) (Reto 003)

```java
final int PLANTAS = 8;
String[][] edificio = new String[7][HABITACIONES];
```

¿Qué observas en este código?

---

## Pregunta 2

Archivo: `Reto003.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/db74bf694d2a3fc707a9a6294d833d20a47131e1/entregas/Casta%C3%B1eda.Guillermo/Reto003.java) (Reto 003)

```java
String ABIERTA = "[ ]";
String CERRADA_APAGADA = "[º]";
String CERRADA_ENCENDIDA = "[*]";
```

¿Qué observas en este código?

---

## Pregunta 3

Archivo: `Reto003.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/db74bf694d2a3fc707a9a6294d833d20a47131e1/entregas/Casta%C3%B1eda.Guillermo/Reto003.java) (Reto 003)

```java
if (Math.random() < PROB_MANTENIMIENTO) {
    plantaMantenimiento = (int) (Math.random() * 7);
}
// ...
if (!rayoCaido && Math.random() < PROB_RAYO) {
    columnaAveriada = (int) (Math.random() * HABITACIONES);
    rayoCaido = true;
}
```

¿Qué observas en este código?

Este fragmento de código trata sobre la probabilidad de que caiga un rayo o se realice un mantenimiento, y en él hay presente un error, este es el uso de la constante "PROB_RAYO" y "PROB_MANTENIMIENTO".
Este error se debe a que en clase se dijo que las constantes de probabilidad no se nombrasen con la abreviatura "PROB" sino que se utilizase la palabra completa.
La correción sugerida sería cambiar las constantes "PROB_MANTENIMIENTO" y "PROB_RAYO" por "PROBABILIDAD_MANTENIMIENTO" y "PROBABILIDAD_RAYO".

---

## Pregunta 4

Archivo: `Reto003.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/db74bf694d2a3fc707a9a6294d833d20a47131e1/entregas/Casta%C3%B1eda.Guillermo/Reto003.java) (Reto 003)

```java
for (int i = 6; i >= 0; i--) {
    System.out.print(":");
    for (int j = 0; j < HABITACIONES; j++) {
        if (j == 3) System.out.print(ESPACIO);
        System.out.print(edificio[i][j] + ":");
    }
    System.out.println(" - P" + (i + 1));
}
```

¿Qué observas en este código?

El fragmento del código trata sobre la impresión de las plantas del edificio y sus habitaciones.
Tiene un error que se ha comentado varias veces en clase: el uso del número fijo 6 en el bucle. Esto no es correcto porque el número de plantas está guardado en la constante PLANTAS, y si ese valor cambia, el código dejaría de funcionar bien.
La corrección propuesta es usar PLANTAS - 1 en lugar de 6, para que el código se adapte automáticamente al número de plantas definido.

---

## Pregunta 5

Archivo: `Reto003.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/db74bf694d2a3fc707a9a6294d833d20a47131e1/entregas/Casta%C3%B1eda.Guillermo/Reto003.java) (Reto 003)

```java
System.out.println("Día " + dia + " - " + hora + ":00h  Consumo hora: " + consumoHora);
// ...
System.out.println("Media de consumo semanal: " + media);
```

¿Qué observas en este código?

El fragmento del código trata sobre el consumo diario y semanal. Cuenta con un error el cual ha sido reiterado en clase numerosas veces, este error es el cometario "// ...", ya que se dejo claro en clase que no se debían utilizar comentarios en ningun contexto, con la intención de crear el menor número de líneas posibles.
La corrección propuesta es sencillamente eliminar ese comentario y conservar el resto del fragmento.

---

## Pregunta 6

Archivo: `Reto003.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/db74bf694d2a3fc707a9a6294d833d20a47131e1/entregas/Casta%C3%B1eda.Guillermo/Reto003.java) (Reto 003)

```java
String ABIERTA = "[ ]";
String CERRADA_APAGADA = "[º]";
String CERRADA_ENCENDIDA = "[*]";
String AVERIA = "[X]";
String MANTENIMIENTO = "[#]";
String ESPACIO = ":[    ]:";
```

¿Qué observas en este código?

---

## Pregunta 7

Archivo: `Reto003.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/db74bf694d2a3fc707a9a6294d833d20a47131e1/entregas/Casta%C3%B1eda.Guillermo/Reto003.java) (Reto 003)

```java
System.out.println("Simulación del hotel en la esquina de Agonía con Mortificación");
System.out.println("Ventana cerrada - Luz apagada - Luz encendida - Avería - Mantenimiento");
System.out.println("[ ] - [º] - [*] - [X] -[#]");
```

¿Qué observas en este código?

Este fragmento sobre el tipo de indicadores que pueden suceder no cuenta con ningún error; sin embargo, se podría mejorar su legibilidad en las 2 últimas líneas para hacer que el usuario entienda qué se quiere indicar.
La correción propuesta sería:
System.out.println("Simulación del hotel en la esquina de Agonía con Mortificación");
System.out.println("-------------------------------------------------------------");
System.out.println("Ventana cerrada  -  [ ]");
System.out.println("Luz apagada      -  [º]");
System.out.println("Luz encendida    -  [*]");
System.out.println("Avería           -  [X]");
System.out.println("Mantenimiento    -  [#]");

---

## Pregunta 8

Archivo: `Reto003.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/db74bf694d2a3fc707a9a6294d833d20a47131e1/entregas/Casta%C3%B1eda.Guillermo/Reto003.java) (Reto 003)

```java
System.out.println("               __/\__");
```

¿Qué observas en este código?

---

## Pregunta 9

Archivo: `Reto003.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/db74bf694d2a3fc707a9a6294d833d20a47131e1/entregas/Casta%C3%B1eda.Guillermo/Reto003.java) (Reto 003)

```java
if (columnaAveriada != -1 && hora == 8) {
    System.out.println(" Un rayo ha inutilizado la columna " + (columnaAveriada + 1));
}
if (plantaMantenimiento != -1 && hora == 8) {
    System.out.println(" Planta " + (plantaMantenimiento + 1) + " en mantenimiento");
}
```

¿Qué observas en este código?

---

## Pregunta 10

Archivo: `Reto003.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/db74bf694d2a3fc707a9a6294d833d20a47131e1/entregas/Casta%C3%B1eda.Guillermo/Reto003.java) (Reto 003)

```java
for (int j = 0; j < HABITACIONES; j++) {
    if (i == plantaMantenimiento) {
        edificio[i][j] = MANTENIMIENTO;
    } else if (j == columnaAveriada) {
        edificio[i][j] = AVERIA;
    } else {
```

¿Qué observas en este código?

Este fragmento trata sobre la realización de mantenimiento debido a averias.
El error está en el orden de las condiciones dentro del bloque if.
Primero se comprueba si la planta está en mantenimiento (i == plantaMantenimiento), y solo después si hay una columna averiada (j == columnaAveriada).
Esto provoca que, si una planta está en mantenimiento y además en esa misma columna hay una avería, solo se marque el mantenimiento y la avería no se muestre.
El código tapa la avería cuando coincide con una planta en mantenimiento, porque la primera condición se cumple antes y el resto del bloque ya no se ejecuta.
