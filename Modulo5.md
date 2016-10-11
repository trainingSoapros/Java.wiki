###Temas

* Declarar, instanciar e inicializar objectos
* Trabajar con referencias a objetos
* Uso de String class
* Uso de Java API documentation
* Uso de StringBuilder class

![](https://snag.gy/xtB90o.jpg)

Ejemplo:

```java
public class Shirt {
  public int shirtID = 0; // Default ID for the shirt
  public String description ="-description required-"; // default
  // The color codes are R=Red, B=Blue, G=Green, U=Unset
  public char colorCode = 'U';
  public double price = 0.0; // Default price all items

  // This method displays the details for an item
  public void display() {
    System.out.println("Item ID: " + shirtID);
    System.out.println("Item description:" +description);
    System.out.println("Color Code: " + colorCode);
    System.out.println("Item price: " + price);
  } // end of display method
} // end of class
```

###Instanciacion de un Objeto

![](https://snag.gy/IorbSU.jpg)

Hay tres pasos para obtener una referencia de objeto:

1. Declarar la referencia.
2. instancia del objeto.
3. Asignar el objeto de la referencia.

Tenga en cuenta que, como se indica en la diapositiva, la forma en que el operador de asignación (= un símbolo) trabaja requiere que la referencia y el objeto de nueva creación deben estar en el mismo objeto.

(Las declaraciones se terminaron con el símbolo de punto y coma y no son las mismas que las líneas. El final de una línea no significa nada para el compilador de Java; sólo ayuda a que el código sea más legible.)

:memo: 
>El operador de asignación para la asignación de objetos a las referencias es exactamente la misma que la
>operador de asignación para asignar valores simples. No se debe confundir con el símbolo == (igualdad).
>Usted aprenderá más adelante lo que el símbolo de la igualdad se utiliza en Java.

```java
Shirt myShirt;
myShirt =new Shirt();
```

En la primer linea tenemos la declaracion de una referencia a un objeto, en este caso al objeto Shrit

En la segunda linea tenemos la creacion de una instancia del objeto Shirt; Luego en la misma linea, tenemos la asignacion del objeto a la referencia(variable) myShirt.

Declarar e inicializar una variable de referencia es muy similar a declarar e inicializar una variable primitiva.

La diferencia principal es que es necesario crear una instancia de objeto (de una clase) de la referencia variable que apunta a antes de poder inicializar la instancia de objeto.

Declarar, instanciar e inicializar una variable de referencia de objeto:

1. Declarar una referencia al objeto especificando su identificador y el tipo de objeto que el puntos de referencia a (la clase del objeto).
2. Crear la instancia del objeto mediante el uso de la nueva palabra clave.
3. Inicializar la variable de referencia de objeto asignando el objeto a la referencia de objeto variable.

![](https://i.imgsafe.org/8f73979.jpg)

Supongamos que igualamos las variables  ***myShirt=yourShirt***

![](https://i.imgsafe.org/fd031a3.jpg)


###Uso de la Clase String

El tipo de Dato String en java es especial por dos cosas

* Se puede instanciar sin la palabra new
* Un objeto de tipo String es *inmutable*, es decir no se puede cambiar
 + En realidad cuando usamos el operador de concatenación *+* lo que java hace por nosotros es crear un nuevo objeto cuyo valor es la union de los dos mensajes.

```java
String theirNames;
String name1 = "Fred"
theirNames = name1 + " and " +"Anne Smith";
```

¿Cuantos objetos de tipo String se acaban de crear con las sentencias anteriores?

:eyes:  Por ello no es buena practica usar el operador "+" muchas veces, si es asi hay otras alternativas como veremos mas adelante

###Metodos Utiles de lso Objetos String


```java
String greet = " HOW ".trim();
String lc = greet + "DY".toLowerCase();
//Or
String lc = (greet + "DY").toLowerCase();
```

##Uso de la documentación Java API

Java documentación de la API consiste en un conjunto de páginas web;

* Las listas de todas las clases en la API
  - Las descripciones de lo que hace la clase
  - Lista de los constructores, métodos y campos para la clase
* hipervínculos para mostrar las interconexiones entre clases y para facilitar las operaciones de búsqueda
* Disponible en la página web de Oracle: http://download.oracle.com/javase/7/docs/api/index.html

###StringBuilder

StringBuilder mutable ofrece una alternativa a la cadena.

* ¿Es una clase normal, utilizar el *new* para crear una instancia.
* Tiene amplio conjunto de métodos para añadir, insertar, eliminar
* Muchos métodos devuelven referencia al objeto actual; (Aqui esta la diferencia de costo de instancias)
* Se pueden crear con una capacidad inicial que mejor se adapte a la necesitad
* Sin enmbargo String sigue siendo necesaria porque:
  - Puede ser más seguro utilizar un objeto inmutable
  - Una clase en la API puede requerir una cadena
  - Tiene muchos más métodos no disponibles en StringBuilder

![](https://snag.gy/d5bynG.jpg)

###VS

![](https://snag.gy/kyhPVA.jpg)

