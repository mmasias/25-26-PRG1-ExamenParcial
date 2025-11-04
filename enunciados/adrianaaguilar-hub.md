# Examen Parcial - adrianaaguilar-hub

**Usuario GitHub:** adrianaaguilar-hub
**Fecha:** 4 de noviembre de 2025
**Retos tenidos en cuenta:** Reto 001, Reto 002, Reto 003

---

## Instrucciones

A continuación encontrarás fragmentos de código extraídos de tus entregas. Cada fragmento contiene una o más situaciones relacionadas con los conceptos vistos en clase.

Para cada pregunta debes:
1) Identificar a qué se refiere la observación
2) Explicar si es o no un error y por qué
3) Proponer la corrección

Nota: Responde 5 de las 5 preguntas (en función a lo indicado en el examen).


---

## Pregunta 1

Archivo: `HeroeVsVampiroCompleto.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/cea77e114d2f9b9ba0f1a05dc17b598856bbc666/entregas/aguilarAdriana/retos/Reto002/HeroeVsVampiroCompleto.java) (Reto 002)

```java
if (ataqueElegidoCaballero == 1) {
    if (Math.random() <= PROB_ARMA_UNO_HEROE) {
        vidaVampiro = vidaVampiro - ARMA_UNO_HEROE;
        System.out.println("¡Tu Arma 1 golpea al vampiro! -" + ARMA_UNO_HEROE + " HP");
    } else {
        System.out.println("¡Tu Arma 1 falló!");
    }
}
if (ataqueElegidoCaballero == 2) { /* ... */ }
if (ataqueElegidoCaballero == 3) { /* ... */ }
```

¿Qué observas en este código?
---
En este codigo observo el funcionamiento de el ataque de un heroe, que esta mal nombrado con el "if (ataqueElegidoCaballero == 1)" indica que cuando se le asigne el valor 1 al ataque del heroe, se deberá evaluar en el segundo if "if (Math.random() <= PROB_ARMA_UNO_HEROE)" la probabilidad de que el ataque sea efectivo.

-Renombrar variable "ataqueElegidoCaballero", por ataqueElegidoHereo".
-Renombrar variable final double PROB_ARMA_UNO_HEROE, por final double PROBABILIDAD_ARMA_UNO_HEROE. Para una mejor comprension.

Si "Math.random()" devuelve un valor menor o igual que la probabilidad se ejecutara el codigo en donde se asigna el nuevo valor de la variable "vidaVampiro", al restarle lo que golpea el arma "vidaVampiro = vidaVampiro - ARMA_UNO_HEROE;", luego, se imprime lo que acaba de suceder en el contexto del juego, describiendo como el arma del caballero (en el contexto que es tu arma, porque tu eres el caballero) golpeo al vampiro, uniendo strings con la variable mediante el signo +.

-Renombrar la variable final "int ARMA_UNO_HEROE", por final int "DAÑO_ARMA_HEROE". Asi se haria mas facil la lectura y comprension del codigo.

Por ultimo en los ultimos if, se tendra que cambiar tambien el nombre de la variable "ataqueElegidoCaballero", por ataqueElegidoHereo".
Codigo corregido:
```java
if (ataqueElegidoHeroe == 1) {
    if (Math.random() <= PROBABILIDAD_ARMA_UNO_HEROE) {
        vidaVampiro = vidaVampiro - ARMA_UNO_HEROE;
        System.out.println("¡Tu Arma 1 golpea al vampiro! -" + ARMA_UNO_HEROE + " HP");
    } else {
        System.out.println("¡Tu Arma 1 falló!");
    }
}
if (ataqueElegidoHeroe == 2) { /* ... */ }
if (ataqueElegidoHeroe == 3) { /* ... */ }
```

---

## Pregunta 2

Archivo: `HeroeVsVampiroCompleto.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/cea77e114d2f9b9ba0f1a05dc17b598856bbc666/entregas/aguilarAdriana/retos/Reto002/HeroeVsVampiroCompleto.java) (Reto 002)

```java
if (vidaVampiro > 0) {
    int ataqueAleatorio = (int)(Math.random()*3) + 1;
    if (ataqueAleatorio == 1) { /* ... */ }
    if (ataqueAleatorio == 2) { /* ... */ }
    if (ataqueAleatorio == 3) { /* ... */ }
}
```

¿Qué observas en este código?
---
Este codigo describe lo que se hara cuando la vida del vampiro sea mayor a 0, se declarara la variable de ataque aleatorio.
-Renombrar la variable "int ataqueAleatorio" por "int ataqueAleatorioVampiro".
Codigo corregido:
```java
if (vidaVampiro > 0) {
    int ataqueAleatorioVampiro = (int)(Math.random()*3) + 1;
    if (ataqueAleatorioVampiro == 1) { /* ... */ }
    if (ataqueAleatorioVampiro == 2) { /* ... */ }
    if (ataqueAleatorioVampiro == 3) { /* ... */ }
}
```

---

## Pregunta 3

Archivo: `UnGuerrero.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/cea77e114d2f9b9ba0f1a05dc17b598856bbc666/entregas/aguilarAdriana/retos/Reto002/UnGuerrero.java) (Reto 002)

```java
int dañoGuerrero = 2;
System.out.println("¡El guerrero golpea!" + dañoGuerrero + " HP");
```

¿Qué observas en este código?
---
Lo primero que hace el codigo es asignarle un valor a la variable "int dañoGuerrero", se le asigna el valor de 2, luego el codigo debera imprimir el daño que ha hecho el guerrero, el valor de la variable dañoGuerrero.

---

## Pregunta 4

Archivo: `Edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/2efe7a9bd6bf4b36835e954ae820ea7084a6f295/entregas/aguilarAdriana/retos/Reto003/Edificio.java) (Reto 003)

```java
for (int hora = 0; hora <= 24; hora++) {
    // ...
}
```

¿Qué observas en este código?
---
El codigo define un ciclo de 24 horas mal programado, porque lo hace de 25, no de 24.
El correcto funcionamiento del codigo seria:
```java
for (int hora = 0; hora < 24; hora++) {
    // ...
}
```
Ahora si definiria solo 24 horas, no 25.
Se le asigna el valor 0 a la variable hora, mientras hora sea menor a 24 se le sumara 1. 
---

## Pregunta 5

Archivo: `Edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/2efe7a9bd6bf4b36835e954ae820ea7084a6f295/entregas/aguilarAdriana/retos/Reto003/Edificio.java) (Reto 003)

```java
System.out.print(":" + (abierto ? (encendido ? "[*]" : "[º]") : "[ ]") + ":");
```

¿Qué observas en este código?
---
El codigo presenta un operador ternario, a la hora de leerlo se puede volver algo confuso, ya que hay un operador dentro de otro, para resolverlo consideraria adecuado usar un if, else, de esta forma:
```
if (abierto) {
    if (encendido) {
        System.out.print(":[*]:");
    } else {
        System.out.print(":[º]:");
    }
} else {
    System.out.print(":[ ]:");
}
```
De esta manera el codigo sera mas facil de entender.
Primer if, evalua si "abierto = true", si es asi procedera a verificar mediante el segundo if se evalua si esta "encendido = true" o no, de esa forma se imprimira [*] para encendido y [º] para apagado. Mientras que si abierto = false, solo imprimira [ ].

---

