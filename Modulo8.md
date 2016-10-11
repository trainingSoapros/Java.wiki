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
