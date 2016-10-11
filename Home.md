##Fundamentals of the Java™ Programming Language

##1.- Presentacion

http://prezi.com/o7vcpzvnd9th/?utm_campaign=share&utm_medium=copy

###Historia

Java es un lenguaje de programación orientado a objetos desarrollado por Sun Microsystems a principio de los años 90´s.

En Diciembre de 1990 Patrick Naughton, ingeniero de Sun Microsystems, reclutó a varios colegas entre ellos James Gosling y Mike Sheridan para trabajar sobre un nuevo proyecto conocido como "El proyecto verde".

Intentaban desarrollar una nueva tecnología para programar la siguiente generación de dispositivos inteligentes, en los que Sun veía un campo nuevo a explorar. Crear un lenguaje de programación fácil de aprender y de usar.
 
En un principio se consideraba C++ como lenguaje a utilizar, pero tanto Gosling como Bill Joy lo encontraron inadecuado. Gosling intentó primero extender y modificar C++ resultando el lenguaje C++ ++ - (++ - porque se añadían y eliminaban características a C++), pero lo abandonó para crear un nuevo lenguaje desde cero al que llamo Oak (roble en inglés, según la versión mas aceptada, por el roble que veía através de la ventana de su despacho).

![](http://dantri.vcmedia.vn/Uploaded/2011/03/29/james-gosling-java-1.jpg)


#Características de Java
## 1 Orientado a objetos 
###Programación Procedural VS POO 
El lenguaje de programación Java es un lenguaje de programación orientado a objetos (POO), uno de los principales objetivos del programador Java es la creación de objetos, piezas de código autónoma, que puede interactuar con otros objetos para resolver un problema. POO se inició con la Simula-67 lenguaje de programación en 1967, y ha dado lugar a lenguajes de programación tales como C ++, en la que el lenguaje de programación Java se basa libremente.

![](https://snag.gy/T0XqQE.jpg)

El diagrama demuestra el enfoque de un programa de procedimiento en la secuencia.



POO difiere de la programación de procedimiento debido a la programación de procedimiento hace hincapié en la secuencia de pasos necesarios para resolver un problema de codificación, mientras que OOP hace hincapié en la creación y la interacción de los objetos.

* **Modularidad:** El código fuente de un objeto puede ser escrito y mantenido de forma independiente del código fuente de otros objetos. Una vez creado, un objeto puede replicarse fácilmente dentro del sistema.
* **Información Oculta:** Al interactuar solamente con métodos de un objeto, los detalles de su interior aplicación permanecen ocultos del mundo exterior.
* **Código reutilizable:** Si ya existe un objeto (tal vez escrito por otro desarrollador de software), puede utilizar ese objeto en el programa. Esto permite a los especialistas para implementar / prueba / depuración, objetos específicos de tareas complejas, que luego se puede confiar para ejecutar en su propio código.
* **Flexibilidad y facilidad en depuración:** Si se encuentra un objeto en particular que sea problemático, bastará con retirarla de su aplicación y conecte un objeto diferente como su reemplazo. Esta es análoga a la solución de problemas mecánicos en el mundo real. Si se rompe un perno, que sustituya el pero no toda la máquina.

El diagrama ilustra el enfoque de un programa orientado a objetos en los objetos y las interacciones de objetos.

![](https://snag.gy/gplBLT.jpg)

##2. Distribuido 

![](https://snag.gy/fX4dkj.jpg)
El lenguaje de programación Java es un lenguaje distribuido debido a que el lenguaje proporciona soporte para las tecnologías de red distribuidos, como invocación de método remoto (RMI), CORBA (CORBA), y Universal Resource Locator (URL).

Además, las capacidades de carga dinámica de clases de Java que fragmentos de código para ser descargados a través de Internet y se ejecutan en un ordenador personal.

:memo: 
Nota: Los términos de **tecnología Java y lenguaje de programación Java** no se refieren a la misma cosa.

La tecnología Java se refiere a una familia de productos de tecnología Java de los cuales el lenguaje de programación es sólo una parte.

##3. Simple

* Se utilizan referencias  en lugar de punteros de memoria.
* Un tipo de datos booleano puede tener un valor de true o falso.
* Gestión de la memoria es automática.

El lenguaje de programación Java es simple porque los diseñadores eliminan algunos de los complejos o construcciones de programación oscuros encuentran en otros lenguajes de programación. como ejemplo, el lenguaje de programación Java no permite a los programadores para manipular directamente punteros a ubicaciones de memoria (una característica compleja de lenguajes de programación C y C++).

En su lugar, el lenguaje de programación Java sólo se permite a los programadores para manipular objetos usando las referencias a objetos. El lenguaje de programación también se usa una función llamada a un recolector de basura para
supervisar y quitar objetos que ya no se hace referencia. Otra característica que hace que el Java lenguaje de programación simple es que un booleano de Java sólo puede tener un valor verdadero o falso, a diferencia algunos otros idiomas, donde booleano está representada por 0 y 1.

##4. Multihilado. 

![](https://snag.gy/nQPU6V.jpg)

##5. Seguro

![](https://snag.gy/zpUwiZ.jpg)

programas de tecnología Java son seguras porque el lenguaje de programación Java, con el entorno en el que se ejecutan los programas de tecnología Java, utiliza medidas de seguridad para proteger los programas de los ataques. Estas medidas incluyen:
• Prohibir programas distribuidos, tales como applets, a partir de la lectura y escritura en un disco duro de un ordenador
• Verificación de que todos los programas de tecnología Java contienen código válido
• El apoyo a las firmas digitales. Tecnología de código Java puede ser "firmado" por una empresa o persona
de una manera que otra persona que recibe el código puede verificar la legitimidad del código.
• Prohibición de la manipulación de la memoria mediante el uso de punteros
La imagen ilustra cómo los programas de tecnología Java están asegurados al no permitir que el código no válido para ejecutar en un ordenador.

##6. Plataforma-independiente

![](https://snag.gy/Oeqm2v.jpg)

Los programas escritos en la mayoría de los idiomas por lo general requieren numerosas modificaciones para funcionar en más de un tipo de cálculo de la plataforma, una combinación de un sistema de CPU y de funcionamiento. Esta dependencia de la plataforma se debe a que la mayoría de los idiomas que se requieren para escribir código específico para la plataforma subyacente. lenguajes de programación como C y C ++ requieren programadores para compilar y enlazar sus programas, lo que resulta en un programa ejecutable único para una plataforma. Un compilador es una aplicación que convierte un programa que se escribe en un código específico de la CPU llamado código máquina. Estos archivos específicos de la plataforma (archivos binarios) se combinan a menudo con otros archivos, como las bibliotecas de código escrito previamente, mediante un enlazador para crear un programa dependiente de la plataforma, llamada un archivo ejecutable, que puede ser ejecutado por un usuario final. A diferencia de C y C ++, el lenguaje de programación Java es independiente plataforma-.
La imagen ilustra cómo un compilador crea un archivo binario.



Utilizar la Plataforma de Java, componentes de la edición estándar SDK

* Entorno de ejecución Java (JRE):  
* Máquina virtual de Java (JVM™) para la plataforma que  usted elija 
* Bibliotecas de  clase Java para la plataforma que usted elija 
* Compilador de Tecnología  Java 
* Documentación de la biblioteca de clases Java (API) (como descarga separada) 
* Utilidades adicionales, tales como utilidades para crear los ficheros de archivo Java (JAR files) y para reparar programas de Tecnología Java 
* Ejemplos de programas de Tecnología Java


### Otros Lenguajes Orientados a Objetos

![](http://www.doc.ic.ac.uk/project/examples/2012/163/g1216315/web/img/oop/compare.jpg)

##Entorno de Desarrollo Integrado (IDE).

Un entorno de desarrollo integrado, es un entorno de programación que ha sido empaquetado como un programa de aplicación, es decir, consiste al menos de un editor de código, un compilador, un depurador y un constructor de interfaz gráfica (GUI).

Los IDE proveen un marco de trabajo amigable para la mayoría de los lenguajes de programación tales como C++, PHP, Python, Java, C#, Delphi, Visual Basic, etc. En algunos lenguajes, un IDE puede funcionar como un sistema en tiempo de ejecución, en donde se permite utilizar el lenguaje de programación en forma interactiva, sin necesidad de trabajo orientado a archivos de texto.

Algunos ejemplos de entornos integrados de desarrollo (IDE) son los siguientes:

* Eclipse
* NetBeans
* IntelliJ IDEA
* JBuilder de Borland
* JDeveloper de Oracle

##El path Oracle Java

![](http://snag.gy/0mHAi)