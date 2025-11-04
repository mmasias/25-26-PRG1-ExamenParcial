# Examen Parcial - MarcosBoli

**Usuario GitHub:** MarcosBoli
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

Archivo: `UnEdificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/4d7909c8c0fd87d1f339f1f8445afe00b92ce200/entregas/bolivarMarcos/UnEdificio.java) (Reto 003)

```java
for (int hora = 0; hora <= 24; hora++) {
    // ...
    System.out.println("Dia "+dia+", Hora: "+hora+":00h");
}
```

¿Qué observas en este código?

En este fragmento de código observo que dentro de una estructura de control repetitiva, en este caso el bucle for, se está imprimiendo un String que incluye el dia actual y la hora actual. Al estar dentro del bucle for, el cual suma una unidad a la variable "hora" cada vez que se rinicia el bucle hasta llegar a las 24, hace que el día no cambie y se imprima siempre el mismo día, hasta que la variable hora pase de las 24, lo cual hace que, fuera del for que se observa, al haber otro for que suma unidades a la variable "dia", hace que se vuelva a imprimir hasta pasarse de 24. 

Como fallo, observo que al inicializar la variable hora en 0 y que termine en 24, hace que el día tenga 25 horas, en vez de 24, quitando asi lógica del programa.

Como propuesta de mejora al inicializar la variable en el for, la inicializaría con un 1, haciendo asi que vada de 1, que represertaría la 1 A.M, hasta las 24, que representaría las 00:00 de la noche.
```java
for (int hora = 1; hora <= 24; hora++) {
    // ...
    System.out.println("Dia "+dia+", Hora: "+hora+":00h");
}
```


---

## Pregunta 2

Archivo: `UnEdificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/4d7909c8c0fd87d1f339f1f8445afe00b92ce200/entregas/bolivarMarcos/UnEdificio.java) (Reto 003)

```java
for (int columna = 1; columna <= 7; columna++) {
    for (int fila = 1; fila <= 7; fila++) {
        if (fila == 4) {
            System.out.print(ASCENSOR);
        } else {
            System.out.print(LADRILLOS + ( ... ) + LADRILLOS);
            if(abierta && encendida){
                numeroEncendidas++;
                totalGastodia++;
            }
        }
    }
    System.out.println();
}
```

¿Qué observas en este código?

---

## Pregunta 3

Archivo: `UnEdificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/4d7909c8c0fd87d1f339f1f8445afe00b92ce200/entregas/bolivarMarcos/UnEdificio.java) (Reto 003)

```java
final double PROBABILIDAD_LUZ_ENCENDIDA = 0.5;
// ...
if(abierta && encendida){
    numeroEncendidas++;
}
```

¿Qué observas en este código?

---

## Pregunta 4

Archivo: `UnEdificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/4d7909c8c0fd87d1f339f1f8445afe00b92ce200/entregas/bolivarMarcos/UnEdificio.java) (Reto 003)

```java
final String LADRILLOS = ":";
// ...
System.out.print(LADRILLOS + (!abierta ? VENTANA_CERRADA : encendida ? LUZ_ENCENDIDA : LUZ_APAGADA) + LADRILLOS);
```

¿Qué observas en este código?

Observo que le doy un valor a la variable final "LADRILLOS" para luego implementarlo en el Sout, haciendo que se forme un separador.

El error que observo es un sobrante de texto, al hacer que los "LADRILLOS" sean una variable entera por si mismos.

Como propuesta de mejora propondría que al inicializar las variables VENTANA_CERRADA, LUZ_ENCENDIDA y LUZ_APAGADA se agregasen los ladrillos directamente al String de esas variables, ahorrando así lineas y longitud de código.

```java
  final String VENTANA_CERRADA = ":[ ]:";
        final String LUZ_APAGADA = ":[º]:";
        final String LUZ_ENCENDIDA = ":[*]:";
// ...
System.out.print(!abierta ? VENTANA_CERRADA : encendida ? LUZ_ENCENDIDA : LUZ_APAGADA);
```

---

## Pregunta 5

Archivo: `UnEdificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/4d7909c8c0fd87d1f339f1f8445afe00b92ce200/entregas/bolivarMarcos/UnEdificio.java) (Reto 003)

```java
System.out.println("El gasto total fue de: "+totalGastodia);
```

¿Qué observas en este código?

Lo que observo es que la variable totalGastodia se muestra al finalizar el día, ya que es una suma de el gasto de luz por hora que hay en las 24 horas del día, el cual se muestra justo antes de reiniciar el bucle que cambia los dias, haciendo que cada día se muestre una única vez al dia.

El mayor error que puedo observar es que la variable está mal nombrada al tener un fallo en una de las mayúsculas, llamandose totalGastodia en vez de totalGastoDia, que estaría correcto.

Mi propuesta de cambio es nombrar bien a la variable:

```java
System.out.println("El gasto total fue de: "+totalGastoDia);
```

---

## Pregunta 6

Archivo: `CalculadoraDeCambio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/4033432df806ebdcadd8d4d92da57704b50bbf5e/entregas/bolivarMarcos/reto001/CalculadoraDeCambio.java) (Reto 001)

```java
int costo;
costo = (int)(Math.random() * 100) + 1;
System.out.println("El total a pagar es: "+ costo);

Scanner Pago = new Scanner(System.in);
    System.out.println("Ingrese Con cuanto va a pagar: ");
int ingreso = Pago.nextInt();
```

¿Qué observas en este código?

---

## Pregunta 7

Archivo: `CalculadoraTiempo.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/4033432df806ebdcadd8d4d92da57704b50bbf5e/entregas/bolivarMarcos/reto001/CalculadoraTiempo.java) (Reto 001)

```java
minutos = segundos / SEGUNDOS_POR_MINUTO;
horas = minutos / MINUTOS_POR_HORA;
dias = horas / HORAS_POR_DIA;

minutos = minutos >= MINUTOS_POR_HORA ? minutos % MINUTOS_POR_HORA : minutos;
horas = horas >= HORAS_POR_DIA ? horas % HORAS_POR_DIA : horas;
segundos = segundos >= SEGUNDOS_POR_MINUTO ? segundos % SEGUNDOS_POR_MINUTO : segundos;
```

¿Qué observas en este código?

---

## Pregunta 8

Archivo: `reto002.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/3adeba9cfb925185ab8953a36aeffb18ae9aa58c/entregas/bolivarMarcos/reto002/reto002.java) (Reto 002)

```java
if (numeroArmaEscogida == 5 && pocion) {
    turnoBloqueado = true;
    turnoActual = turno;
    pocion = false;
}
if (turno == turnoActual + 3) {
    turnoBloqueado = false;
    vidaHeroe = MAX_VIDA_HEROE;
    System.out.println("La vida del heroe se regeneró por completo!!");
}
```

¿Qué observas en este código?

En este código puedo observar dos estructuras de control alernativas tipo if las cuales están basadas en la elección del usuario al intruducir el arma del héroe número 5, la poción. Lo que hace el primer if es que si el usuario escoge el arma 5 (poción) y el boolean pocion está en true (Ya que la poción solo se desbloquea pasados algunos turnos), el boolean turnoBloqueado se cambie a true, haciendo que el Heroe no pueda usar ningun turno. Al igualar turnoActual con turno hago que la variable turnoActual se posicione en un número exacto, después cambio el valor de el boolean pocion a false para que no aparezca la opción de escoger otra vez la pocion. En cuanto al segundo if, este hace que cuando turnoActual (el cual tiene el valor del turno en el que se activó la pocion) más tres (haciendo referencia a los turnos que tiene bloqueado el heroe) y turno son iguales, que el turnoBloqueado se cambie a falso, ya que ya han pasado los 3 turnos de pausa y que la vida del heroe se ponga al máximo, gracias al efecto de la poción. Despues se imprime una línea de texto que te indica que el heroe se ha recuperado.

Como error en el código puedo observar que la variable poción nunca vuelve a ser verdadera, lo que hace que ek heroe nunca puieda volver a tomarse la poción.

Como sugerencia de mejora propongo añadir la variable final "TURNOS_PAUSADO" y sustituirlo por el 3, además de volver a poner el valor true a la poción.

```java
final int TURNOS_PAUSADO=3;

//...

if (numeroArmaEscogida == 5 && pocion) {
    turnoBloqueado = true;
    turnoActual = turno;
    pocion = false;
}
if (turno == turnoActual + TURNOS_PAUSADO) {
    turnoBloqueado = false;
    vidaHeroe = MAX_VIDA_HEROE;
    pocion = true;
    System.out.println("La vida del heroe se regeneró por completo!!");
}
```


---

## Pregunta 9

Archivo: `UnEdificio.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/4d7909c8c0fd87d1f339f1f8445afe00b92ce200/entregas/bolivarMarcos/UnEdificio.java) (Reto 003)

```java
for (int fila = 1; fila <= 7; fila++) {
    abierta = Math.random() < PROBABILIDAD_PERSIANA_ABIERTA;
    encendida = Math.random() < PROBABILIDAD_LUZ_ENCENDIDA;
    if (fila == 4) {
        System.out.print(ASCENSOR);
    } else {
        System.out.print(
                LADRILLOS + (!abierta ? VENTANA_CERRADA : encendida ? LUZ_ENCENDIDA : LUZ_APAGADA)
                        + LADRILLOS);
        if(abierta && encendida){
            numeroEncendidas++;
            totalGastodia++;
        }
    }
}
```

¿Qué observas en este código?

---

## Pregunta 10

Archivo: `CalculadoraDePrecioFinal.java` — [Ver archivo](https://github.com/mmasias/25-26-PRG1/blob/4033432df806ebdcadd8d4d92da57704b50bbf5e/entregas/bolivarMarcos/reto001/CalculadoraDePrecioFinal.java) (Reto 001)

```java
PrecioUnitarioBase = (int) (Math.random() * 10000 + 100);

System.out.println("El precio unitario base del producto es de "+ PrecioUnitarioBase + " cts.");
Scanner imput = new Scanner(System.in);
    System.out.print("¿Que cantidad de artículos va a comprar?: ");
    cantidad = imput.nextInt();
```

¿Qué observas en este código?

En este código puedo observar que la variable PrecioUnitarioBase se inicializa con un math random el cual es convertido en un entero que va desde el 100 hasta el 10100, después el programa te imprime el precio base en céntimos y te pregunta que que cantidad de productos quieres comprar, luego asigana la respuesta del usuario a la variable cantidad.

Como fallo en este código puedo ver que el math random está dando valores entre 100 y 10099 (ya que el int trunca siempre los decimales), cuando en un principio debería ser hasta 10000. También puedo observar que la variable PrecioUnoitarioBase no está en la case correcta.

Mi propuesta de mejora, lo primero cambiar de PrecioUnitarioBase a precioUnitarioBase, haciendo que esté escrito en camelCase. Lo segundo es poner bien el Math.random, haciendo que dé los números correctos (Math.random()*(máximo-mínimo+1)*mínimo; :
```java
precioUnitarioBase = (int) (Math.random() *(10000-100+1)*100;

System.out.println("El precio unitario base del producto es de "+ precioUnitarioBase + " cts.");
Scanner imput = new Scanner(System.in);
    System.out.print("¿Que cantidad de artículos va a comprar?: ");
    cantidad = imput.nextInt();
```



