# Examen Parcial - Gabriel19-87

**Usuario GitHub:** Gabriel19-87
**Fecha:** 4 de noviembre de 2025
**Retos tenidos en cuenta:** Ejercicios, Reto 003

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

Archivo: `reto3.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3963b051c54e062cf2dc24c54d46a17c1302bd1d/entregas/herreraGabriel/reto3.java) (Reto 003)

```java
piso += persianasAbiertas[planta][habitacion] ? LUZ_ENCENDIDA
        : (lucesEncendidas[planta][habitacion] ? LUZ_ENCENDIDA : LUZ_APAGADA);
```

¿Qué observas en este código?

*Respuesta:* Se usa un operador ternario dentro de otro operador ternario, lo que reduce la legibilidad del código. No es un error sintáctico, el código compila y funciona, pero, sí es un problema de legibilidad, contrario a lo que se viera si fuera un código limpio. El operador ternario complica la comprensión del código. Para entender mejor es reescribir el bloque usando estructuras de control explícitas `if`, y no usar el operador ternario. 

```java
if (persianasAbiertas[planta][habitacion]) {
    piso += LUZ_ENCENDIDA;
} else if (lucesEncendidas[planta][habitacion]) {
    piso += LUZ_ENCENDIDA;
} else {
    piso += LUZ_APAGADA;
}
```
Este codigo es mas legible a simple vista, más facil de entender y mantener. 

---

## Pregunta 2

Archivo: `reto3.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3963b051c54e062cf2dc24c54d46a17c1302bd1d/entregas/herreraGabriel/reto3.java) (Reto 003)

```java
for (int planta = NUMERO_DE_PLANTAS - 1; planta >= 0; planta--) {
    String piso = "";
    for (int habitacion = 0; habitacion < NUMERO_DE_HABITACIONES; habitacion++) {
        // ...
        if (habitacion < NUMERO_DE_HABITACIONES - 1) {
            piso += "::";
        }
    }
    System.out.println(piso + " - Planta " + (planta + 1));
}
```

¿Qué observas en este código?

*Respuesta:* Se están concatenando cadenas dentro de un bucle usando `+=.` No es un error sintáctico, el código compila y funciona, pero no es eficiente. En Java, estas cadenas `(String)` son inmutables, por lo que cada vez que se concatena se crea una nueva cadena en memoria. Esto puede afectar el rendimiento cuando el bucle se repite muchas veces, que es el caso aca por el:
```java
for (int planta = NUMERO_DE_PLANTAS - 1; planta >= 0; planta--) {
```

Se tendría que evitar concatenar `::` al final usando una condición diferente:

```java
for (int habitacion = 0; habitacion < NUMERO_DE_HABITACIONES; habitacion++) {
    piso += "X"; 
    if (habitacion != NUMERO_DE_HABITACIONES - 1) {
        piso += "::";
    }
}
System.out.println(piso + " - Planta " + (planta + 1));
```
"X" representando el ejemplo de símbolo o valor 

Esto haria mantener el código simple y comprensible sin muchos líos.
---

## Pregunta 3

Archivo: `AdivinaNumero.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3963b051c54e062cf2dc24c54d46a17c1302bd1d/entregas/herreraGabriel/ejercicios/AdivinaNumero.java) (Ejercicios)

```java
int numeroSecreto = random.nextInt(NUMERO_MAXIMO) + NUMERO_MINIMO;
// ...
if (numeroUsuario < NUMERO_MINIMO || numeroUsuario > NUMERO_MAXIMO) {
    // ...
}
```

¿Qué observas en este código?

*Respuesta:* El rango del número generado puede no coincidir con el rango que se valida después. Si es un error, pero más un pequeño error lógico. `random.nextInt(NUMERO_MAXIMO)` genera números entre 0 y NUMERO_MAXIMO - 1. Con NUMERO_MAXIMO = 100
Al sumarle NUMERO_MINIMO, el rango cambia, y puede no coincidir con el que se espera en la condición del if.

Para que el número secreto esté entre NUMERO_MINIMO y NUMERO_MAXIMO (ambos incluidos), debería ser: 
```java
int numeroSecreto = random.nextInt(NUMERO_MAXIMO - NUMERO_MINIMO + 1) + NUMERO_MINIMO;
```

Con este nuevo codigo tiene más coherencia entre el número generado y las validaciones posteriores.

---

## Pregunta 4

Archivo: `PozoCaracol.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3963b051c54e062cf2dc24c54d46a17c1302bd1d/entregas/herreraGabriel/ejercicios/PozoCaracol.java) (Ejercicios)

```java
for (int i = 0; i <= 20; i++) {
    if (i > 20 - metrosAgua) {
        System.out.println("  []~~~~~~~~~~~~~~[] _ __ " + i);
    } else {
        System.out.println("  []:. :. :. :. :.[] _ __ " + i);
    }
}
```

¿Qué observas en este código?

---

## Pregunta 5

Archivo: `ClasificacionConductor.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3963b051c54e062cf2dc24c54d46a17c1302bd1d/entregas/herreraGabriel/ejercicios/ClasificacionConductor.java) (Ejercicios)

```java
System.out.println("¿Tiene licencia de conducir? (true/false):");
boolean tieneLicencia = sc.nextBoolean();
// ...
// (lógica de clasificación y mensajes)
```

¿Qué observas en este código?

*Respuesta:* Se está leyendo un valor booleano directamente con `nextBoolean()`. No es un error sintáctico, el código compila y funciona, pero no es eficiente. No sería recomendable para interacción con el usuario. El programa espera que la persona escriba exactamente true o false, lo que puede ser poco intuitivo para el usuario. Si el usuario escribe algo diferente (por ejemplo “sí” o “no”), el programa fallará porque nextBoolean() solo entiende true o false. 

Para hacerlo más entendible se tendría que especificar para aclarar bien al usuario qué debe escribir.

```java
System.out.println("¿Tiene licencia de conducir? Escriba true o false:");
boolean tieneLicencia = sc.nextBoolean();
```

El usuario entiende mejor qué tiene que escribir.
---

## Pregunta 6

Archivo: `PiedraPapelTijera.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3963b051c54e062cf2dc24c54d46a17c1302bd1d/entregas/herreraGabriel/ejercicios/PiedraPapelTijera.java) (Ejercicios)

```java
public static String determinarGanador(String jugadaUsuario, String jugadaPrograma) {
    String resultado = "";

    if (jugadaUsuario.equals(jugadaPrograma)) {
        resultado = "empate";
    } else if (jugadaUsuario.equals("piedra")) {
```

¿Qué observas en este código?

---

## Pregunta 7

Archivo: `AdivinaNumero.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3963b051c54e062cf2dc24c54d46a17c1302bd1d/entregas/herreraGabriel/ejercicios/AdivinaNumero.java) (Ejercicios)

```java
System.out.println("¡¡¡FELICIDADES!!! 🎉");
```

¿Qué observas en este código?

*Respuesta:* Se imprime un mensaje de felicitación con signos de exclamación y un emoji. No es un error sintáctico, el código compila y funciona, pero no es eficiente. El código es totalmente válido y sirve para mostrar un mensaje al usuario cuando acierta o completa el programa.
Lo único sería que algunos entornos de consola pueden no mostrar correctamente el emoji o los signos especiales. Para que fuera compatibilidad en cualquier consola, se podría usar solo texto:
```java
System.out.println("¡FELICIDADES!");
```

O incluso para hacerlo más expresivo:
```java
System.out.println("Felicidades, has acertado el número");
```

El mensaje es muy claro y se verá correctamente en cualquier entorno.
---

## Pregunta 8

Archivo: `AdivinaNumero.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3963b051c54e062cf2dc24c54d46a17c1302bd1d/entregas/herreraGabriel/ejercicios/AdivinaNumero.java) (Ejercicios)

```java
System.out.println(" Se acabaron los intentos!");
```

¿Qué observas en este código?

---

## Pregunta 9

Archivo: `ClasificacionConductor.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3963b051c54e062cf2dc24c54d46a17c1302bd1d/entregas/herreraGabriel/ejercicios/ClasificacionConductor.java) (Ejercicios)

```java
System.out.println("Ingrese su edad:");
int edad = sc.nextInt();

System.out.println("¿Tiene licencia de conducir? (true/false):");
boolean tieneLicencia = sc.nextBoolean();

// Variables predefinidas
String puedeConducirTxt = "Puede conducir.";
```

¿Qué observas en este código?


