# Examen Parcial - edgarraposo-glitch

**Usuario GitHub:** edgarraposo-glitch
**Fecha:** 4 de noviembre de 2025
**Retos tenidos en cuenta:** Reto 003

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

Archivo: `edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/fc37f36790acb17b30da59944d74627149443ed5/entregas/raposoEdgar/edificio.java) (Reto 003)

```java
class edificio {
    public static void main(String[] args) {
        // ...
    }
}
```

¿Qué observas en este código?

Respuestas: Que el archivo se de nomina edificio.java lo que indica que contiene la definicion de una clase publica llamada edficio conforme ala combencion del lenguaje java (el nombre del archivo deve de coinncidir con el nombre de la clase) 
La instrucción class edificio define una unidad estructural dentro del programa orientado a objetos.

class: palabra reservada que indica que se está definiendo una clase.

edificio: identificador de la clase, que representa un tipo de objeto o entidad lógica  


---

## Pregunta 2

Archivo: `edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/fc37f36790acb17b30da59944d74627149443ed5/entregas/raposoEdgar/edificio.java) (Reto 003)

```java
while (dia <= DIAS) {
    int consumoDia = 0;
    // ...
    int hora = 0;
    while (hora < HORAS) {
        // ...
        hora++;
    }
}
```

¿Qué observas en este código?

Respuesta: El código implementa una estructura de control iterativa anidada que simula un ciclo temporal día–hora.
El bucle externo recorre los días y el interno las horas de cada día.
consumoDia se reinicia al inicio de cada ciclo diario.
---

## Pregunta 3

Archivo: `edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/fc37f36790acb17b30da59944d74627149443ed5/entregas/raposoEdgar/edificio.java) (Reto 003)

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
Respuestas: El código implementa una estructura condicional jerárquica (if–else if–else) que controla el estado visual de una celda en función de variables booleanas y numéricas del sistema.

Se evalúan eventos en orden de prioridad como son 
Impacto de rayo → celda = [X]
Mantenimiento activo → celda = [#]
Persiana abierta y luz encendida → celda = [*] (incrementa consumo)
Persiana abierta sin luz → celda = [º]
Estado neutro → celda = [ ]


 es decir que es un bloque de control de flujo determinista que actualiza la interfaz visual según las condiciones operativas del entorno simulado.
---

## Pregunta 4

Archivo: `edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/fc37f36790acb17b30da59944d74627149443ed5/entregas/raposoEdgar/edificio.java) (Reto 003)

```java
System.out.println("Dia " + dia + " - " + hora + ":00  Consumo hora: " + consumoDia);
```

¿Qué observas en este código?
Respuestas: El código ejecuta una operación de salida  que muestra en consola el estado temporal del sistema, combinando texto y variables

Funcionalmente, reporta el día, la hora y el consumo energético del sistema en ese instante.
Es una instrucción de monitoreo y trazabilidad, sin errores sintácticos, usada para auditar o depurar el comportamiento del programa.
---

## Pregunta 5

Archivo: `edificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/fc37f36790acb17b30da59944d74627149443ed5/entregas/raposoEdgar/edificio.java) (Reto 003)

```java
System.out.println("Media semanal: " + (consumoTotalSemana / 7));
```

¿Qué observas en este código?

---

## Pregunta 6

Archivo: `Edificio.java` — [PRs del alumno](https://github.com/mmasias/25-26-PRG1/pulls?q=is%3Apr+author%3Aedgarraposo-glitch+is%3Aall) (Reto 003, líneas 5-6)

```java
int PERSIANA_ABIERTA = 0.7;
int LUZ_ENCENDIDA = 0.6;
```

¿Qué observas en este código?

---

## Pregunta 7

Archivo: `Edificio.java` — [PRs del alumno](https://github.com/mmasias/25-26-PRG1/pulls?q=is%3Apr+author%3Aedgarraposo-glitch+is%3Aall) (Reto 003, línea 17)

```java
for (int planta = 1; planta <= 6; planta++) {
```

¿Qué observas en este código?

---

## Pregunta 8

Archivo: `Edificio.java` — [PRs del alumno](https://github.com/mmasias/25-26-PRG1/pulls?q=is%3Apr+author%3Aedgarraposo-glitch+is%3Aall) (Reto 003, línea 21)

```java
System.out.println(!abierta ? VENTANA_CERRADA : encendida ? VENTANA_ABIERTA_CON_LUZ : VENTANA_ABIERTA_SIN_LUZ);
```

¿Qué observas en este código?

Respuesta: este es el resultado que imprime el codigo
La ventana está cerrada (abierta = false)	VENTANA_CERRADA
La ventana está abierta y la luz está encendida	VENTANA_ABIERTA_CON_LUZ
La ventana está abierta y la luz está apagada
---

## Pregunta 9

Archivo: `Edificio.java` — [PRs del alumno](https://github.com/mmasias/25-26-PRG1/pulls?q=is%3Apr+author%3Aedgarraposo-glitch+is%3Aall) (Reto 003, línea 2)

```java
class Edificio {
```

¿Qué observas en este código?


