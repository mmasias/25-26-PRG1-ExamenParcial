# Examen Parcial - javierrodriguezrobles07-creator

**Usuario GitHub:** javierrodriguezrobles07-creator
**Fecha:** 4 de noviembre de 2025
**Retos tenidos en cuenta:** Reto 001, Reto 003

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

Archivo: `CalculadoraDePrecio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/b6839e92164766d6a4b5d2a8764e272be2c3b399/entregas/javierrodriguezrobles07-creator/CalculadoraDePrecio.java) (Reto 001)

```java
double precioConIva = precioEnEuros * (1 + tipoDeIva / 100.0);
double precioTotalAntesDescuento = precioConIva * cantidadDeArticulos;
double importeRebaja = precioTotalAntesDescuento * rebaja / 100.0;
double precioFinal = precioTotalAntesDescuento - importeRebaja;
```

¿Qué observas en este código?
Se calcula el precio con IVA de un producto segun su precio y al porcentaje IVA,luego se obtiene el precio total multiplicando el precio con IVA por la cantidad de articulos, despues se calcula el importe del descuento aplicando el porcentaje de rebaja del total y finalmente se obtiene el precio final

---

## Pregunta 2

Archivo: `CoversorSegundos.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/b6839e92164766d6a4b5d2a8764e272be2c3b399/entregas/javierrodriguezrobles07-creator/CoversorSegundos.java) (Reto 001)

```java
class ConversorSegundos {
    // ...
}
```

¿Qué observas en este código?

---

## Pregunta 3

Archivo: `DevolucionCambio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/b6839e92164766d6a4b5d2a8764e272be2c3b399/entregas/javierrodriguezrobles07-creator/DevolucionCambio.java) (Reto 001)

```java
final int Billete_100= 100;
final int Billete_50 = 50;
// ...
int Cambio = DineroUtilizado - DineroAPagar;
```

¿Qué observas en este código?

En este código vemos como los (final) declaran valores fijos que representan el valor de distintos billetes que son de 100 y de 50.
En int Cambio = DineroUtilizado - DineroAPagar; podemos ver como calcula el cambio restando el dinero que se utilizó para pagar, menos el dinero que se debe pagar.
---

## Pregunta 4

Archivo: `edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/b6839e92164766d6a4b5d2a8764e272be2c3b399/entregas/javierrodriguezrobles07-creator/edificio.java) (Reto 003)

```java
class SimulacionHotel {
    public static void main(String[] args) {
        // ...
    }
}
```

¿Qué observas en este código?

---

## Pregunta 5

Archivo: `edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/b6839e92164766d6a4b5d2a8764e272be2c3b399/entregas/javierrodriguezrobles07-creator/edificio.java) (Reto 003)

```java
while (dia <= DIAS) {
    int consumoDia = 0;
    int hora = 0;
    while (hora < HORAS) {
        // ...
        hora++;
    }
}
System.out.println("Media semanal: " + (consumoTotalSemana / 7));
```

¿Qué observas en este código?

---

## Pregunta 6

Archivo: `edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/b6839e92164766d6a4b5d2a8764e272be2c3b399/entregas/javierrodriguezrobles07-creator/edificio.java) (Reto 003)

```java
int p = PLANTAS;
while (p >= 1) {
    System.out.print(":");
    int c = 1;
    while (c <= HABITACIONES) {
```

¿Qué observas en este código?

---

## Pregunta 7

Archivo: `DevolucionCambio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/b6839e92164766d6a4b5d2a8764e272be2c3b399/entregas/javierrodriguezrobles07-creator/DevolucionCambio.java) (Reto 001)

```java
final int Billete_100= 100;
final int Billete_50 = 50;
final int Billete_20 = 20;
final int Billete_10 = 10;
final int Billete_5 = 5;
final int Moneda_2 = 2;
final int Moneda_1= 1;
```

¿Qué observas en este código?

En este codigo vemos como se declaran varias constantes de tipo int que representan distintas cantidades de dinero vemos como hay billetes de 100, 50, 20, 10, 5 y también vemos que hay monedas de 1 y 2.
al haber declarado las constantes, ya se tendria una base para hacer un codigo de conversor de dinero o de devolución de cambio.
No es un error esta correcto



---

## Pregunta 8

Archivo: `DevolucionCambio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/b6839e92164766d6a4b5d2a8764e272be2c3b399/entregas/javierrodriguezrobles07-creator/DevolucionCambio.java) (Reto 001)

```java
System.out.print("¿Cuanto dinero tienes que pagar?");
int DineroAPagar = scanner.nextInt();
System.out.print("¿Con cuanto vas a pagar?");
int DineroUtilizado = scanner.nextInt();
```

¿Qué observas en este código?

En este código vemos como se le hacen 2 preguntas al usuario para ello utiliza System.out.print("¿?"), luego usa Scanner para leer los dos valores numéricos que la persona ha enviado, si se mostrará el codigo completo veriamos probablemente como los 2 numeros que el usuario ha escrito los emplea para hacer calcular un pago o validar el pago.

---

## Pregunta 9

Archivo: `edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/b6839e92164766d6a4b5d2a8764e272be2c3b399/entregas/javierrodriguezrobles07-creator/edificio.java) (Reto 003)

```java
if (hayRayo && c == columnaRayo) {
    celda = "[X]";
} else if (hayMantenimiento && p == plantaMantenimiento && hora >= horaMantenimiento) {
    celda = "[#]";
} else if (persianaAbierta && luzEncendida) {
    celda = "[*]";
    consumoDia++;
} else if (persianaAbierta && !luzEncendida) {
    celda = "[º]";
} else {
    celda = "[ ]";
}
```

¿Qué observas en este código?

---

## Pregunta 10

Archivo: `ConversorSegundos.java` — [PRs del alumno](https://github.com/mmasias/25-26-PRG1/pulls?q=is%3Apr+author%3Ajavierrodriguezrobles07-creator+is%3Aall) (Reto 001)

```java
int dias = segundos / DIAS_EN_SEGUNDOS;
segundos = segundos % DIAS_EN_SEGUNDOS;

int horas = segundos / HORAS_EN_SEGUNDOS;
segundos = segundos % HORAS_EN_SEGUNDOS;
```

¿Qué observas en este código?

El código es parte de un proceso de conversion de de segundos en dias y horas para ello, divide una cantidad de segundos para convertirlo en una cantidad de dias y horas, lo primero que hace es calcular cuantos dias completos caben en la cantidad de segundos, luego actualiza el valor de segundos con el resto que quedó despues de extraer los dias y despues hace lo mismo para obtener las horas completas.

