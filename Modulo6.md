###Topics

* Use relational and conditional operators
* Create if and if/else constructs
* Chain an if/else statement
* Use a switch statement

![](https://snag.gy/gsviWH.jpg)

![](https://snag.gy/m4sKDv.jpg)

![](https://snag.gy/CpiuMR.jpg)

![](https://snag.gy/KQCEwv.jpg)

###Switch

![](https://snag.gy/XYneBE.jpg)

Otra palabra clave utilizada en la toma de decisiones es la palabra clave del *switch*. La construcción switch ayuda a evitar código confuso ya que simplifica la organización de las diversas ramas de código que se puede ejecutar.

El ejemplo de la clase IfElseDate podría reescribirse mediante el uso de una construcción de un *switch*. La sintaxis para el constructor del *switch* se muestra en la diapositiva, donde:

* La palabra clave  *switch* indica una sentencia switch
* La *variable* es la variable cuyo valor desea probar. La variable puede ser solamente de **tipo char, byte, short, o int.**
* El caso de palabras clave indica un valor que se está probando. La combinación de la caja palabra clave y un literal_value se conoce como una etiqueta de la caja.


El uso switch Sintaxis:
```
switch (variable) {
  literal_value case:
     <Code_block>
   [break;]
  another_literal_value case:
     <Code_block>
   [break;]
  [default:]
     <Code_block>
}
```

*  *literal_value* es cualquier valor válido que una variable puede contener. Puede tener un caso etiqueta para cada valor que desea probar. Los valores literales no pueden ser las variables, expresiones, loops, o llamadas a métodos. Los valores literales pueden ser constantes (variables finales, como MAX_NUMBER definido en otro lugar), literales (como 'A' o 10), o ambos.

* El [break;] es una palabra clave opcional que hace que el flujo de código para inmediatamente salir de la sentencia switch. Sin una sentencia break, todas las declaraciones code_block después de la declaración aceptada caso se ejecuta (hasta que una sentencia break o el final de la construcción switch se alcanza).


##Topics

* Overview of arrays
* Declaring, instantiating, and initializing arrays
* Accessing command-line arguments
* Working with two-dimensional arrays
* Working with ArrayList

_____________

### Introducción a los Arrays

*  Un Arrays es un objeto contenedor que contiene un grupo de valores de un solo tipo.
*  El tipo de los valores de la matriz puede ser una primitiva o un tipo de objeto.
*  Se establece la longitud de una matriz cuando la matriz es creado.
*  Después de la creación, la longitud de una matriz es fija.
*  Cada elemento de una matriz se llama un elemento.
*  Cada elemento se accede por un índice numérico.
*  El índice del primer elemento es 0 (cero).

![](https://snag.gy/fbNzSI.jpg)

![](https://snag.gy/MazGk9.jpg)

![](https://snag.gy/20pb6C.jpg)

![](https://snag.gy/dZ9LlU.jpg)

![](https://snag.gy/KblsOv.jpg)

________________
![](https://snag.gy/301FRs.jpg)

* Cuando se pasa strings por línea de comandos. Para utilizar estas cadenas, se acceder a ellos atravez de la variable args y opcionalmente convertir su tipo a uno adecuado (porque args es un array de String).

* La clase ArgsTest se muestra en la imagen extrae dos argumentos de cadena transferidos en el comando línea y los muestra.

* Para agregar parámetros en la línea de comandos, debe salir de uno o más espacios después de la clase nombre (en este caso, ArgsTest) y uno o más espacios entre cada parámetro añaden.

![](https://snag.gy/pAaYLx.jpg)


###La clase ArrayList

Los Arrays no son la única manera de almacenar listas de datos relacionados:

* ArrayList es uno de un número de clases de lista.
* Dispone de un conjunto de métodos útiles para la gestión de sus elementos:
  - Add (), get (), remove (), indexOf () y muchos otros
* No es necesario especificar un tamaño cuando se instancia un ArrayList:
  - A medida que agrega más elementos, el ArrayList crecerá a medida necesario.
  - Puede especificar una capacidad inicial, pero no es obligatorio hacerlo.
* Es capaz de almacenar sólo los objetos, no primitivos.

