#Topics

* Encapsulation
* Constructors

##Objectives

* Crear un constructor
* Uso modificadores de acceso
* Describir el propósito de encapsulación
* Implementar encapsulado en una clase

![](https://snag.gy/zb9ehr.jpg)

Tipicamente en desarrollo la encapsulacion se realiza en el modelo por medio de POJO's y mediante interfaces encapsulamos la logica de negocio de nuestro sistema/proyecto.

## Modificadores de acceso

|   | La misma clase  | Otra clase del mismo paquete  | Subclase de otro paquete  |  Otra clase de otro paquete |
|---|---|---|---|---|
|public|  x | x  |x   | x  |
|protected| x  |  x |   x|   |
|default|  x |  x |   |   |
|private|  x |   |   |   |

## Constructores

Los constructores son métodos con estructura similar al de la clase:

* Tienen el mismo nombre que la clase.
* Se utilizan generalmente para inicializar los campos en un objeto.
* Pueden ser sobrecargados.

## Sintaxis

![](https://snag.gy/ENYbRc.jpg)

Ejemplo:

```java
public class Shirt {
   public int shirtID = 0; // Default ID for the shirt
   public String description = "-description required-"; // default
   // The color codes are R=Red, B=Blue, G=Green, U=Unset
   private char colorCode = 'U';
   public double price = 0.0; // Default price all items
   // This constructor takes one argument

   public Shirt(char colorCode ) {
      setColorCode(colorCode);
   }
}
```


### Inicializar el Objeto por medio del constructor

```java
public class ShirtTest {
      public static void main (String args[]) {
              Shirt theShirt = new Shirt('G');
              theShirt.display();
      }
}
```

### Toda Clase tiene su *Default Constructor* 👀

```java
public class Shirt {
... < declarations for field omitted > ...
    // Default constructor
    public Shirt() {
      // You could add some default processing here
    }

    // This constructor takes one argument
    public Shirt(char colorCode ) {
        setColorCode(colorCode);
    }

    public Shirt(char colorCode, double price) {
      this(colorCode);
      setPrice(price);
    }
}
```

El código en la diapositiva muestra tres constructores sobrecargados:
* Un constructor predeterminado sin parámetros
* Un constructor con un parámetro (un char)
* Un constructor de dos parámetros (un char y un doble)

Este tercer constructor establece tanto en el campo ColorCode y el campo de precio. Nótese, sin embargo,
que la sintaxis donde se establece el campo ColorCode es uno que no ha visto todavía. Podría ser
bastante posible establecer ColorCode con una simple llamada a setColorCode () al igual que el anterior
constructor hace, pero hay otra opción, como se muestra aquí.

Imagínese que el segundo constructor tiene una gran cantidad de código bastante complejo asociado a la configuración la ColorCode. Si ese fuera el caso, se debe también no desea duplicar el código en el
tercer constructor y por lo que sería encadenar los constructores llamando al segundo constructor en
la primera línea del tercer constructor, utilizando la siguiente sintaxis:
este (argumento);

***this*** es una palabra clave especial que es una referencia a el objeto actual.


## Resumen

La encapsulación protege los datos:

* Al hacer todos los campos privados
   - Utilizar métodos get y set.
   - En los métodos setter, utilizar código para comprobar que los valores son válidos.
* La autorización otorgada a la interfaz de programación
   - Tipo de datos del campo es irrelevante para el método de la persona que llama.
   - Clase se puede cambiar siempre y cuando la interfaz sigue siendo igual.
* Al fomentar el buen diseño orientado a objetos
## Temas

* Descripción de la herencia
* Trabajar con superclases y subclases
* Polimorfismo básicas y sobreescritura de métodos
* Interfaces
* El Objeto ***object***

### Concepto de Herencia

La idea de la herencia es permitir la creación de  nuevas clases basadas en clases existentes.

Cuando heredamos de una clase existente, re-usamos  (o heredamos) métodos y campos, y agregamos nuevos campos y métodos para cumplir con la situación nueva.

Cada vez que encontremos la relación "es-un" entre dos clases (semanticamente hablando) estamos ante la presencia de herencia.

La clase ya existente es llamada superclass, o clase base, o clase padre.

La clase nueva es llamada subclase, clase derivada, o clase hija.

A través de la herencia podemos agregar nuevos campos, y podemos agregar o sobre escribir métodos (override). Sobre escribir un método es redefinirlo en la case heredada.

## Jerarquía de Herencia

El ejemplo que nos presenta el material de oracle nos muestra el siguiente modelo


![](https://snag.gy/mQNbcy.jpg)

Analizandolo vemos que el objeto camisa, pantalo y calcetas tiene metodos que se pueden compartir

![](https://snag.gy/IolikV.jpg)

De tal forma que si abstraemos o factorizamos esos elementos comunes en una clase generica llamada *Clothing* nuestro modelo quedaria asi

![](https://snag.gy/mpRqS3.jpg)

Ahora programaticamente esto nos lleva a trabajar con variables (referencias a objertos) que puedan moverse atravez de esta jerarquia establecida de Clases

No olvidemos que el concepto de objeto es una instancia de clase que por tanto existe dinamicamente en un sistema

Nuestro labor como desarroladores es cuidar el principio de buen diseño de software

***Soporte de creacion Dinamica de objetos*** :pray:


## Herencia en Java

### Polimorfismo

En Java una variable X puede usarse para referirse a cualquier objeto de cualquier subclase de la clase X.

Esta es una forma de polimorfismo por que se puede referirse.

### Subclase

La siguiente es la Sintaxis para declarar una subclase

![](https://snag.gy/htGLi1.jpg)

Palabras clave, extends, super y this

![](https://snag.gy/Ak7GqV.jpg)

La palabra reservada extends no permite indicarle al compilador de la jvm que la clase herdara de Clothing

Es importante saber que en JAVA la herencia es simple, es decir solo se puede extender de una sola clase, no confudir con implementar interfaces pues ahi si es posible en JAVA implementar n Interfaces.


### Clases Abstractas (abstract classes)

A veces una super clase tiene sentido como un objeto, y a veces no tiene sentido.

En nuestro caso de estudio, Duke's Choice
modelamos camisas, calcetines y pantalones, pero no tiene ningun sentido crear un elemento individual denomina "Clothing".

Además, en la aplicacion, la ropa superclase puede declarar algunos métodos que pueden ser necesarios en cada subclase (y por lo tanto pueden estar en la superclase), pero en realidad no puede ser implementado en el superclase.

![](https://snag.gy/qsGkOS.jpg)



Es muy importante tener en cuenta el mejor uso de la herencia


* Comprobar la adecuación con el "es una" frase.
  - La frase "una camisa es una prenda de vestir" expresa una válida enlace de la herencia.
  - La frase "un sombrero es un calcetín" expresa un inválido enlace de la herencia.


### Sobreescritura de los métodos de la superclase

Los métodos que existen en la superclase pueden ser:

  * No se ha aplicado en la subclase
    - El método declarado en la superclase se utilizará en tiempo de ejecución.

  * Se implementó en la subclase
     - El método declarado en la subclase se utiliza en tiempo de ejecución.


Las subclases pueden implementar métodos que ya cuentan con implementaciones en la superclase. En esto Caso de las implementaciones del método en la subclase se dice que anula la implementación del método de la superclase.

### Tipos de referencia superclase

Hasta ahora ha visto la clase utilizada como el tipo de referencia para el objeto creado

  * Para utilizar la clase camisa como el tipo de referencia para la camiseta
  objeto: Shirt
```JAVA
   Shirt myShirt = new ();
```
  * Pero también se puede utilizar la superclase como la referencia:

```java
Clothing clothingItem1 = new Shirt();
Clothing clothingItem2 = new Trousers();
```

### Ligado Dinámico

Es importante entender qué método es aplicado al invocar uno a un objeto que se puede referir a instancias de distinta clase.

Tenemos en el ejemplo

![](https://snag.gy/hlpIVm.jpg)

Al momento de la compilación el compilador intenta resolver el método que corresponde según su nombre y parámetro.  

Si la superclase y la clase base tiene definido el mismo método ¿Cuál se llama?. Si el método en la clase declarada para la variable no es privado, static, o final, se invocará en forma dinámica.

Esto es, se invocará el método definido según el objeto referenciado por el nombre y no según la declaración del nombre.  Por ello, si una clase derivada redefine el mismo método, éste será invocado.


### Casting

Cómo podemos acceder a los métodos definido en una clase derivada pero no en la base? Se debe hacer un cambio de tipo forzado.

![](https://snag.gy/QkqHxN.jpg)

Por ejemplo:

  ```java
      Clothing t= new Trousers(..);
  ```

Usando t  no podemos acceder a los métodos sólo presentes en Trousers.

  Si queremos hacerlo, usamos:

  ```java
      Trousers m = (Trousers) e;
  ```


![](https://snag.gy/jCE0Yw.jpg)


Ahora sí podemos invocar todos los métodos de Manager sobre m.  ¿Cómo sabemos que se aloja una instancia de Manager? Lo podemos preguntar con el operador instanceof.

  ```java
      if (e instance of Clothing) {
         m = (Clothing) e;
      .....
      }
  ```

### Interfaces

Teniendo una evolucion del sistema podriamos encontrar el siguiente escenario

![](https://snag.gy/rH7WVM.jpg)

Si la tienda de Duke comenzar a vender el gadgets de camping modelaria con el mismo principio una superclase completamente diferente llamada
_Outdoors_, con su propio conjunto de subclases, Tent(tienda), Estufa portatil, estufa fuel (por ejemplo  getWeight () como un método de  Outdoors).

En este escenario, puede haber algunas clases de cada jerarquía que tienen algo en común.

Por ejemplo, el elemento de Shirt de tipo Clothing  no se puede ser devoltas a las tiendas (ya que se hace a mano para cada persona particular); tampoco lo es posible devolver la estufa de combustible en la jerarquía _Outdoors_. Todos los demás elementos si son retornable.

### ¿Cómo puede ser modelado?

Aquí hay algunas cosas a tener en cuenta:

* Una nueva superclase no funcionaria ya que una clase sólo puede extender una superclase, y todos los artículos actualmente se extiende de _Outdoors_  o de _Clothing_.

* Un nuevo campo denominado isRetornable se podria añadir a cada clase, se podría utilizar para determinar si un artículo pueden ser devueltos. Esto  solicionaria el modelo posiblemente, pero entonces no hay ningún tipo de referencia único para pasar a un método que inicia o procesa una devolución.(quiza si forzamos a que el constructor siempre "forzar" la inicializacion al memento de una nueva instancia de esta bandera y nunca mas programaticamente se cambie... pero eso no es la solucion mas inteligente :confused:)

* Un tipo especial de llamado a una interfaz que puede ser implementado por cualquier clase. Este tipo de interfaz a continuación, se puede utilizar para pasar una referencia de cualquier clase que lo implementa.

![](https://snag.gy/FxsGUr.jpg)

### La Implementacion

![](https://snag.gy/A6h7D5.jpg)

El código de este ejemplo se muestra la interfaz _Returnable_ (retornable) y la clase Shirt.

Solo se muestran los métodos constructor y el doReturn().

En esta implementación, retornable proporciona un marcador para indicar que el artículo se puede volver, y se asegura de que el desarrollador de la camisa debe implementar el método doReturn().

El método doReturn() devuelve una cadena que describe las condiciones para la devolución del artículo.

![](https://snag.gy/Ky34HR.jpg)

Algunos de los mejores ejemplos de la herencia y la utilidad de la interfaz y los tipos abstractos se pueden encontrar en la API de Java.

Por ejemplo, la clase ArrayList se extiende clase AbstractList, que a su vez se extiende AbstractCollection.

AbstractCollection implementa la interfaz de List, lo que significa que ArrayList también implementa la interfaz de lista.

Para utilizar el ArrayList como una lista, utilice la interfaz de List como el tipo de referencia.

## El Objeto object

Todas las clases tienen en la parte superior de su jerarquía de la clase Object.

Es tan importante para el funcionamiento de Java que todas las clases que no se extienden explícitamente otra clase de objetos se extienden de forma automática.

Así que todas las clases de objetos tienen en la raíz de su jerarquía. Esto significa que todas las clases tienen acceso a los métodos de objeto. Al ser la raíz de la jerarquía de objetos, el objeto no tiene muchos métodos únicos muy básicas que todos los objetos deben tener.

Un método interesante es el método toString (). El método Object toString()  proporciona información muy básica sobre el objeto; en general, las clases se reemplace el método toString () para proporcionar una salida más útil.

El System.out.println() utiliza el método toString() en un objeto que se le pasa a la salida de una representación de cadena.


Todos los objetos tienen un método toString () porque existe en la clase Object.

Pero el metodo toString() puede devolver resultados muy diferentes en función de si o no que el método
haya sido sobreEscrito.

En el ejemplo de la diapositiva, toString () es llamado (a través del Método println ()  de System.out) en cuatro objetos:

* Un objeto del objeto: Este llama al método toString () de la clase base. Devuelve el
nombre de la clase (java.lang.Object), un símbolo @, y un hash del objeto (una única
número asociado con el objeto.

* Un objeto StringBuilder: Este llama al método toString () en el objeto StringBuilder.
StringBuilder reemplaza el método toString () que hereda de Object para devolver una
Cadena objeto del conjunto de caracteres que está representando.

* Un objeto de tipo En primer lugar, una clase de prueba: En primer lugar es una clase con ningún código, por lo que el toString ()
método llamado es el que se hereda de la clase Object.

* Un objeto de tipo II, una prueba de clase: Segundo es una clase con un método llamado
toString (), por lo que este método reemplazado será la que se llama.

Hay un caso para la re-aplicación del método getDescription() utilizado por la clases Shirt
para sustituido en su lugar un método toString ().



Programación Genérica (Generic Programming)

Se le llama al hecho que podamos crear código válido para cualquier tipo de dato específico. Por ejemplo en alguna clase podríamos incorporar:


```java
static int find (Object [ ] a , Object key){
    int i;
    for (i=0; i < a.length; i++)
       if (a[i].equals(key) return i;   // encontrado
    return -1;        // no exitoso
}
```
