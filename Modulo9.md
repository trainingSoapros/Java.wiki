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

