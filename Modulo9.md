#Excepciones

### Temas

* Manejo de errores: una visión general
* Propagación de Excepciones
* Atrapar y lanzar excepciones
* Múltiples Excepciones y errores

![](https://snag.gy/AOaPNd.jpg)

### ¿Cómo se producen excepciones?

La mayoría de los lenguajes de programación modernos soportan un mecanismo de manejo de excepciones. Es una característica importante y esencial. Java es un poco estricta e impone la regla de control de excepciones explícita a casi todas las situaciones.

Excepción de Java es particularmente útil en la creación de un sistema robusto y fallos tolerar. Las API proporcionan un amplio soporte para hacer frente a los problemas mas ocurrir y terminar con gracia. Terminaba correctamente, es exactamente lo que el manejo de excepciones se pretende hacer. El artículo es un intento de entender los conceptos clave de la gestión de excepciones en Java.

La ejecución del programa normal:

1. Método de llamada llama al método empleado.
2. Método de Trabajador funciona.
3. Método Trabajador completa el trabajo y luego la ejecución devuelve al llamante método.


Cuando se produce una excepción, esta secuencia cambia:
* excepción es lanzada y, o bien:
   - Un objeto especial de excepción se pasa a un método especial similar bloque catch en el método actual
      o
   - La ejecución vuelve al método de llamada


### Tipos de Excepciones

Las Tres Clases Herederas de Throwable:

![](http://www.mentoringit.com.mx/uploads/tutorial/50/fd5b8b9f8adeac1d7a8761c627cd3462.png)

* Error
  - Normalmente error externo irrecuperable
  - No checado
* Excepción en tiempo de ejecución (RuntimeException)
  - Típicamente Errores de programación
  - No checado
* Excepción
  - Error recuperable
  - Checked (debe ser cachado o Lanzarlo)



### Error

![](https://snag.gy/QLAK71.jpg)

**OutOfMemoryError** es un error. Throwables de tipo de Error se utilizan normalmente para las condiciones excepcionales que son externos a la aplicación, y que la aplicación por lo general no pueden anticipar o recuperarse.

El ejemplo mostrado aquí tiene un bucle infinito que añade continuamente un elemento a un ArrayList, garantizando que la JVM se quedará sin memoria. El error se lanza la pila de llamadas, y ya que no está sujeta a ninguna parte, que se muestra en la consola como se muestra a continuación.

Lista cuenta ahora con 240 millones de elementos!
Lista cuenta ahora con 250 millones de elementos!

```java
Excepción en el hilo java.lang.OutOfMemoryError "principal": espacio de almacenamiento dinámico de Java
en java.util.Arrays.copyOf (Arrays.java:2760)
en java.util.Arrays.copyOf (Arrays.java:2734)
en java.util.ArrayList.ensureCapacity (ArrayList.java:167)
en java.util.ArrayList.add (ArrayList.java:351)
en TestErrors.main (TestErrors.java:22)
```

### Unchecked

Ocurren debido a errores en la codificación del programa (bugs, acceso a métodos privados, pasar parámetros incorrectos a un método).



### Checked

Ocurren debido a factores externos que no se pueden prevenir en nuestro programa (problemas de conexión de red, errores en BD, ingreso de información errónea).

Las excepciones en java se pueden manejar de tal forma que la ejecución del programa no termine de forma inesperada. Para dicho tratamiento existen los bloques de código try-catch.

Diagrama de un programa que puede lanzar una excepción.

![](http://www.mentoringit.com.mx/uploads/tutorial/50/0b7e7fb39b809fbb4228c6bdba2b6960.png)

A continuación mostramos el código que representa al diagrama de flujo anterior.

Programa sin manejar la excepción.

![](http://www.mentoringit.com.mx/uploads/tutorial/50/998ef31c9d85b55df56d4736a4843bb6.png)

Si ejecutamos el programa anterior, la consola mostrará un mensaje difícil de entender por el usuario final, como se muestra en la Fig. 4.

 Excepción sin tratar enviada a la consola por la JVM.


![](http://www.mentoringit.com.mx/uploads/tutorial/50/106d231b362b43f70588d12f25098292.png)

Programa con el manejo de la excepción. Las excepciones en Java se tratan con el uso de bloques try-catch, la clase madre de todas las excepciones es Exception del paquete java.lang.

![](http://www.mentoringit.com.mx/uploads/tutorial/50/375f5f5f0227f2d06bb4c9cc3c490b24.png)

Si tratamos la excepción podemos mostrar al usuario final un mensaje más amigable.

![](http://www.mentoringit.com.mx/uploads/tutorial/50/9f9511feddc001c8255c7df8e4491abf.png)


### Mejores prácticas

* Detectar la excepción lanzada real, no la excepción o superclase throwable.
* Examine la excepción de averiguar el problema exacto por lo puede recuperar limpiamente.
* No es necesario para coger todas las excepciones.
   - Un error de programación no deben recibir manejado. Debe ser fijo.
   - Pregúntese: "¿Esta Excepción representan el comportamiento que quiero que el programa se recupere?"

###Resumen de los tipos de excepción

Un Throwable es un tipo especial de objeto Java:

* Sólo un tipo de objeto se utiliza como argumento en una cláusula catch
* Sólo un tipo de objeto que puede ser "arrojado" al método de llamada
* Tiene Throwable dos subclases:
  - Error 
     - Se emite automáticamente al método de llamada si se crea
  - Excepción
     - Debe ser lanzado explícitamente al método de llamada
O
     - Atrapados usando un bloque intento de captura
     - Tiene una RuntimeException subclase que se lanza de forma automática para el método de llamada

Las excepciones nos permiten tratar de forma adecuada los comportamientos inesperados que nuestro programa pueda presentar en tiempo de ejecución.  Siempre que tratemos una excepción se debe enviar a log o a consola el detalle de la excepción. 



### Clasificación excepción de Java

La organización de la clase de excepción de Java es bastante simple. Vamos a entender intuitivamente; generalmente nos enfrentamos a dos tipos de problemas, tales como errores o excepciones. O bien podemos tratar con ellos y llegar a un punto de compromiso o completamente caso omiso de ellos y sacarlos, sin preocuparse de las consecuencias. Como resultado, para mantenerse al día tanto las posibilidades, todas las clases de error y de excepción derivan de la clase **Throwable**. Eso significa que las clases que se designan (subclases de la clase Throwable) por Throwable son elegibles sólo para ser arrojados por la máquina virtual de Java (JVM) o podemos hacerlo de forma explícita mediante la instrucción tiro.

Los problemas que se tiran a ser capturados (manipulados) en realidad están atrapados por la cláusula catch. La cláusula catch afirma que sólo la subclase de la clase Throwable puede ser un candidato de su tipo de argumento. Como resultado, la clase Throwable es la superclase de todos los errores y excepciones juntos.

Debido a que estamos interesados ​​en la rama de la excepción todas las clases de excepciones son subclase de Excepción. Al codificar, si no estamos seguros del tipo de excepción de manejar, siempre podemos utilizar el tipo de referencia de Excepción en la cláusula catch.


![exceptions](http://www.developer.com/imagesvr_ce/3611/Except.jpg)



# Topics

* Packages
* JARs and deployment
* Two-tier and three-tier architecture
* The Duke's Choice application
* Application modifications and enhancements

### Packages

Las clases se agrupan en paquetes para facilitar la administracion del sistema
Hay muchas maneras a las clases de grupo en paquetes significativos. No hay manera correcta o incorrecta;

pero una técnica común es el de las clases de grupo en un paquete por similitud semántica.

Por ejemplo, el software de Duke elección podría contener un conjunto de clases de Ropa (como la camisa, pantalones, Tienda de campaña, las superclases Ropa y camping, etc.), un conjunto de objetos que utilizan estos objetos de elemento para organizar una compra, y un conjunto de utilidades. 

Todos estos paquetes están contenidos en el paquete de nivel superior llamado Duke.

![](https://snag.gy/jHDbmn.jpg) 

Los paquetes son al final del dia una estructura de carpetas en el filesystem

![](https://snag.gy/PYA8Vo.jpg) 

En general, para desplegar una aplicación Java, se colocan los archivos necesarios en un archivo JAR. Esto simplifica en gran medida de ejecutar la aplicación en otra máquina.

Un archivo JAR es muy parecido a un archivo zip (o un archivo tar en UNIX) y contiene toda la estructura de directorios para las clases compiladas además de un archivo **MANIFEST.MF** adicional en el directorio **META-INF**. 

:eyes:

Este archivo MANIFEST.MF le dice al tiempo de ejecución de Java, que archivo contiene el método main().

Se puede crear un archivo JAR utilizando una herramienta de línea de comandos llamada **jar**, pero la mayoría de entornos de desarrollo hacen la creación más fácil.

### Configuracion de la clase main en NetBeans

Antes de crear el archivo JAR, tiene que indicar qué archivo contiene el método main (). Esto posteriormente se escribe en el archivo MANIFEST.MF.

![](https://snag.gy/lUuvkT.jpg) 

### Construccion de JARs

Crear el archivo JAR haciendo clic derecho en el proyecto y haciendo clic en "clean and build" Para un pequeño proyecto como DukesChoice, esto llevará segundos.

* ***Clean*** elimina cualquier construye anterior.
* ***Build*** crea un nuevo archivo JAR.

También puede ejecutar "limpio" y "Construir" por separado.

![](https://snag.gy/lCZE5N.jpg) 


Por defecto, el archivo JAR se coloca en el directorio dist (este directorio se elimina en el proceso de limpieza y recreado durante la construcción). 

Usando la pestaña de  "archivos" de NetBeans, se puede ver el interior del archivo JAR y asegúrese de que todas las clases correctas se han añadido.


![](https://snag.gy/ofaBjL.jpg) 

### Arquitectura cliente / servidor 

Implica dos o más ordenadores compartir tareas:

* Cada equipo realiza es lógica apropiada para su diseño y la función indicada.
* cliente front-end se comunica con la base de datos back-end.
* Las solicitudes de cliente a partir de los datos de back-end.
* El servidor devuelve los resultados adecuados.
* Las manijas del cliente y las pantallas de datos

Un importante castigo en el rendimiento se paga en dos niveles cliente / servidor. El software de cliente termina más grande y más compleja, porque la mayor parte de la lógica se maneja allí. El uso de la lógica del lado del servidor se limita a operaciones de bases de datos. El cliente que aquí se conoce como un cliente pesado.

Los clientes pesados tienden a producir tráfico de red para el acceso frecuente base de datos remota. Esto funciona bien para las topologías de red basado basadas en intranet y la red de área local (LAN), pero produce una gran huella en el escritorio en términos de requisitos de disco y de memoria.

Además, los servidores de bases no todos los servicios de back son los mismos en términos de la lógica del servidor que se ofrecen, y todos ellos tienen su propia API establece que los programadores deben utilizar para optimizar el rendimiento y la escala.

### Arquitectura de tres capas

Los tres componentes o niveles de un entorno cliente / servidor de tres niveles son:

* Presentación
* Lógica de negocio o la funcionalidad 
* Datos

Están separados de modo que el software para cualquiera de los niveles se puede sustituir por una aplicación diferente sin afectar a los otros niveles.

Por ejemplo, si desea reemplazar una pantalla orientado a caracteres (o pantallas) con una interfaz gráfica de usuario (la capa de presentación), que iba a escribir la interfaz gráfica de usuario mediante una API o interfaz establecido para acceder a los mismos programas de funcionalidad en las pantallas orientados a caracteres.

La lógica de negocio ofrece una funcionalidad en términos de definir todas las reglas de negocio a través del cual los datos pueden ser manipulados. Los cambios en las políticas comerciales pueden afectar a esta capa sin tener ningún impacto en las bases de datos reales.

El tercer nivel, o nivel de datos, incluye los sistemas existentes, aplicaciones y datos que han sido encapsulados para tomar ventaja de esta arquitectura con el esfuerzo de programación de transición mínimo


## La Aplicacion de Duke

![](https://snag.gy/1dYOLR.jpg) 

Es posible añadir un nuevo artículo para venta:


* Extendiendo de la clase Clothing o Camping o incluso  creando una nueva categoría (por ejemplo, libros)

* Adicionar  nuevas características únicas para un elmento

* La adición de nuevos elementos al almacén de datos

![https://snag.gy/SDPqZ6.jpg](https://snag.gy/SDPqZ6.jpg) 

```java
public class Suit extends Clothing implements Returnable{
	public String doReturn() {
		// In the current implementation Returnable provides
		// a marker that the item can be returned and also returns
		// a String with conditions for returning the item
		return "Suit returns must be within 3 days";
   	}
}
```

