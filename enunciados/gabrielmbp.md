# Examen Parcial - GabrielMBP

**Usuario GitHub:** GabrielMBP
**Fecha:** 4 de noviembre de 2025
**Retos tenidos en cuenta:** Reto 003

---

## Instrucciones

A continuación encontrarás fragmentos de código extraídos de tus entregas. Cada fragmento contiene una o más situaciones relacionadas con los conceptos vistos en clase.

Para cada pregunta debes:
1) Identificar a qué se refiere la observación
2) Explicar si es o no un error y por qué
3) Proponer la corrección

Nota: Responde 5 de las 7 preguntas (en función a lo indicado en el examen).


---

## Pregunta 1

Archivo: `Edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/12dc820d49fab9feaab0d46987da27bf2236b0d1/entregas/bejarGabriel/reto003/Edificio.java) (Reto 003)

```java
int PERSIANA_ABIERTA = 0.7;
int LUZ_ENCENDIDA = 0.6;
```

¿Qué observas en este código?

El primer erroe que noto a simple vista es que las variables deben de estar en lowerCamelCase ya que no son final int, el uso de SNAKE_CASE solo se utiliza para declarar variables final. En mejora del codigo se podrian declarar las variables como final. El segundo errer crucial es que uso int para un número decimal, cuando deberia de ser un double o un float, en este caso lo corregire con double.

```java
double persiana_abierta = 0.7;
double luz_encendida = 0.6;
```
o
```java
final double PERSIANA_ABIERTA = 0.7;
final double LUZ_ENCENDIDA = 0.6;
```

---

## Pregunta 2

Archivo: `Edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/12dc820d49fab9feaab0d46987da27bf2236b0d1/entregas/bejarGabriel/reto003/Edificio.java) (Reto 003)

```java
for (int planta = 1; planta <= 6; planta++) {
    for (int columna = 1; columna <= 6; columna++) {
        abierta = Math.random() < PERSIANA_ABIERTA;
        encendida = Math.random() < LUZ_ENCENDIDA;
        System.out.println(!abierta ? VENTANA_CERRADA : encendida ? VENTANA_ABIERTA_CON_LUZ : VENTANA_ABIERTA_SIN_LUZ);
        if (columna == 3) {
            System.out.print(SEPARADOR);
        }
    }
}
```

¿Qué observas en este código?

Falta agregar un salto de línea al final de las columnas, para que no se escriba todo de corrido. Esto se puede corregir con un System.out.println() que funciona como salto.

```java
for (int planta = 1; planta <= 6; planta++) {
    for (int columna = 1; columna <= 6; columna++) {
        abierta = Math.random() < PERSIANA_ABIERTA;
        encendida = Math.random() < LUZ_ENCENDIDA;
        System.out.println(!abierta ? VENTANA_CERRADA : encendida ? VENTANA_ABIERTA_CON_LUZ : VENTANA_ABIERTA_SIN_LUZ);
        if (columna == 3) {
            System.out.print(SEPARADOR);
        }
    }
    System.out.println()
}
```

---

## Pregunta 3

Archivo: `Edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/12dc820d49fab9feaab0d46987da27bf2236b0d1/entregas/bejarGabriel/reto003/Edificio.java) (Reto 003)

```java
for (int dia = 1; dia <= 7; dia++) {
    for (int hora = 0; hora < 24; hora++) {
        System.out.println("Hora " + hora + " del día " + dia);
        // ...
    }
}
```

¿Qué observas en este código?

---

## Pregunta 4

Archivo: `Edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/12dc820d49fab9feaab0d46987da27bf2236b0d1/entregas/bejarGabriel/reto003/Edificio.java) (Reto 003)

```java
final String SEPARADOR = "[    ]";
// ... uso para la columna central
```

¿Qué observas en este código?

Esta es una declaración de variable se utiliza de manera estetica a posteriori, para la construccion del "edificio" y que se separen  las columnas de en medio. No observo una corrección en esta parte, simplemente se podría decir que no es necesario para que funcione, pero si para que se vea bien.

---

## Pregunta 5

Archivo: `Edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/12dc820d49fab9feaab0d46987da27bf2236b0d1/entregas/bejarGabriel/reto003/Edificio.java) (Reto 003)

```java
class Edificio {
    public static void main(String[] args) {
        // ...
    }
}
```

¿Qué observas en este código?

---

## Pregunta 6

Archivo: `Edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/12dc820d49fab9feaab0d46987da27bf2236b0d1/entregas/bejarGabriel/reto003/Edificio.java) (Reto 003)

```java
boolean abierta, encendida;

for (int dia = 1; dia <= 7; dia++) {
    for (int hora = 0; hora < 24; hora++) {
```

¿Qué observas en este código?

Esta parte del codigo esta bien, las variables tienen los nombres correctos para las funciones que realizan y no son final pues cambiaran a lo largo de las iteraciones que hayan.

---

## Pregunta 7

Archivo: `Edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/12dc820d49fab9feaab0d46987da27bf2236b0d1/entregas/bejarGabriel/reto003/Edificio.java) (Reto 003)

```java
for (int columna = 1; columna <= 6; columna++) {
    abierta = Math.random() < PERSIANA_ABIERTA;
    encendida = Math.random() < LUZ_ENCENDIDA;
    System.out.println(!abierta ? VENTANA_CERRADA : encendida ? VENTANA_ABIERTA_CON_LUZ : VENTANA_ABIERTA_SIN_LUZ);
    if (columna == 3) {
        System.out.print(SEPARADOR);
    }
}
```

¿Qué observas en este código?

Hay un error en: System.out.println(!abierta ? VENTANA_CERRADA : encendida ? VENTANA_ABIERTA_CON_LUZ : VENTANA_ABIERTA_SIN_LUZ); ya que debería de ser solo un System.out.print y no System.out.println. La corrección sería de la siguiente manera:

```java
for (int columna = 1; columna <= 6; columna++) {
    abierta = Math.random() < PERSIANA_ABIERTA;
    encendida = Math.random() < LUZ_ENCENDIDA;
    System.out.print(!abierta ? VENTANA_CERRADA : encendida ? VENTANA_ABIERTA_CON_LUZ : VENTANA_ABIERTA_SIN_LUZ);
    if (columna == 3) {
        System.out.print(SEPARADOR);
    }
}
```
No estoy incluyendo la corrección del salto de línea que corregi en una pregunta anterior.