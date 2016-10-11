##Introducción al Lenguaje Java
##Objetivos

Después de completar esta lección, usted debe ser capaz de:

*  Definir una clase
*  Identificar los componentes de una clase
*  Explicar el término objeto
*  Describir el propósito de una variable
*  Hablar de métodos y describir cómo utilizar un método main
*  Describir los elementos que componen una clase Java, tales como 
  + Declaraciones, 
  + Valores de retorno, 
  + Utilización correcta de los braches {}
  + Utilización correcta de los braces []
*  Identificar las palabras clave y describir su propósito
*  Probar y ejecutar un programa sencillo
*  Describir algunas de las causas comunes de errores de sintaxis
*  Describir el propósito y las características de un depurador IDE


______________

###Definición de conceptos de POO


* Definición de Clase
* Definición de Objeto
* Atributos
* Metodos
* Variable

###Estructura de una clase

Toda progama en JAVA ***( :eyes:  JAVA en mayuscula)*** esta construido por archivos fuente .java en los que se declaran las clases de nuestro aplicativo( ya se a una aplicacion Java SE, Java EE, Java SE JavaFX... etcll) 

La estructura de un archivo .java es la siguiente

* La declaracion de la clase
* Declaracion de los atributos(Opcional)
  + Los atributos pueden ser  inicializados en tiempo de declaracion tambien* Methods (optional)
* Comentarios (optional)

Variables mantienen valores, valores pueden cambiar durante el curso de la aplicación. 

Los atributos son un tipo de variable, **Las variables locales son otro tipo de variable** 

La distincion entre ellas es el alcance (**scope**) de cada una, es decir el ambito donde tiene vida y es posible hacer referencia a ellos. (aqui viene el principio de encapsulacion).


![](https://snag.gy/YIFW3q.jpg)

:eyes: Como puedes notar Las variables también se pueden inicializar en el momento de la declaración.

###Significado de caracteres especiales

![](https://snag.gy/MB5YST.jpg)

*  Braces {} signify a block of code. The curly braces enclose the code for a specific method or the code for an entire class. (These are just some of the uses for curly braces.)
*  Parentheses ( ) are used to indicate input data (also called “arguments”) that can be passed into a method.
*  Semicolons (;) signify the end of a statement.
*  Commas (,) can separate multiple arguments and values.
*  Single quotation marks (' ') define single characters.
*  Double quotation marks (" ") define a string of multiple characters.
*  Double forward slashes (//) indicate a single-line comment.

###Poniendolo todo junto


* ***Sintaxis*** para declarar una clase:
[modificador de acceso] class NombreDeLaClase
* Ejemplo de Clase:

```java
public class Shirt{
   public double price;
   public void setPrice(double priceArg){
     price = priceArg;
   }
}
```

Se debe declarar una clase para cada clase que se diseñó en el dominio del problema. Para cada clase, debe escribir una declaración de la clase. 

La sintaxis para declarar una clase es:
[Modificadores] class_identifier clase
• El [modificadores de acceso] variable determina la accesibilidad que tienen otras clases de esta
clase. 

*Modificadores se presentan en detalle más adelante en este curso.*

El [modificadores] variable es opcional (indicado por los corchetes) y puede ser pública, abstracta o final. Por ahora, utilizar el modificador público.

* La clase de palabras clave le dice al compilador que el bloque de código es una declaración de la clase. Palabras clave son palabras que están reservadas por el lenguaje de programación Java para ciertas construcciones.

* El identificador de clase es el nombre que le dan a la clase. directrices de denominación de clase
son como sigue:
  - Los nombres de clase deben ser sustantivos, en caso mixto, con la primera letra de cada palabra mayúscula (por ejemplo, MiClase).
- Los nombres de clase deben contener palabras completas. Evitar siglas y abreviaturas (a menos la abreviatura está mucho más extendido que el de la forma larga, tales como JVM o UML).


Finalmente y no menos importante lso comentarios


* en una sola liena
public int shirtID = 0; // Default ID for the shirt
public double price = 0.0; // Default price for all shirts
// The color codes are R=Red, B=Blue, G=Green
* Multiples lineas (Traditional):
/*******************************************
* Attribute Variable Declaration Section *
*******************************************/


###Palabras reservadas 

Java define una serie de palabras para la identificación de operaciones, métodos, clases etc con el fin de que el compilador pueda entender los procesos que se están desarrollando... estas palabras no pueden ser usadas por el desarrollador para nombres de métodos, variables, clases entre otras, pues como se mencionó cada una tiene un objetivo dentro del lenguaje ([Su uso aqui](ApendiceB))

![](http://3.bp.blogspot.com/-zXl8JvxjXDk/U1Kb-i-cvlI/AAAAAAAACxQ/91EUaMWb8bg/s1600/palabras+reservadas.jpg)

###El metodo main

Un método especial que la JVM es el main y es aquel metodo que se reconoce como el punto de partida para todos los programas de la tecnología Java que se ejecuta desde una línea de comandos

* Sintaxis:

public static void main (String [] args)

Cualquier programa que desea ejecutar desde una línea de comandos o un símbolo debe tener un método principal.
¿Sabías? Muchas de las clases Java que los ingenieros crean no se ejecutan dentro de un sistema operativo (OS). Recuerde que los applets? Los applets se ejecutan dentro de un navegador web y tienen su propio método de partida única.


La sintaxis del método principal es:
void Main (args String []) public static
El principal método se adhiere a la sintaxis para todos los métodos descritos anteriormente.
Específicamente:
• El método main contiene dos modificadores obligatorios que sea público y estático.
• El método main no devuelve ningún valor, por lo que tiene un tipo de retorno void.
• El método main tiene un identificador de método (nombre) de "main".
• El método main acepta cero o más objetos de tipo String (String args []). Esta sintaxis le permite escribir en los valores en la línea de comandos para ser utilizado por el programa mientras se está ejecutando.

##Ya Podemos empezar... pero....



###Convención de codificación en JAVA

Existe [convenciones de codificación de Java](http://www.oracle.com/technetwork/java/javase/documentation/codeconvtoc-136057.html) que todo programador java debe conocer mínimamente


###Convenciones Clases e Interfaces.

La primer letra debe ser mayúscula Utiliza nomenclatura nombreClase

Para las clases, los nombres deben de ser sustantivos (Sujeto) y van después de la palabra reservada class
Para las interfaces, los nombres deben de ser adjetivos (Califica el sustantivo) y van después de la palabra reservada interface

Ej: 
```java
class Persona{}
...
class  ClasePrincipal{}
...
class  VentanaRegistro{}
...
interface ActionListener{}
...
interface MouseInputListener{}
```

###Convenciones en Paquetes.

Los paquetes deben ser escritos todo en minúscula. 
Van después de la palabra reservada package 
Si se van a usar paquetes dentro de otros paquetes, se unen mediante un punto (.)  y finalizan con ;

Ej:  
```java
package ventanas;
package vo;
package dao; 
package imagenes.iconos;
```
_______________________________________________________________

###Convenciones en Métodos.

En los métodos La primer letra debe ser minúscula Utiliza nomenclatura nombreMetodo
Los nombres deben conformarse por el par verbo + sustantivo
el nombre va después del tipo de método (void, int, double, String)
al finalizar el nombre del método debe indicarse mediante paréntesis con o sin argumentos ()

Ej:  
```java
void miMetodo(){
 ...
}
int sumaEnteros(int a, int b){
 ...
}
Sting mensaje(String saludo){
 ...
}
boolean retornaPermisos(int tipoUsuario){
 ...
}
```

###Convenciones en Variables.

Las variables  La primer letra debe ser minúscula Utiliza nomenclatura nombreVariable
el nombre va después del tipo de dato (int, String, double, boolean) Es recomendable utilizar nombres con un significado explícito, y en lo posible, cortos

Ej:  
```java
int edad;
String nombre;
String direccionResidencia;
boolean resultadoPrueba;
```

###Convenciones en Constantes.

En las constantes todas las letras de cada palabra deben estar en mayúsculas
Se separa cada palabra con un _
se declaran similar a las variables, con la diferencia de que el tipo de dato va después de la palabra reservada final.

Ej:  

```java
final int EDAD;
final String CODIGO_CIUDAD;
final double PI;
```

###Archivo de Codigo Fuente de Java

Estructurar Clases


* La declaración de la clase 
* Declaraciones e inicialización de los atributos de la variable (opcional) 
* Métodos (opcional) 
* Comentarios (opcional) 

![](http://snag.gy/oj4at.jpg)


##Reglas de codificación de un archivo fuente .java que se deben aprender :eyes: 


* Si la clase esta en un paquete particular, la sentencia *package* debe ser la primera línea de "código" (ya que puede tener comentarios antes) en el archivo fuente. 
* Si se declaran de importación (*import*), que deben venir después de la sentencia de package (o al comienzo del archivo si no existe una sentencia de paquete) y debe venir antes de la declaración de la clase. 
* Paquete de declaraciones de importación y se aplicarán a todas las clases en el archivo de origen, si te gusta o no. 
* Un archivo fuente sólo puede tener una sentencia de package, pero puede tener tantas imports como sea necesario. 
* Un código fuente sólo puede tener una clase pública. 
* Un archivo puede tener más de una clase que no es pública; por ejemplo, se puede declarar las clases internas privadas, esto podría ser útil si tiene un POJO que se utiliza exclusivamente en su clase. 
* Si el archivo de fuente contiene una clase pública, el nombre del archivo de fuente debe coincidir (en mi ejemplo anterior, ya que tengo una clase pública denominada MonkeySniffer, el archivo de origen debe ser nombrado MonkeySniffer.java). 
* Si el archivo de fuente no tiene una clase pública, es decir, que sólo cuenta con clases particulares, entonces no hay restricciones de nomenclatura en el archivo de origen.


###Ejemplo
```java
// You can make comments before the package statement if you wish
package com.jameselsey.zoo;
 
/*
    Import statements (if there are any) must come after the package
    and before the class declaration.
 */
import java.util.ArrayList;
import java.util.List;
 
public class MonkeySniffer
{
    public static void main(String[] args)
    {
        List<String> myList = new ArrayList<String>();
        myList.add("Gibbon");
        System.out.println("I smell a " + myList.get(0));
 
        MonkeyInners monkeyInners = new MonkeyInners();
        System.out.println(monkeyInners.inners);
    }
}
 
class MonkeyInners
{
    String inners = "This is an inner!";
}
```
______________________________________________________________




