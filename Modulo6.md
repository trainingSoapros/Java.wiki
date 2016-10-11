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

