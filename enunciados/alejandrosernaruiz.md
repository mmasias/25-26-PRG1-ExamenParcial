# Examen Parcial - alejandrosernaruiz

**Usuario GitHub:** alejandrosernaruiz
**Fecha:** 4 de noviembre de 2025
**Retos tenidos en cuenta:** Reto 001, Reto 002, Reto 003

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

Archivo: `reto002.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/6230b7b966f32b52a8202521079a8787abe93d0a/evaluaciones/reto002.java) (Reto 002)

```java
if(aciertaGuerrero){
    hpVampiro= hpVampiro-dañoGuerrero;
    System.out.println("El guerrero acirta y hace "+dañoGuerrero);
} else {
    hpVampiro=hpVampiro;
    System.out.println("El guerrero ha fallado el golpe");
}
```

¿Qué observas en este código?
Lo primero que veo en este fragmento es una errata en el println del acierto del guerrero ya que pen vez de "acierta" pone "acirta", más allá de eso veo que se está haceiendo un condicional en el que si es verdadera el booleano `aciertaGuerrero`(que por cierto usa una de las formas de escribir los nombres que hemos visto) se produce la acción de quitarle a la hpVampiro el valor de dañoGuerrero . Si no es verdadero la variable hpVampiro es igual a como estaba en el anterior bucle(ya que esto se ha producido con un bucle while). Si que es verdad que la parte de hpVampiro=hpVampiro es un poco repetitiva y se podría haber corregido no poniendo nada directamente en el else para que todo permanezca igual, por tanto esa parte tiene codigo de más que puede llevarnos a confusión en un futuro.


## Pregunta 2

Archivo: `reto002.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/6230b7b966f32b52a8202521079a8787abe93d0a/evaluaciones/reto002.java) (Reto 002)

```java
int ronda=1;
while(hpGuerrero>0&&hpVampiro>0){
    System.out.println("--------RONDA "+ronda+"-------");
    // ...
    ronda++;
}
```

¿Qué observas en este código?
Lo primero de todo es que en este código veo un bucle while en el que a partir de una condición se produce una serie de condicionales relacionados con la pregunta anterior. Pero el que se remarca en el fragmento es la parte en la que se escribe la interfaz del comienzo de cada ronda. En la primera linea defino`ronda` como variable y en el bucle cuando digo `ronda++` se refiere a que se va añadiendo un valor( de uno en uno) a `ronda`, de manera que cuando llegues a la cuarta ronda por ejemplo el código imprima el número de bucles que llevamos, es decir, el número de rondas. Solo le pondría dos pegas a este código. La primera es que en la condición del while está todo muy junto en vez de dejar espacios entre operadores y variables. Y la segunda es que en el println que se escribe la interfaz se podría haber creado la interfaz como una variable estática.

---

## Pregunta 3

Archivo: `reto003.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/6230b7b966f32b52a8202521079a8787abe93d0a/evaluaciones/reto003.java) (Reto 003)

```java
for (int piso = PISOS - 1; piso >= 1; piso--) {
    // ...
}
```

¿Qué observas en este código?

---

## Pregunta 4

Archivo: `reto001.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/6230b7b966f32b52a8202521079a8787abe93d0a/evaluaciones/retos/reto001.java) (Reto 001)

```java
Scanner scanner = new Scanner(System.in);
int precioPagar = scanner.nextInt();
Scanner scanner2 = new Scanner(System.in);
int dineroEntregado = scanner2.nextInt();
```

¿Qué observas en este código?

---

## Pregunta 5

Archivo: `reto001.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/6230b7b966f32b52a8202521079a8787abe93d0a/evaluaciones/retos/reto001.java) (Reto 001)

```java
int[] billetes={100,50,20,10,5,2,2};
String[] nombres={"billete(s) de 100", "billete(s) de 50", "billete(s) de 20",
                  "billete(s) de 10", "billete(s) de 5", "moneda(s) de 2", "moneda(s) de 1"};
```

¿Qué observas en este código?
Aquí lo que veo son dos arrays, que se utilizan para almacenar valores o datos. En el caso del primer array se usa int para dar a entender que los valores declarados son números enteros, por otro lado en la segunda se usa String porque se tranta de una cadena de texto. Además después de estos arrays, ambos se meten en un bucle `for` haciendo que a cada valor del primer array se le asigne uno del segundo, para así tener un código mucho mas limpio en vez de estar poniendo constantemente un println que lo único que hace es ocupar lineas de código.


---

## Pregunta 6

Archivo: `reto002.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/6230b7b966f32b52a8202521079a8787abe93d0a/evaluaciones/reto002.java) (Reto 002, líneas 5-7)

```java
int hpGuerrero = 20;
int dañoGuerrero = 2;
int hpVampiro = 10;
```

¿Qué observas en este código?
En este fragmento lo que veo es que se estan declarando tres variables distintas de tipo int, es decir, un número entero. Además son varaiables y no estáticas por el hecho de que en la continuación del código ese valor va a bajar. Se está utilizando, además, una nomenclatura correcta, que personalmente me gusta bastante por su simplicidad, eso sí la primera siempre en minúscula.

---

## Pregunta 7

Archivo: `reto002.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/6230b7b966f32b52a8202521079a8787abe93d0a/evaluaciones/reto002.java) (Reto 002, líneas 23-24)

```java
else{
    hpVampiro=hpVampiro;
```

¿Qué observas en este código?
Lo que veo en este código es  uno de los fallos más grandes que he tenido y que ya he comentado. Es que en else else si el valor de `hpVampiro` se va a mantener igual, no hacía falta poner nada mas que el println diciendo que ha fallado y ya, pues si no hago nada en ese else no se va a producir ningún cambio a la variable`hpVampiro`Además en ese código si no me equevoco, también he puesto lo mismo con `hpGuerrero`. Lo único que consigo con esto es hacer el codigo más complicado de lo que es y puede llevar a confusión.


---

## Pregunta 8

Archivo: `reto003.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/6230b7b966f32b52a8202521079a8787abe93d0a/evaluaciones/reto003.java) (Reto 003, líneas 3-6)

```java
public class reto003{
static final int PISOS = 8;
    static final int HABITACIONES_POR_PISO = 8;
```

¿Qué observas en este código?


