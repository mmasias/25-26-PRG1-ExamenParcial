# Examen Parcial - hugoastoreca-svg

**Usuario GitHub:** hugoastoreca-svg
**Fecha:** 4 de noviembre de 2025
**Retos tenidos en cuenta:** Reto 001, Reto 002, Reto 003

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

Archivo: `GuerreroVsVampiro.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/16fce73f7e86ff94ebff72fcb8be701559f96ba5/entregas/AstorecaHugo/reto-002/GuerreroVsVampiro.java) (Reto 001/PRG1)

```java
do {
    if (Math.random() < PORCENTAJE_EXITO_GUERRERO) {
        vidaVampiro -= DAÑO_ESPADA;
        System.out.println("El vampiro ha recibido");
    } else {
        System.out.println("El vampiro ha esquivado");
    }
    // ...
} while (!algunMuerto);
```

¿Qué observas en este código?
En este fragmemto de código puedo observar un comando do el cual el bloque de coódigo que tu escribas dentro del do solo los va a hacer con la condicio que tu le des, en este caso le esta dando de que la condición de que cuando un numero random sea menor a la porbabilidad de exito del guerrero, que esta definida mas arriba en el código, a la vida del vampiro le reste lo equivalente a el daño de la espada que esta identificado en la parte incial del código, y además imrpima  "El vampiro ha recibido", pero si ese numero no es menor que la probabilidad entoces imprime "El vampiro ha esquivado". Fuera del bloque de codigo del do, aparece un bucle while el cual da como condición que si no hay algun muerto haga lo que se defina dentro de su bucle, hasta que haya algun muerto y ahi se pararía el bucle while.


---

## Pregunta 2

Archivo: `CalcularPrecioFinal.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/16fce73f7e86ff94ebff72fcb8be701559f96ba5/entregas/AstorecaHugo/reto-001/CalcularPrecioFinal.java) (Reto 001)

```java
double precioInicial = precioCentimos / 100.0;
double precioSinDescuento = precioInicial * cantidadProducto;
double precioConDescuento = precioSinDescuento - (precioSinDescuento * descuento / 100);
double precioFinal = precioConDescuento * (1 + tipoIVA / 100.0);
double precioTotal = precioFinal * cantidadProducto;
```

¿Qué observas en este código?

---

## Pregunta 3

Archivo: `ConvertirDuracion.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/16fce73f7e86ff94ebff72fcb8be701559f96ba5/entregas/AstorecaHugo/reto-001/ConvertirDuracion.java) (Reto 001)

```java
final int DIAS_EN_SEGUNDOS = 86400;
final int HORAS_EN_SEGUNDOS = 3600;
final int MINUTOS_EN_SEGUNDOS = 60;
int dias = segundos / DIAS_EN_SEGUNDOS;
int horas = (segundos % DIAS_EN_SEGUNDOS) / HORAS_EN_SEGUNDOS;
```

¿Qué observas en este código?

---

## Pregunta 4

Archivo: `Edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/16fce73f7e86ff94ebff72fcb8be701559f96ba5/entregas/AstorecaHugo/reto-003/Edificio.java) (Reto 003)

```java
System.out.println("TECHO_ALTO");
System.out.println("TECHO_MEDIO");
System.out.println("TECHO_BAJO");
```

¿Qué observas en este código?
En este fragmento de código puedo observar como esta impriminedo el techo de un edificio que esta identificado en la parte inicial del código, y además como el techo tiene tres alturas lo tenemos que imprimir con el System.out.println( ), para que cuando termine de impirmir una parte del techo salte de linea y no lo imprima todo seguido.

---

## Pregunta 5

Archivo: `Edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/16fce73f7e86ff94ebff72fcb8be701559f96ba5/entregas/AstorecaHugo/reto-003/Edificio.java) (Reto 003)

```java
System.out.print(!abierta ? VENTANA_CERRADA : (encendida ? VENTANA_ABIERTA_CON_LUZ : VENTANA_ABIERTA_SIN_LUZ));
if (columna == 3) {
    System.out.println(SEPARADOR);
}
```

¿Qué observas en este código?
En este bloque de código puedo observar un bloque que código que esta dentro de un bucle for el cual nos dice cuantas veces hacerlo, dentro de este bucle nos enseña como se declara la variable abierta y como se declara la  variable encendida, y seguido podemos ver cuando imprimir un caso u otro en el que vemos que sale que si no esta abierta, imprimir la ventana cerrada ya declarada en la parte incial del código y después hace lo mismo con la variable encendida en la que dice que si esta encendida dibuje la ventana con luz y sino dibuje la ventana cerrada, en la siguientes lineas dentro de este bucle for hay un if en el que nos dice que si la columna es igual a tres, un doble igula para que sea igual a ese número, entomces si es igual a tres nos dibuja el separador en todas las repeticiones de el bucle for, que esta definido en incio del código.


---

## Pregunta 6

Archivo: `Edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/16fce73f7e86ff94ebff72fcb8be701559f96ba5/entregas/AstorecaHugo/reto-003/Edificio.java) (Reto 003)

```java
System.out.println("Son las" +hora+ "del día"+dia) ;
System.out.println("TECHO_ALTO");
System.out.println("TECHO_MEDIO");
System.out.println("TECHO_BAJO");
```

¿Qué observas en este código?


---

## Pregunta 7

Archivo: `Edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/16fce73f7e86ff94ebff72fcb8be701559f96ba5/entregas/AstorecaHugo/reto-003/Edificio.java) (Reto 003)

```java
} System.out.println("BASE");
```

¿Qué observas en este código?


En este fragemnto de código, puedo observar que fuera de un bucle for se esta imprimiendo una variable que esta identificada en la parte incial del ejercicio que dibuja la base del edificio en este caso. Es te fragmento podía mejorarlo poniendolo mas ordenado en otra liena de coógi para que asi se vea mas límpio y no parezca que esta desordenado.


## Pregunta 8

Archivo: `ConvertirDuracion.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/16fce73f7e86ff94ebff72fcb8be701559f96ba5/entregas/AstorecaHugo/reto-001/ConvertirDuracion.java) (Reto 001)

```java
System.out.println ( minutos + "minutos");
System.out.println ( segundos + "segundos");
System.out.println ( horas + "horas");
System.out.println ( dias + "dias");
```

¿Qué observas en este código?
En este fragmento de código puedo ver como esta imprimiendo en cuatro lineas de código, usando el System.out.println() para que cuando termine de imprimir lo que pones dentro del parentesis salte de linea automaticamente, esta imprimiendo en la primera los minutos, en la siguiente los segundos, en la siguiente las horas y en la última los días, todas ellas definidas mas arriba usando operaciones para poder asi convertir esa duración. Etse código lo mejoraría poniendo primero los días, despues las horas, despues los minutos y por último los segundos.



---

## Pregunta 9

Archivo: `GuerreroVsVampiroExtendido.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/16fce73f7e86ff94ebff72fcb8be701559f96ba5/entregas/AstorecaHugo/reto-002/GuerreroVsVampiroExtendido.java) (Reto 002)

```java
int ataque = ((int) (Math.random() * 100)) % 3 + 1;
```

¿Qué observas en este código?


