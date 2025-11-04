# Examen Parcial - albertomeriino

**Usuario GitHub:** albertomeriino
**Fecha:** 4 de noviembre de 2025
**Retos tenidos en cuenta:** Reto 001, Reto 002

---

## Instrucciones

A continuación encontrarás fragmentos de código extraídos de tus entregas. Cada fragmento contiene una o más situaciones relacionadas con los conceptos vistos en clase.

Para cada pregunta debes:
1) Identificar a qué se refiere la observación
2) Explicar si es o no un error y por qué
3) Proponer la corrección

Nota: Responde 5 de las 8 preguntas (en función a lo indicado en el examen).


---

## Pregunta 1

Archivo: `MinijuegoPelea.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3eaf8d2a0d715688103d9cb819d96a8a995dae38/entregas/masiasManuel/merinoAlberto/Reto002/MinijuegoPelea.java) (Reto 002)

```java
double probabilidadGolpe = 0;
// ...
do {
    // lógica del turno
} while (!algunMuerto);
```

¿Qué observas en este código?

En este código se observa como se le asigna un valor a la probabilidad de golpe q previamente ya se le habia asignado a cada uno de los personajes, al vampiro y al guerrero, por lo cual la forma correcta de escribir este código seria eliminando la linea "double probabilidad = 0;" ya que en este caso no efectua nada dentro del código.
---

## Pregunta 2

Archivo: `MinijuegoPelea.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3eaf8d2a0d715688103d9cb819d96a8a995dae38/entregas/masiasManuel/merinoAlberto/Reto002/MinijuegoPelea.java) (Reto 002)

```java
final int DAÑO_ESPADA = 2;
final int DAÑO_MORDIDA = 4;
String Ganador = vidaGuerrero > 0 ? "El guerrero epico ha ganado la pelea." : "El sucio vampiro ha ganado la pelea.";
```

¿Qué observas en este código?

---

## Pregunta 3

Archivo: `CalculadoraDeCambio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3eaf8d2a0d715688103d9cb819d96a8a995dae38/entregas/masiasManuel/merinoAlberto/Reto001/CalculadoraDeCambio.java) (Reto 001)

```java
int billetes200 = dineroDevuelto / 200;
// ...
int billetes100 = dineroDevuelto / 100;
// ...
int billetes50 = dineroDevuelto / 50;
// ...
int monedas1 = dineroDevuelto / 1;
```

¿Qué observas en este código?

En este código se puede observar la calculadora de cambio, el error que hay aqui es que los números por los que se dividen son "números fantasmas o números falsos" ya que estos no se sabe de donde vienen y son números que no sabes ni su función ni utilidad; la forma correcta de hacer este código y de arreglarlo seria a cada uno de estos números fantasmas o invisibles agregarlos a una constante, es decir para cada número habria que hacer una constante de la siguiente manera: "final int DIVISION_200 = 200;" "final int DIVISION_100 = 100;" y así con cada uno de estos números.

---

## Pregunta 4

Archivo: `CalculadoraDeCambio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3eaf8d2a0d715688103d9cb819d96a8a995dae38/entregas/masiasManuel/merinoAlberto/Reto001/CalculadoraDeCambio.java) (Reto 001)

```java
System.out.println("Cantidad de dinero a pagar: ");
int dineroPorPagar = scanner.nextInt();
System.out.println("Cantidad de dinero que se paga: ");
int dineroEntregado = scanner.nextInt();
int dineroDevuelto = dineroEntregado - dineroPorPagar;
```

¿Qué observas en este código?

En este código se observa como se le pide al usuario una cantidad de dinero que tiene que pagar y una cantidad de dinero que paga, lo que pasa es que las variantes estan nombradas de una forma que pueden llegar a confusión, ya que por una parte el nombre se asemeja y se podrian confundir, a parte de eso las dos supuestas variables no deberian ser variables, deberian ser constantes, ya que es un número que una vez escrito por el usuario no va a cambiar en ningun momento, lo que habria que hacer es cambiar el "int" por un "final int" y a su vez cambiar el estilo de escritura "camel case (dineroPorPagar)" por "screaming snake case (DINERO_POR_PAGAR)". En cambio la variable "dineroDevuelto" esta bien escrito por que mas adelante se va a operar con el y su valor cambiara a lo largo del código. Por lo cual la forma correcta de escribir este código seria cambiar los nombres de las variables, ahora constantes por unos que no sean mas confusos y pasarlos a constantes de la siguiente forma: 

```java
System.out.println("Cantidad de dinero que tienes que pagar: ");
final int DINERO_QUE_TIENES_QUE_PAGAR = scanner.nextInt();
System.out.println("Cantidad de dinero que entregas: ");
final int DINERO_ENTREGADO = scanner.nextInt();
int dineroDevuelto = DINERO_QUE_TIENES_QUE_PAGAR - DINERO_ENTREGADO;
```
De esta forma el código queda mas claro y bien hecho.
---

## Pregunta 5

Archivo: `CalculadoraDeCambio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3eaf8d2a0d715688103d9cb819d96a8a995dae38/entregas/masiasManuel/merinoAlberto/Reto001/CalculadoraDeCambio.java) (Reto 001)

```java
Scanner scanner = new Scanner(System.in);
// ...
```

¿Qué observas en este código?

En este código se observa un scanner para que el usuario pueda dar un valora a cada una de las constantes, y aunque de esa forma funcione esta mejor escrito de la siguiente manera:
"Scanner scanner = new Scanner(System.in);"

---

## Pregunta 6

Archivo: `MinijuegoPelea.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3eaf8d2a0d715688103d9cb819d96a8a995dae38/entregas/masiasManuel/merinoAlberto/Reto002/MinijuegoPelea.java) (Reto 002, líneas 4-6)

```java
final int DAÑO_ESPADA = 2;
int vidaGuerrero = 20;
final double PORCENTAJE_EXITO_GUERRERO = 0.5;
```

¿Qué observas en este código?

---

## Pregunta 7

Archivo: `CalculadoraDeCambio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3eaf8d2a0d715688103d9cb819d96a8a995dae38/entregas/masiasManuel/merinoAlberto/Reto001/CalculadoraDeCambio.java) (Reto 001, líneas 35-36)

```java
int monedas1 = dineroDevuelto / 1;
dineroDevuelto = dineroDevuelto % 1;
```

¿Qué observas en este código?

En este caso se obseva como se utiliza un operador aritmético de división y otro de resto de la división, en este caso no haria falta reiterar sobre la variable "dineroDevuelto" ya que las monedas de 1 dan la misma cantidad en la división y en  el resto; la forma correcta de hacer este código seria eliminando toda la última fila: "dineroDevuelto = dineroDevuelto % 1;"

---

## Pregunta 8

Archivo: `MinijuegoPelea.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3eaf8d2a0d715688103d9cb819d96a8a995dae38/entregas/masiasManuel/merinoAlberto/Reto002/MinijuegoPelea.java) (Reto 002, línea 13)

```java
boolean algunMuerto = false;
```

¿Qué observas en este código?

