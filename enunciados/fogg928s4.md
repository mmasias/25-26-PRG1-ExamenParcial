# Examen Parcial - fogg928s4

**Usuario GitHub:** fogg928s4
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

Archivo: `EdificioEnLaSemana.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/ec637ba447a91c88c6b9ef4161a464cbc2d26250/entregas/melgaresjose/src/retoBase/EdificioEnLaSemana.java) (Reto 003)

```java
for(int i = 1; i < DIAS_EN_SEMANA*HORAS_EN_DIA; i++) {
    // ...
    numeroDia = (int) (i / HORAS_EN_DIA) + 1;
    numeroHora = (i % HORAS_EN_DIA);
}
```

¿Qué observas en este código?

### Respuesta
Se puede observar una iteración ciclo que itera desde 1 hasta una cantidad la cual no queda muy clara. Se debería de establecer el límite de iteraciones como una constante propia para hacer el código más legible. Una propuesta de reemplazo es la siguiente:
```java
final int HORAS_EN_UNA_SEMANA =  DIAS_EN_SEMANA*HORAS_EN_DIA;
```
También debería de establecerse mejor el significado de la variable `i`, que aunque pueda entenderse como un contador, al ser usado en una operación para el calculo de `numeroDia` y `numeroHora` debería tener un nombre más descriptivo como `contadorHoras`. Una alternativa es la siguiente:

```java
final int HORAS_EN_UNA_SEMANA =  DIAS_EN_SEMANA*HORAS_EN_DIA;
for (int contadorHoras = 1; i < HORAS_EN_UNA_SEMANA; contadorHoras++) {
    numeroDia = (int) (contadorHoras / HORAS_EN_DIA) + 1;
    numeroHora = (contadorHoras % HORAS_EN_DIA);
}
```

---

## Pregunta 2

Archivo: `EdificioEnLaSemana.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/ec637ba447a91c88c6b9ef4161a464cbc2d26250/entregas/melgaresjose/src/retoBase/EdificioEnLaSemana.java) (Reto 003)

```java
final int PLANTAS_HABITACIONES = 7;
final int HABITACIONES_POR_PLANTA = 6;
// ...
for(int planta = PLANTAS_HABITACIONES; planta>= 1; planta-- ){
    for(int habitacion = 1; habitacion <= HABITACIONES_POR_PLANTA; habitacion++) {
        // ...
    }
}
```

¿Qué observas en este código?
### Respuesta 
En el fragmento de código se ven dos iteradores `for` anidados para dibujar un edificio. Sin embargo, llama la atención como se itera en direcciones opuestas, siendo uno de los ciclos en dirección de mayor a menor, y otro de menor a mayor. Es recomendable mantener consistencia al escribir ciclos y sus iteradores.  Una sugerencia de corrección es la siguiente:

```java
final int PLANTAS_CON_HABITACIONES = 7;
final int HABITACIONES_POR_PLANTA = 6;
// ...
for(int planta = 1; planta <= PLANTAS_CON_HABITACIONES; planta++ ){
    for(int habitacion = 1; habitacion <= HABITACIONES_POR_PLANTA; habitacion++) {
        // ...
    }
}
```

Agregado a la correción de los iteradores, también se corrigió el nombre de la constante `PLANTAS_HABITACIONES` por `PISOS_CON_HABITACIONES`, lo cual le da un mejor contexto al significado de la constante.

---

## Pregunta 3

Archivo: `EdificioEnLaSemana.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/ec637ba447a91c88c6b9ef4161a464cbc2d26250/entregas/melgaresjose/src/retoBase/EdificioEnLaSemana.java) (Reto 003)

```java
if(!estaAbierta) {
    System.out.print(PERSIANA_CERRADA);
}
else {
    System.out.print(luzEstaEncendida ? LUZ_ENCENDIDA : LUZ_APAGADA);
}
```

¿Qué observas en este código?

---

## Pregunta 4

Archivo: `EdificioEnLaSemana.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/ec637ba447a91c88c6b9ef4161a464cbc2d26250/entregas/melgaresjose/src/retoBase/EdificioEnLaSemana.java) (Reto 003)

```java
System.out.print(habitacion == 3 ? COLUMNA_CENTRAL: "");
```

¿Qué observas en este código?

---

## Pregunta 5

Archivo: `EdificioEnLaSemana.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/ec637ba447a91c88c6b9ef4161a464cbc2d26250/entregas/melgaresjose/src/retoBase/EdificioEnLaSemana.java) (Reto 003)

```java
System.out.println("Dia: " + numeroDia + " hora: " + numeroHora+ ":00");
```

¿Qué observas en este código?

---

## Pregunta 6

Archivo: `EdificioEnLaSemana.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/ec637ba447a91c88c6b9ef4161a464cbc2d26250/entregas/melgaresjose/src/retoBase/EdificioEnLaSemana.java) (Reto 003)

```java
boolean estaAbierta = false;
boolean luzEstaEncendida = false;
int numeroDia;
int numeroHora;
for(int i = 1; i < DIAS_EN_SEMANA*HORAS_EN_DIA; i++) {
```

¿Qué observas en este código?

---

## Pregunta 7

Archivo: `PeleaVampiro.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/6b16a7fd804f205cf872e900eab65b5beca9e057/entregas/melgaresjose/src/parte1/PeleaVampiro.java) (Reto 002)

```java
hayMuerto = vampiroHP * guerreroHP <= 0;
```

¿Qué observas en este código?

---

## Pregunta 8

Archivo: `PeleaExtendida.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/6b16a7fd804f205cf872e900eab65b5beca9e057/entregas/melgaresjose/src/extendido/PeleaExtendida.java) (Reto 002)

```java
System.out.println(dadoVampiro ? " y ha hecho al guerrero": "... pero fallo");
```

¿Qué observas en este código?

### Respuesta
En el código se intenta utilizar un operador terniario dentro de la función `System.out.println()` para determinar que mensaje mostrarle al usuario. Sin embargo, estas practicas pueden ser confusas para otros colaboradores, sumado a esto, el uso de la variable `dadoVampiro` no es muy clara, ni tampoco su significado. Los mensajes determinados por el operador ternario tampoco dan clarididad al uso de la sentencia mostrada. Una alternativa al código anterior sería:

```java
boolean vampiroHaGolpeado = /*...*/;
if(vampiroHaGolpeado) {
    System.out.println("El vampiro ha hecho daño al guerrero!");
}
else {
    System.out.println("El vampiro ha fallado su ataque!");
}
```

---

## Pregunta 9

Archivo: `MaquinaDeCambio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/613a8a347054482b6335ab8cee0797a4f096fb30/entregas/melgaresJose/src/MaquinaDeCambio/MaquinaDeCambio.java) (Reto 001)

```java
int cambio = eurosAPagar - eurosRecibidos;
cambio = cambio * (cambio < 0 ? -1 : 1);
```


¿Qué observas en este código?
### Respuesta
En el fragmento anterior de código parece que el programador intenta hacer una validación de datos para evitar valores negativos en la variable cambio. Si bien la validación es efectiva, resulta una práctica confusa al utilizar una gran variedad de operadores dentro de una sola expresión. Parece que pretende utilizar la mayor cantidad de operadores posibles dentro de una misma línea. Una solución más elegante y legible sería la siguiente:
```java
int cambio = eurosAPagar - eurosRecibidos;
if(cambio < 0) {
    camnio = cambio * -1;
}
```

Si bien ocupa más líneas de código, es mucho más legible para colaboradores. Aunque cabe destacar que la validación no era un punto de importancia para la tarea de este código, pues se asumían valores de entrada correctos por parte del usuario.

---

## Pregunta 10

Archivo: `PeleaConDefensa.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/6b16a7fd804f205cf872e900eab65b5beca9e057/entregas/melgaresjose/src/adicional1/PeleaConDefensa.java) (Reto 002)

```java
danoBase = seDefiendeGuerrero ? (DANO_TORTURA-5) : DANO_TORTURA;
```

¿Qué observas en este código?

### Respuesta
El fragmento de código parece ser una calculadora del daño que recibe una entidad o personaje de un videojuego. Sin embargo, parece intentar hacer muchas cosas a la vez, dejando a cualquier colaborador confundido al no hacer uso de las buenas prácticas. Una solución más elegante, sintetizando el código sería la siguiente:
```java
final int DANO_ABSORBIDO_POR_DEFENSA = 5;
if(guerreroSeDefiende) {
    danoAtaqueVampiro = DANO_TORTURA - DANO_ABSORBIDO_POR_DEFENSA;
}
else {
    danoAtaqueVampiro = DANO_TORTURA;
}
```
Esta propuesta, además de cambiar los nombres de las variables para hacerlas más legibles, divide el código en varias sentencias para mejorar su legibilidad, modularidad, y uso. No solo eso, se le da un significado al 5 que aparece en el código: el daño que absorbe el geuerero cuando se defiende.