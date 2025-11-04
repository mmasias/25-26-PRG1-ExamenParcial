# Examen Parcial - mateobayon8-hub

**Usuario GitHub:** mateobayon8-hub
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

Archivo: `Building.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/7c4da57b9ac62e54aed91fe9ff1fdbd0a2c6e82d/entregas/bayonMateo/Building.java) (Reto 003)

```java
for (int day = 0; day <= 6; day = day + 1) {
    for (int hour = 0; hour <= 23; hour = hour + 1) {
        // ...
    }
}
```

¿Qué observas en este código?

Dos ciclos 'for' que establecen, por primera parte, un ciclo repetido siete veces (imitando días) y, por otra parte, otro ciclo repetido veintitres veces (imitando las 24 horas de un día). Se pueden ver varios error al establecer ambos ciclos, se ve una sobrecomplicación al establecer cambiar el paso por el que se repite el ciclo hasta alcanzar la cifra deseada, también se puede observar una sobrecomplicación al establecer el número de veces que se debe repetir el ciclo.

```java
for (int day = 0; day < 7; day++) {
    for (int hour = 0; hour < 24; hour++) {
        // ...
    }
}
```

## Pregunta 2

Archivo: `Building.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/7c4da57b9ac62e54aed91fe9ff1fdbd0a2c6e82d/entregas/bayonMateo/Building.java) (Reto 003)

```java
for (int height = 0; height <= 6; height = height + 1) {
    for (int width = 0; width <= 5; width = width + 1) {
        System.out.print(":");
        double chanceClosed = Math.random();
        double chanceLight = Math.random();
        int realHeight = 7 - height;
        if (width == 3) { System.out.print("[    ]:"); }
        // ... impresiones por ancho y etiqueta de planta
    }
}
```

¿Qué observas en este código?

---

## Pregunta 3

Archivo: `Building.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/7c4da57b9ac62e54aed91fe9ff1fdbd0a2c6e82d/entregas/bayonMateo/Building.java) (Reto 003)

```java
if (chanceClosed < 0.70) {
    // ventanas cerradas
} else {
    if (chanceLight < 0.60) {
        // [*]
    } else {
        // [º]
    }
}
```

¿Qué observas en este código?

---

## Pregunta 4

Archivo: `Building.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/7c4da57b9ac62e54aed91fe9ff1fdbd0a2c6e82d/entregas/bayonMateo/Building.java) (Reto 003)

```java
System.out.println(BASE_BUILDING1);
System.out.println(BASE_BUILDING2);
System.out.println(BASE_BUILDING3);
System.err.println("Day " + day + " " + hour + ":00 h");
```

¿Qué observas en este código?

---

## Pregunta 5

Archivo: `Building.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/7c4da57b9ac62e54aed91fe9ff1fdbd0a2c6e82d/entregas/bayonMateo/Building.java) (Reto 003)

```java
final String separator = " _ __ ";
// ... se imprime al final de fila junto a Pn
```

¿Qué observas en este código?

Se establece una variable tipo 'final String' como un separador para separar el edificio del número de la planta que está intentando mostrar respectivamente. No hace uso de la nomenclatura adecuada para denominar una variable de ese tipo (un ejemplo sería 'WINDOW_SEPARATOR'). Aunque, en verdad, esa variable no es necesaria para nada, simplemente se puede incluir ese separador como texto puro al renderizar el edificio, se simplificaría bastante.

```java
if (chanceLight < 0.60) {
    if (width == 2) {
        System.out.print("[*]");
    } else if (width == 5) {
        System.out.print("[*]:" + " _ __ P" + realHeight);
    } else {
        System.out.print("[*]:");
    }
}
```
## Pregunta 6

Archivo: `changeCalculator.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/256bd224386dfdcf63c87c9f57affdb807614668/entregas/bay%C3%B3nMateo/changeCalculator.java) (Reto 001)

```java
public class changeCalculator {
    public static void main(String[] args) {
```

**¿Qué error hay en la declaración de la clase? Corrígelo.**

Si de verdad me he equivocado en esto, me voy a sentir muy avergonzado, no sé si es un error que he tenido en el ejercicio. Simplemete faltan llaves para cerrar la clase y el main.

```java
public class changeCalculator {
    public static void main(String[] args) {
        }
}
```

## Pregunta 7

Archivo: `WarriorVersusVampire.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/e44a22eab4ad72e5aaf8a13834da2d5fdde8c290/entregas/bay%C3%B3nMateo/WarriorVersusVampire.java) (Reto 002, líneas 17-24)

```java
System.out.println("[Narrator] You walk into a dark forest...");
System.out.println("(Press ENTER to continue)");
String enter1 = scanner.nextLine();
System.out.println("[Narrator] ... You feel a dark presence surround you...");
String enter2 = scanner.nextLine();
System.out.println("[Narrator] ... You hear steps coming towards you...");
String enter3 = scanner.nextLine();
System.out.println("[Narrator] ... It's Count Totemir! The most evil vampire in the country!");
String enter4 = scanner.nextLine();
```

**¿Qué error hay con las variables declaradas? Propón una solución.**

Estaba muy orgulloso de esta parte. No estoy completamente seguro de que haya nada mal, mi intención simplemente era añadir un poco de inmersión, soltar todas esas líneas a la vez me parecía poco atmosférico y me pareció buena idea implementar una manera en la cual el usuario pueda leer el texto a su propio ritmo. Es posible que haya usado una nomenclatura equivocada con las variables. Podría haber usado un bocle para ahorrar líneas de código.

## Pregunta 8

Archivo: `Building.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/7c4da57b9ac62e54aed91fe9ff1fdbd0a2c6e82d/entregas/bayonMateo/Building.java) (Reto 003, líneas 6-13)

```java
final String ROOF_BUILDING1 = "               __/\\__              ";
final String ROOF_BUILDING2 = "  |    |    |  |####|  |    |    |  ";
final String ROOF_BUILDING3 = "====================================";

final String BASE_BUILDING1 = "     ==========================     ";
final String BASE_BUILDING2 = "   ==============================   ";
final String BASE_BUILDING3 = " ================================== ";

final String separator = " _ __ ";
```

**Analiza este código. ¿Qué errores encuentras?**

No es necesario establecer una variable para cada línea que se quiera renderizar, se pueden incluir en una sola variable, simplificando el código. También, como he mencionado previamente, la variable "separator" no solo tiene la nomenclatura incorrecta, sino que tampoco es necesaria ya que ese separador se puede incluir como texto puro al renderizar el edificio.

```java
final String ROOF_BUILDING = "               __/\\__              " + 
"  |    |    |  |####|  |    |    |  " + 
"====================================" ;

final String BASE_BUILDING = "     ==========================     " + 
"   ==============================   " + 
" ================================== ";

final String SEPARATOR = " _ __ ";
```

## Pregunta 9

Archivo: `Building.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/7c4da57b9ac62e54aed91fe9ff1fdbd0a2c6e82d/entregas/bayonMateo/Building.java) (Reto 003, línea 71)

```java
System.out.println(BASE_BUILDING3);

System.out.println();
System.err.println("Day " + day + " " + hour + ":00 h");
```

**¿Qué está mal en este código? Explica y corrige.**

---

## Pregunta 10

Archivo: `changeCalculator.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/256bd224386dfdcf63c87c9f57affdb807614668/entregas/bay%C3%B3nMateo/changeCalculator.java) (Reto 001, fragmento)

```java
int twoHundredBills = change > 200 ? change / 200 : 0;
change = change - (twoHundredBills * 200);

int oneHundredBills = change > 100 ? change / 100 : 0;
change = change - (oneHundredBills * 100);

int fiftyBills = change > 50 ? change / 50 : 0;
change = change - (fiftyBills * 50);
```

**Refactoriza este código:**

a) Elimina operadores innecesarios

b) Simplifica las operaciones

c) Muestra cómo quedaría una iteración mejorada

```java
int twoHundredBills = change > 200 ? change : 0;
change = change - twoHundredBills;

int oneHundredBills = change > 100 ? change : 0;
change = change - oneHundredBills;

int fiftyBills = change > 50 ? change : 0;
change = change - fiftyBills;
```
