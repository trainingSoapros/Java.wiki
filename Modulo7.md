#Topics

* Crear un ciclo while
* Desarrollar un ciclo for
* Anidar un for y un while 
* Usar un array en un for
* Crear y mostar do/while
* Comparar tipos de ciclos

#Ciclos

Los ciclos son estructuras de código que nos permiten representar situaciones como “mandar a cada cliente un e-mail con las ofertas del mes” o “mientras haya papas en el cajón, tengo que pelarlas”. 

En Java tenemos cuatro estructuras de ciclos, todas con el mismo poder, pero cada una con una expresividad distinta. Tenemos el ciclo for, el while, el do whiley el for each.

###El ciclo for

El ciclo for (para) es una de las estructuras más usadas en los lenguajes  de programación. Consta de cuatro partes: la inicialización, la condición, el paso siguiente y el cuerpo del ciclo. Veamos cómo se ve esto en Java.

```java
  int sum = 0;
  for(int i = 0; i < 4; i++) {
     sum += i;
  }
```


El fragmento de código anterior suma los números 0, 1, 2 y 3 en la variable sum. La primera línea es la declaración e inicialización de la variable sumen 0. Luego tenemos el ciclo fordonde podemos apreciar la inicialización (int i = 0) dónde declaramos otra variable. Esta variable solo puede ser accedida por el código for. Separada por un punto y 
coma tenemos la condición (i < 4), que dice si la variable i es menor a 4. 

Después, también separado por un punto y coma, encontramos el paso siguiente (i++) que en este caso dice “incrementar en 1 la variable i”

![](https://snag.gy/aQWG7x.jpg)

###Sintaxis

```java
for (initialize[,initialize]; boolean_expression; update[,update]) {
   code_block;
}
```

Ejemplo 👀 

```java
for (String i = "|", t = "------";
     i.length() < 7 ;
     i += "|", t = t.substring(1) ) { 
                           System.out.println(i + t);
}
```

Ten en cuenta que para los bucles son muy versátiles; puede inicializar más de una variable en la primera parte,
y modificar más de una variable en la tercera parte de la instrucción for. Además, el tipo no necesita
ser un int.

El código en la diapositiva declara dos cadenas y, como se realiza un bucle, anexa a una cuerda mientras se quita
de la otra cadena. Estos cambios están en la tercera parte de la instrucción for. Esta parte es para actualizaciones y, aunque a menudo se usa para incrementar la cadena, se pueden utilizar para cualquier tipo de actualización
como se muestra aquí. La salida del bucle es:
```
| ------
|| -----
||| ----
|||| ---
||||| -
|||||| -
```

![](https://snag.gy/nPH8RO.jpg)

![](https://snag.gy/Muo7yO.jpg)

###Loops en Arrays

![](https://snag.gy/WzUBFe.jpg)

###Uso de break en un loop

![](https://snag.gy/RiEJUu.jpg)

Hay dos palabras clave útiles que se pueden utilizar cuando se trabaja con bucles: break y continue. 

break te permite romper o salir de un bucle, mientras continue le envía de nuevo al comienzo del bucle.

El ejemplo de la diapositiva muestra el uso de la break. Suponiendo que el código es para averiguar si alguno de las puntuaciones de la matriz están por encima del PassMark, podemos establecer pasamos a la verdadera y saltar fuera de la bucle tan pronto como se encuentre la primera puntuación.

###Uso del continue

```java

int passMark = 15;
int passesReqd = 3;
int[] score = { 4, 6, 2, 8, 12, 34, 9 };
for (int unitScore : score ) {
  if (score[i] < passMark) {
     continue;
  }
  passesReqd--;
  // Other processing
}
System.out.println("Units still reqd " + Math.max(0,passesReqd));
```

Este ejemplo se muestra el uso de continue en un ejemplo similar. En este caso, suponemos que queremos saber si se ha logrado un cierto número de pasadas. Por lo que el enfoque es comprobar primero para ver si la puntuación de la unidad no es suficiente. Si este es el caso, el comando continue va al inicio del bucle de nuevo. Si la puntuación es suficiente, entonces el número de _passesReqd_ se reduce aún más y posiblemente procesamiento se lleva a cabo.

Este ejemplo y el anterior tienen la única finalidad de mostrar cuáles son las funciones de break y contine lo son, y no mostrar las técnicas de programación en particular. Ambos tienen una función similar; se aseguran de que partes del bucle no se procesan de forma innecesaria. A veces esto se puede conseguir también por el diseño de si los bloques, pero en algoritmos complejos que es útil disponer de estas dos opciones.

###Do While

![](https://snag.gy/qnvyFi.jpg)

El do / while  es un bucle iterativo de uno a muchos: La condición es en la parte inferior del bucle y
se entregarán a partir del cuerpo.

Por consiguiente, el cuerpo del bucle se procesa al menos una vez. si tu quieres la declaración o declaraciones en el cuerpo a procesar al menos una vez, utilizar un do / while en lugar de un tiempo o de bucle. La sintaxis para el do / while se muestra en la diapositiva.

Ejemplo

```java
setFloor() {
 // Normally you would pass the desiredFloor as an argument to the
 // setFloor method. However, because you have not learned how to
 // do this yet, desiredFloor is set to a specific number (5)
 // below.
 int desiredFloor = 5;
 do {
    if (currentFloor < desiredFloor) {
      goUp();
    }else if (currentFloor > desiredFloor) {
      goDown();
    }
 }while (currentFloor != desiredFloor);
}
```

###Comparación de construcciones de bucle

* Usamos el bucle while para repetir indefinidamente a través de declaraciones y para realizar las declaraciones cero o más veces.

* Utilizamos el do / while para iterar indefinidamente a través de declaraciones y realizar las declaraciones una o más veces.

* Utilizamos el bucle for a través de declaraciones de un número predefinido de veces de la repetición.
