# Examen Parcial - lucasmorales-crypto

**Usuario GitHub:** lucasmorales-crypto
**Fecha:** 4 de noviembre de 2025
**Retos tenidos en cuenta:** Reto 001, Reto 002, Reto 003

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

Archivo: `CalcularPrecioFinal.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/d83296a923aa5942aec2d22be8940360c1919d51/entregas/MoralesLucas/reto-001/CalcularPrecioFinal.java) (Reto 001)

```java
double descuento = 0;
if (cantidad >= 10) descuento = 5;
if (cantidad >= 50) descuento = 10;
if (cantidad >= 100) descuento = 15;
```

¿Qué observas en este código?

---

## Pregunta 2

Archivo: `ConvertirDuracion.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/d83296a923aa5942aec2d22be8940360c1919d51/entregas/MoralesLucas/reto-001/ConvertirDuracion.java) (Reto 001)

```java
int dias = s / 86400; s %= 86400;
int horas = s / 3600; s %= 3600;
int minutos = s / 60;
int segundos = s % 60;
```

¿Qué observas en este código?

##respuesta
El fragmento de código mostrado realiza una conversión de segundos (s) a días, horas, minutos y segundos.
El procedimiento es correcto y sigue un método común en programación para descomponer una cantidad total de segundos en unidades de tiempo mayores.En la priemra línea divide el total de segundos entre 86,400 (número de segundos que tiene un día) para obtener la cantidad de días completos, y luego usa el operador módulo (%=) para quedarse con el resto de segundos que no completan un día. En la segunda línea va a estar haciendo lo mismo para las horas, dividiendo entre 3,600 (segundos por hora) y actualizando nuevamente el valor de s. Por último en la tercera línea se va a estar calculando los minutos (dividiendo por 60) y finalmente los segundos restantes (con el módulo 60).

## Pregunta 3

Archivo: `DevolverCambio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/d83296a923aa5942aec2d22be8940360c1919d51/entregas/MoralesLucas/reto-001/DevolverCambio.java) (Reto 001)

```java
int cambio = paga - pagar;
// ...
int monedas1 = cambio / 1;
cambio = cambio % 1;
```

¿Qué observas en este código?

---

## Pregunta 4

Archivo: `BatallaHeroeVampirobase.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/d83296a923aa5942aec2d22be8940360c1919d51/entregas/MoralesLucas/reto-002/BatallaHeroeVampirobase.java) (Reto 002)

```java
while (hpGuerrero > 0 && hpVampiro > 0) {
    // ...
    if (hpVampiro <= 0) break;
    // ...
}
```

¿Qué observas en este código?

##respuesta
En este fragmento lo que estamos utilizando es la función de un bucle while, cuya condición lo que nos permite es controlar que tanto el guerrero "(hpGuerrero)" como el vampiro "( hpVampiro)" sigan con vida para que así sean capaces de  continuar el combate.

El bucle siempre se va a estar ejecutando mientras que ambos personajes tengan puntos de vida (hp) mayores que cero " > 0". Dentro del ciclo, se está incluyendo una condición adicional la cuál nos estará verificando si el vampiro ha perdido toda su vida (hpVampiro <= 0);. Si eso ocurre se estará utilizando la instrucción break para poder salir inmediatamente de dicho bucle.

Con la visión de sacarle un pero a este código seria:la comprobación interna if (hpVampiro <= 0) break;,esta no es estrictamente necesaria, ya que la condición del while nos está garantizando que el bucle se interrumpirá automáticamente siempre y cuando la "hpVampiro" deje de ser mayor que 0.

## Pregunta 5

Archivo: `Edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/d83296a923aa5942aec2d22be8940360c1919d51/entregas/MoralesLucas/reto-003/Edificio.java) (Reto 003)

```java
System.err.println(TECHO_ESPACIO_ABAJO);
for(int hora=0; hora<=24; hora++) {
    System.out.println("Son las " + hora + " horas"+" del día " + dia);
    // ...
}
```

¿Qué observas en este código?

##respuesta
Para mi el error en este codigo lo encontramos en su estructura, el System.err.println deberia estar dentro del "for" para que se aplique.

Otro problema lo observo en la condición del bucle (hora <= 24).
Esta condición hace que el ciclo se ejecute 25 veces, desde hora = 0 hasta hora = 24 integrado.
Sin embargo, en el sistema horario de 24 horas, las horas válidas van del 0 al 23.
La hora “24” no existe ya que el dia dura hasta las 23:59, ya que cuando el reloj llega a las 24:00, en realidad empieza un nuevo día con la hora 0 nuevamente.

Por lo tanto, no lo vemos a simple vista porque esta bien escrito, no es un problema de sintaxis, el problema esta en las horas, es decir, en la lógica, nosotros sabemos que el dia llega hasta las 23:59 y no va a llegar a mas porque después ya estariamos iniciando un nuevo día. El fallo se representa en la representación del tiempo,("Son las " + hora + " horas"+" del día " + dia)


## Pregunta 6

Archivo: `BatallaHeroeVampiro.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/d83296a923aa5942aec2d22be8940360c1919d51/entregas/MoralesLucas/reto-002/BatallaHeroeVampiro.java) (Reto 002)

```java
if (opcion == 1) {
    ataqueHeroe = 7;
    probExitoHeroe = 0.5;
} else if (opcion == 2) {
    ataqueHeroe = 15;
    probExitoHeroe = 0.25;
} else if (opcion == 3) {
    ataqueHeroe = 30;
    probExitoHeroe = 0.12;
} else {
    System.out.println("Opción no válida. Pierdes el turno.");
}
```

¿Qué observas en este código?

##respuesta
Para poder evitar que el programa continúe con valores incorrectos, cuando los usuarios introducimos una opción que no es válida, nos debemos asegurar que las variables probExitoHero y ataqueHeroe esten siempre teniendo en ellas un valor definido.

Una manera para poder hacer una correción acerca de dicho problema es asignar valores por defecto en el bloque else, de modo que, aunque el jugador pierda el turno, el programa va a mantener un estado controlado y sin riesgo de errores lógicos.

De esta forma, el programa va a seguir siendo coherente, evitando el uso de variables sin valor definido y refleja correctamente la penalización de “perder el turno”.

## Pregunta 7

Archivo: `BatallaHeroeVampirobase.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/d83296a923aa5942aec2d22be8940360c1919d51/entregas/MoralesLucas/reto-002/BatallaHeroeVampirobase.java) (Reto 002)

```java
if (random.nextDouble() < 0.5) {
    hpVampiro -= ataqueGuerrero;
    System.out.println("El guerrero golpea al vampiro con su hacha (-" + ataqueGuerrero + " HP)");
} else {
    System.out.println("El guerrero falla su ataque...");
}
```

¿Qué observas en este código?
##respuesta
En este fragmento utilizamos una estructura condicional que determina de manera aleatoria si el guerrero logra golpear al vampiro o este falla en su ataque.

La expresión "random.nextDouble() < 0.5" genera un número decimal aleatorio entre 0.0 y 1.0, y el ataque solo va a tener éxito cuando este número es menor que 0.5, lo que significa que el 50% de las veces el ataque acierta y el 50% falla.

Si el ataque tiene éxito, se va a reducir la vida del vampiro (hpVampiro) en la cantidad correspondiente a ataqueGuerrero y mostrando así un mensaje informativo. En caso contrario, simplemente se imprime que el guerrero falló el ataque.

