#Objetivos

* Analizar un problema mediante el uso de análisis orientado a objetos(OOA)
* Identificar dominio de un problema
* Identificar los objetos resultantes del analisis
* Definir criterios adicionales para el reconocimiento de objetos
* Definir atributos y operaciones
* Hablar de una solución estudio de caso
* El diseño y modelo de una clase

##Analizar un problema mediante el uso de Object-Oriented Analysis (OOA)

Duke (La mascota oficial de JAVA) vende ropa por catálogo. El negocio esta en crecimiento del 30 % al año y necesitan una nuevo sistema para las entrada de pedidos.


La idea de Duke es un catálogo en línea de las prendas de vestir de cada tres meses y lo envíaría sólo suscriptores.

Cada camisa en el catálogo tiene un identificador artículo (ID), uno o más colores (cada uno con una código de color), una o más tallas, una descripción y un precio.

Duke acepta todas las tarjetas de crédito. Los clientes pueden llamar Duke para ordenar directamente desde una representante de servicio al cliente (CSR), o pueden completar un formulario de pedido en línea en el la página web de "Duke shop"


El cliente ingresa al portal, se verifica la disponibilidad de cada artículo (cantidad-en-almacen). 

Si uno o más elementos no están disponibles actualmente (en el almacén del Duke), entonces el artículo está marcado como pendientes de entrega hasta que lleguen los artículos al almacén. 

Después de que todos los artículos están disponibles, se realiza el pago y la orden se envía al almacén para el montaje y para el envío a la dirección del cliente. 

Cuando se recibe el pedido, el cliente puede utilizar un seguimiento con el idRastreo en todo el proceso. Los pedidos que se solicitan telefónicamente se introducen por un CSR.

Nota: En un análisis verdadero, tu trabajarías de lado a lado con una empresa obtener detalles acerca de cada aspecto de cómo la compañía hace su negocio. Este estudio de caso describe sólo una pequeña parte de la información necesaria para crear un sistema para Duke.

###identificación del dominio del problema

* Un dominio del problema es el alcance del problema que se va a resolver.
* Ejemplo: "Crear un sistema que permita el método de entrada de pedidos en línea para aceptar y verificar el pago de un pedido"

Debido a que Java es un lenguaje de programación orientado a objetos, uno de los principales objetivos del programador JAVA es crear objetos para construir un sistema o, más específicamente, para resolver un problema.

El alcance del problema que va a resolver se refiere como un dominio del problema. La mayoría de los proyectos comienzan definiendo el dominio del problema, mediante la recopilación de las necesidades del cliente, y escribiendo una declaración de alcance que indica brevemente lo que, el desarrollador, quiere lograr. Por ejemplo, una declaración sobre el alcance para el proyecto de elección del Duque podría ser: ". Crear un sistema que permita el método de entrada de pedidos en línea para aceptar y verificar el pago de una orden" Después de haber determinado el alcance del proyecto, puede empezar a identificar el objetos que van a interactuar para resolver el problema.

###Etapas del Ciclo de Vida del producto 

![](http://snag.gy/Kk4Xu.jpg)

_______________________________________________________________

###El trabajo de Realizar una solucion de Software

![](http://snag.gy/yslIy.jpg)

_______________________________________________________________

###El analisis de una solución

![](http://snag.gy/icOGm.jpg)

El Dominio del Problema

![](http://snag.gy/nk7St.jpg)

Identificacion de las abstracciones (clases) :+1:

![](http://snag.gy/8PUNT.jpg) 

Identificacion y relaciones de las abstracciones analizadas

![](http://snag.gy/mpbnc.jpg)

Identificacion de Atributos relevantes de las abstracciones analizadas

![](http://snag.gy/a9J5F.jpg)

Documentacion (Modelado Standard)

![](http://snag.gy/da76K.jpg)

Un primer diagrama, El diagrama de Clases

![](http://snag.gy/SLitc.jpg)

##Casos de Uso :memo: 

`Un caso de uso es una descripción de los pasos o las actividades que deberán realizarse para llevar a cabo algún proceso. `

`Los personajes o entidades que participarán en un caso de uso se denominan actores. `

`En el contexto de ingeniería del software, un caso de uso es una secuencia de interacciones que se desarrollarán entre un sistema y sus actores en respuesta a un evento que inicia un actor principal sobre el propio sistema. Los diagramas de casos de uso sirven para especificar la comunicación y el comportamiento de un sistema mediante su interacción con los usuarios y/u otros sistemas. O lo que es igual, un diagrama que muestra la relación entre los actores y los casos de uso en un sistema. `

`Una relación es una conexión entre los elementos del modelo, por ejemplo la especialización y la generalización son relaciones.`
_______________________________________________________________
