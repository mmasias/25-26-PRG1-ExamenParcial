# Examen Parcial - javierpaguaga-bit

**Usuario GitHub:** javierpaguaga-bit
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

Archivo: `SimulacionDeHotel.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/924b80e37c0a5708a04d4286b77fa398b36f25f8/entregas/paguagaJavier/reto-003/SimulacionDeHotel.java) (Reto 003)

```java
for(int hora=0;hora<=24;hora++) {
    // ...
    System.out.println("Día " + dia + ", Hora " + hora + ":00h");
}
```

¿Qué observas en este código?

Se declara que la variable "hora" con un valor de 0 y que mientras hora sea menor o igual a 24, añadir 1 al valor de "hora" y ejecutar un bloque de codigo, que incluye imprimir el dia y hora segun el tiempo, con la idea de que el codigo se repitiera 24 veces para cada hora del dia, pero el codigo tiene un error, pues de la forma que esta escrito se repetiria 25 veces, pues no esta considerando que 0:00 y 24:00 se refieren al la misma hora en el reloj, por ello la forma correcto de tenerlo seria:

```java
for(int hora=0;hora<=23;hora++) {
    // ...
    System.out.println("Día " + dia + ", Hora " + hora + ":00h");
}
```

De esta forma, se tendran las 24 horas del dia de forma correcta, repitiendo el bloque de codigo para cada hora del dia.

---

## Pregunta 2

Archivo: `SimulacionDeHotel.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/924b80e37c0a5708a04d4286b77fa398b36f25f8/entregas/paguagaJavier/reto-003/SimulacionDeHotel.java) (Reto 003)

```java
final String VENTANA_ABIERTA_LUZ_APAGADO = ":[o]:";
final double PROBABILIDAD_LUZ_Encendido = 0.6;
```

¿Qué observas en este código?

Se declara un final string que es ":[o]:", y tambien un final double "0.6" que representa una probabilidad de 60%, el cual sera para mirar si la luz esta encendido, con la idea que si la ventana esta abierta, el 40% del tiempo se imprimi ":[o]:", ya que ":[o]:" representa cuando la ventana esta abierta y la luz esta apagado y por ello, cuando la luz no esta encendida pues la probabilidad de que la luz este encendida ha fallado.

---

## Pregunta 3

Archivo: `SimulacionDeHotelExtendido.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/924b80e37c0a5708a04d4286b77fa398b36f25f8/entregas/paguagaJavier/reto-003/SimulacionDeHotelExtendido.java) (Reto 003)

```java
int Comsumo = 0;
// ...
Comsumo = Comsumo + (encendida ? 1 : 0);
```

¿Qué observas en este código?

Se declara la variable Consumo que equivale a 0, y se declara que cuando la variable encendida sea verdadero, se añade 1 al valor de Consumo, representado que cada encendida tiene un consumo de 1, ahora la variable Consumo esta mal escrito pues comienza en mayuscula y no minuscula, tambien se pudiera mejorar el codigo haciendo que la variable "encendida" sea "luzEncendida" y escribiendo en que cantida esta siendo de consumo:

```java
int consumoElectricoEnKJs = 0;
// ...
consumoElectricoEnKJs = consumoElectricoEnKJs + (luzEncendida ? 1 : 0);
```
De esta forma, se tiene mas claro que es el consumo electrico cuando la luz esta encendido y cuanta electricidad nos estamos refiriendo que consume.

---

## Pregunta 4

Archivo: `SimulacionDeHotelExtendido.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/924b80e37c0a5708a04d4286b77fa398b36f25f8/entregas/paguagaJavier/reto-003/SimulacionDeHotelExtendido.java) (Reto 003)

```java
boolean yaPasoMantenimiento = false;
boolean enMantenimiento;
// ...
if (enMantenimiento){
    yaPasoMantenimiento = true;
    enMantenimiento = false;
}
```

¿Qué observas en este código?

---

## Pregunta 5

Archivo: `SimulacionDeHotelExtendido.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/924b80e37c0a5708a04d4286b77fa398b36f25f8/entregas/paguagaJavier/reto-003/SimulacionDeHotelExtendido.java) (Reto 003)

```java
int comsumaSemanal = (D1 + D2 + D3 + D4 + D5 + D6 + D7);
System.out.println("Media de consumo semanal: " + (comsumaSemanal /7));
```

¿Qué observas en este código?

Se declara la variable "consumaSemanal" y que tal variable equivale a la suma de "D1" ,"D2" ,"D3" ,"D4" ,"D5" ,"D6" ,y "D7". Luego se imprime la "Media de consumo semanal" y el valor calculado de la variable "consumaSemanal" dividido por 7, haciendo una media segun los valores de los Dias "D1-D7", con el proposito de encontrar el consumo diario de electricidad segun se consumio en la semana. Ahora se pudiera hacer mejoras del codigo cambiado los "D1-D7" al dia que sean, y cambiar "comsumaSemanal" por "comsumaElectricoSemanalEnKJs".

```java
int comsumaElectricoSemanalEnKJs = (lunes + martes + miercoles + jueves + viernes + sabado + domingo);
System.out.println("El Consumo electrico diario en Kilojoules deberia ser: " + (comsumaScomsumaElectricoSemanalEnKJsemanal /7));
```

---

## Pregunta 6

Archivo: `SimulacionDeHotelExtendido.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/924b80e37c0a5708a04d4286b77fa398b36f25f8/entregas/paguagaJavier/reto-003/SimulacionDeHotelExtendido.java) (Reto 003)

```java
int D1 = 0, D2 = 0, D3 = 0, D4 = 0, D5 = 0, D6 = 0, D7 = 0;
int Comsumo = 0;
```

¿Qué observas en este código?

Se declaran unas variables "D1, D2, D3, D4, D5, D6, D7" todas equivaliendo a 0 y cuales seran un valor para cada dia de la semana y luego se declara la variable "Consumo", la cual esta mal escrita y deberia ser "consumo". 

---

## Pregunta 7

Archivo: `SimulacionDeHotelExtendido.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/924b80e37c0a5708a04d4286b77fa398b36f25f8/entregas/paguagaJavier/reto-003/SimulacionDeHotelExtendido.java) (Reto 003)

```java
switch (dia) {
    case 1 -> D1 = Comsumo;
    case 2 -> D2 = Comsumo;
    case 3 -> D3 = Comsumo;
    case 4 -> D4 = Comsumo;
    case 5 -> D5 = Comsumo;
    case 6 -> D6 = Comsumo;
    case 7 -> D7 = Comsumo;
}
```

¿Qué observas en este código?


