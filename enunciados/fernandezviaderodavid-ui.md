# Examen Parcial - fernandezviaderodavid-ui

**Usuario GitHub:** fernandezviaderodavid-ui
**Fecha:** 4 de noviembre de 2025
**Retos tenidos en cuenta:** Reto 003

---

## Instrucciones

A continuación encontrarás fragmentos de código extraídos de tus entregas. Cada fragmento contiene una o más situaciones relacionadas con los conceptos vistos en clase.

Para cada pregunta debes:
1) Identificar a qué se refiere la observación
2) Explicar si es o no un error y por qué
3) Proponer la corrección

Nota: Responde 5 de las 9 preguntas (en función a lo indicado en el examen).


---

## Pregunta 1

Archivo: `RetoEdificioBase.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/9b3bf8d7c1f80b5b9fa735fa35d5cfa5abe171cb/entregas/Reto-003/RetoEdificioBase.java) (Reto 003)

```java
for (int dia = 1; dia <= 7; dia++) {
    for (int hora = 1; hora <= 24; hora++) {
        System.out.println("Día " + dia + " - " + hora + ":00h");
        mostrarHotel(PLANTAS, HABITACIONES);
        System.out.println();
    }
}
```

¿Qué observas en este código?

 El código define en tiempo los 7 días de la semana y las 24 horas de cada día, mostrando el estado del hotel en cada momento, (postriormente en ese ejercicio se define como está cada lanta y cada habitación) . Están bien usados los bucles anidados y las variables tienen nombres claras.
En resumen el código funciona bien que en mi opinión es lo importante pero no descarto que se pueda hacer un código más limpio, con mis conocimientos creo que el código está lo más simplificado posible.


---

## Pregunta 2

Archivo: `RetoEdificioBase.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/9b3bf8d7c1f80b5b9fa735fa35d5cfa5abe171cb/entregas/Reto-003/RetoEdificioBase.java) (Reto 003)

```java
double probPersianaAbierta = Math.random();
double probLuzEncendida = Math.random();
boolean persianaAbierta = probPersianaAbierta < 0.7;
boolean luzEncendida = probLuzEncendida < 0.6;
```

¿Qué observas en este código?

Veo que el código crea probabilidades aleatorias para decidir si una persiana está abierta y si la luz está encendida. Usa Math.random( que esto sirve para generar un número aleatorio entre dos intervalos) correctamente y asigna valores booleanos claros.

---

## Pregunta 3

Archivo: `RetoEdificioBase.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/9b3bf8d7c1f80b5b9fa735fa35d5cfa5abe171cb/entregas/Reto-003/RetoEdificioBase.java) (Reto 003)

```java
if (persianaAbierta) {
    return "[ ]";
} else {
    if (luzEncendida) {
        return "[º]";
    } else {
        return "[*]";
    }
}
```

¿Qué observas en este código?

---

## Pregunta 4

Archivo: `RetoEdificioExtendido.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/9b3bf8d7c1f80b5b9fa735fa35d5cfa5abe171cb/entregas/Reto-003/RetoEdificioExtendido.java) (Reto 003)

```java
int consumoSemanal = 0;
// ...
for (int dia = 1; dia <= DIAS_SEMANA; dia++) {
    int consumoDia = 0;
    for (int hora = 1; hora <= HORAS_DIA; hora++) {
        int consumoHora = mostrarHotelYContar(PLANTAS, HABITACIONES);
        consumoDia += consumoHora;
        System.out.println("Día " + dia + " - " + hora + ":00h  Consumo hora: " + consumoHora);
    }
    System.out.println("Consumo total del día " + dia + ": " + consumoDia);
    consumoSemanal += consumoDia;
}
```

¿Qué observas en este código?
Lo primero es analizar la situación, ver y comentar que está haciendo cad parte del código.
consumoSemanal acumula el consumo total de toda la semana.
Bucle externo for (dia) recorre los días de la semana (DIAS_SEMANA).
Bucle interno for (hora) recorre las horas del día (HORAS_DIA).
mostrarHotelYContar(PLANTAS, HABITACIONES) devuelve el consumo de esa hora y probablemente muestra la información del hotel.
Se acumula el consumo diario (consumoDia) y el semanal (consumoSemanal).
Se imprime el consumo por hora y por día.El código está bastante bien la mejora que haría está relacionada con la Modularidad

Todo el cálculo está dentro de un bloque grande. Mejor separar cálculo y salida por consola.
Por ejemplo:

```java

static int calcularConsumoSemanal(int dias, int horas, int plantas, int habitaciones) {
    int consumoSemanal = 0;
    for (int dia = 1; dia <= dias; dia++) {
        int consumoDia = 0;
        for (int hora = 1; hora <= horas; hora++) {
            int consumoHora = mostrarHotelYContar(plantas, habitaciones);
            consumoDia += consumoHora;
            System.out.println("Día " + dia + " - " + hora + ":00h  Consumo hora: " + consumoHora);
        }
        System.out.println("Consumo total del día " + dia + ": " + consumoDia);
        consumoSemanal += consumoDia;
    }
    return consumoSemanal;
}

```
Esta es mi corrección con lo mejorado.
---

## Pregunta 5

Archivo: `RetoEdificioExtendido.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/9b3bf8d7c1f80b5b9fa735fa35d5cfa5abe171cb/entregas/Reto-003/RetoEdificioExtendido.java) (Reto 003)

```java
for (int dia = 1; dia <= DIAS_SEMANA; dia++) {
    int consumoDiaSimulado = (int) (600 + Math.random() * 80);
    System.out.print("D" + dia + ": " + consumoDiaSimulado + " | ");
}
```

¿Qué observas en este código?

---

## Pregunta 6

Archivo: `RetoEdificioExtendido.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/9b3bf8d7c1f80b5b9fa735fa35d5cfa5abe171cb/entregas/Reto-003/RetoEdificioExtendido.java) (Reto 003)

```java
for (int dia = 1; dia <= DIAS_SEMANA; dia++) {
    int consumoDiaSimulado = (int) (600 + Math.random() * 80); // simulamos un valor cercano
    System.out.print("D" + dia + ": " + consumoDiaSimulado + " | ");
}
```

¿Qué observas en este código?

---

## Pregunta 7

Archivo: `RetoEdificioBase.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/9b3bf8d7c1f80b5b9fa735fa35d5cfa5abe171cb/entregas/Reto-003/RetoEdificioBase.java) (Reto 003)

```java
static String generarVentana() {
    double probPersianaAbierta = Math.random(); // 0–1
    double probLuzEncendida = Math.random();

    boolean persianaAbierta = probPersianaAbierta < 0.7;
    boolean luzEncendida = probLuzEncendida < 0.6;
```

¿Qué observas en este código?

Lo primero es explicar que hace cada uno de los comados
Math.random() genera un número double (que significa que es un número con decimales) entre 0 y 1 ambos incluidos
probPersianaAbierta < 0.7 → 70% de probabilidad de que la persiana esté abierta.
probLuzEncendida < 0.6 → 60% de probabilidad de que la luz esté encendida.

Define dos variables booleanas (persianaAbierta y luzEncendida) según esas probabilidades (siguiedo con las fórmulas de probabilidad vistas en bachiller y en un fúturo no muy lejano por nuestro gran profesor Jorge). las posibilidades de que eso no ocurra son= 1-P de que ocurra, esto no es necesario añadirlo al código porque se da por entendido.

Obsrevo dos problemas:
El método no está completo y es muy grave
Abre con { pero nunca se cierra siendo este un fallo muy grave, en java cualquier llave, parentesis corchete etc... Siempre hay ue cerrarlo.
No devuelve ningún String, aunque la firma dice static String generarVentana(). Esto producirá error de compilación si no se añade un return.
Mi codigo corregido es el siguiente:
 ```java

static String generarVentana() {

    double probPersianaAbierta = Math.random(); // 0–1
    double probLuzEncendida = Math.random();

    boolean persianaAbierta = probPersianaAbierta < 0.7;
    boolean luzEncendida = probLuzEncendida < 0.6;

  
    if (persianaAbierta) {
        return "[ ]";          // Persiana abierta
    } else if (luzEncendida) {
        return "[º]";          // Persiana cerrada y luz encendida
    } else {
        return "[*]";          // Persiana cerrada y luz apagada
    }
}
```
Cambios realizados:

Cerré el método y añadí un return consistente con la firma String.

Simplifiqué el if usando else if, como en la corrección anterior, manteniendo claridad.


Se mantiene la modularidad: ahora puedes llamar a generarVentana() desde cualquier lugar.

---

## Pregunta 8

Archivo: `RetoEdificioExtendido.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/9b3bf8d7c1f80b5b9fa735fa35d5cfa5abe171cb/entregas/Reto-003/RetoEdificioExtendido.java) (Reto 003)

```java
if (luzEncendida) {
    lucesEncendidas++;
}

// mostramos el estado visual ASCII
if (persianaAbierta) {
    System.out.print("[ ]");
} else {
    if (luzEncendida) {
        System.out.print("[º]");
    } else {
        System.out.print("[*]");
    }
}
```

¿Qué observas en este código?
 En este codigo se puede ver una estructura if-else, esto quiere decir que existe la posibilidad de que el código decide cómo mostrar visualmente el estado de una ventana y decir cómo debe imprimirse en condicíon de su estado, según si la persiana está abierta y si la luz está encendida ó con la posibilidad de que no y además cuenta las luces encendidas.Los bloques anidados podrían simplificarse para mejorar la legibilidad.
Para mejorar al usar if-else más planos o un método separado para la visualización, mantener nombres descriptivos y evitar anidamientos excesivos.
con lo que he progresado mi codigo seria así:

```java
if (luzEncendida) {
    lucesEncendidas++;
}

if (persianaAbierta) {
    System.out.print("[ ]");
} else if (luzEncendida) {
    System.out.print("[º]");
} else {
    System.out.print("[*]");
}

```
Cambios realizados:

Reemplazado else { if (...) {...} else {...} } por else if para mayor claridad.

---

## Pregunta 9

Archivo: `RetoEdificioExtendido.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/9b3bf8d7c1f80b5b9fa735fa35d5cfa5abe171cb/entregas/Reto-003/RetoEdificioExtendido.java) (Reto 003)

```java
if (hab < habitaciones) System.out.print(":");
```

¿Qué observas en este código?


