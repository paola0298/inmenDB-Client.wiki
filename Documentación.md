**Descripción del problema**

***

Desarrollar un motor de bases de datos en memoria mediante estructuras de datos lineales y jerárquicas. Estas últimas permiten acceder a los datos de manera eficiente, unas estructuras son más eficientes que otras y esto se confirmara en el desarrollo de la base de datos. Se utilizara sockets para recibir y enviar los datos de las estructuras.

**Planificación de proyecto**
***

**Lista de features**
1. Crear un nuevo esquema.
2. Modificar un esquema.
3. Borrar un esquema.
4. Insertar datos en un esquema.
5. Buscar datos en un esquema.
6. Borrar datos en un esquema.
7. Crear índices.
8. Actualizar índices.
9. Borrar índices. 

**Historias de usuario**
1.Como usuario quiero que haya una interfaz intuitiva, para así poder manejar los datos de una mejor manera y evitar errores.

2.Como usuario espero poder crear nuevos esquemas para poder almacenar distintas colecciones de datos.

3.Como usuario espero poder elegir un tipo de búsqueda del sistema.
4.Como usuario quiero poder modificar la información presente en cada uno los esquemas creados, para poder mantener la información lo más actualizada posible.

5.Como usuario quiero poder eliminar de forma segura los esquemas que he creado, para no afectar la integridad de los demás.

6.Como usuario espero poder accesar a un menú donde tenga la posibilidad de agregar colecciones de datos a esquemas previamente creados.

7.Como usuario espero que pueda enlazar datos entre distintos esquemas, para que la base de datos sea más versátil.

8.Como usuario quiero poder buscar elementos en los esquemas creados.

9.Como usuario espero poder elegir de qué manera realizar las búsquedas en los esquemas creados.

10.Como usuario espero poder borrar datos en un esquema de manera segura, con el fin de evitar errores si hay varios esquemas enlazados.

11.Como usuario espero que haya un menú donde pueda crear nuevos índices seleccionado el tipo, con el fin de hacer la búsqueda lo más eficiente posible.

12.Como usuario quiero elegir el algoritmo de búsqueda en la base de datos.

13.Como usuario espero poder borrar índices que he creado.

**Distribución de historias de usuario por criticalidad**

![](https://github.com/paola0298/inmenDB-Client/blob/master/res/images/distribucion.JPG)

**Descomposición de historia de usuario en tareas**

1.Como usuario quiero que haya una interfaz intuitiva, para así poder manejar los datos de una mejor manera y evitar errores.
* Creación de la pantalla principal.

2.Como usuario espero poder crear nuevos esquemas para poder almacenar distintas colecciones de datos.
* Conexión con el servidor.
* Manejar conexiones con el cliente. (Servidor) 
* Verificar que tipo de acción se desea realizar. (Servidor) 
* Creación de espacio en ventana principal para poder acceder a otra ventana y crear un nuevo esquema.
* Creación de ventana para crear esquema.
* Enviar la información reunida del nuevo esquema al servidor para crearlo.
* Creación del nuevo esquema (Servidor).
* Codificación y decodificación de datos. (BASE64) 
* Recepción de confirmación sobre el nuevo esquema que se desea crear.
* Mostrar en pantalla principal el nuevo esquema creado (actualizar interfaz).

3.Como usuario quiero poder modificar la información presente en cada uno los esquemas creados, para poder mantener la información lo más actualizada posible.
* Creación de un espacio en la ventana principal para poder acceder a otra ventana a modificar los datos de cierto esquema. (ventana principal)
* Creación de ventana para modificar los atributos, tipos y tamaño de los datos.
* Cargar la información actual del esquema.
* Modificar la información y enviarla al servidor para que se realice el cambio.
* Cambiar la estructura del esquema (Servidor).
* Recibir los datos y actualizar la interfaz.

4.Como usuario quiero poder eliminar de forma segura los esquemas que he creado, para no afectar la integridad de los demás.
* Creación de espacio en ventana principal para eliminar un esquema.
* Validación de que no se pueda eliminar un esquema si hay un join con otro esquema.

5.Como usuario espero poder accesar a un menú donde tenga la posibilidad de agregar colecciones de datos a esquemas previamente creados.
* Creación de espacio en la ventana principal para acceder a ventana donde pueda agregar datos a un esquema previamente creado. (ventana principal)
* Creación de ventana para introducir los datos que se van a ingresar al esquema.
* Envío de datos al servidor para su correcto almacenamiento.
* Recepción de respuesta del servidor sobre la creación de la colección de datos.
* Actualización de la interfaz con los nuevos datos.

6.Como usuario espero que pueda enlazar datos entre distintos esquemas, para que la base de datos sea más versátil.
* En la ventana para ingresar datos, crear la opción que permita hacer uno o varios join con algún esquema en caso de ser necesario.

7.Como usuario quiero poder buscar información en los esquemas creados.
* Creación de ventana para buscar información de los esquemas creados.
* Jalar los datos que estén relacionados con join.(atributo único)
* Obtener todas las coincidencias con respecto a la búsqueda.
* Mostrar los datos en la interfaz.

8.Como usuario espero poder elegir de qué manera realizar las búsquedas en los esquemas creados.
* Permitir al usuario elegir un campo de búsqueda.
* Permitir al usuario si desea buscar con o sin índice. 
* Si se desea utilizar un índice se debe permitir al usuario especificar el que desea utilizar.

9.Como usuario espero poder borrar datos en un esquema de manera segura, con el fin de evitar errores si hay varios esquemas enlazados.
* Creación de espacio en ventana principal para acceder a ventana donde se puedan eliminar ciertos datos de la colección seleccionada.
* Validación de que no se pueda eliminar un dato si hay un join con otro esquema.
* Envío de la nueva información al servidor para que sea actualizada la colección de datos.
* Actualización de la información en el servidor.
* Recepción de confirmación de la actualización de los datos.
* Actualización de la interfaz con los nuevos datos.

10.Como usuario espero que haya un menú donde pueda crear nuevos índices seleccionado el tipo, con el fin de hacer la búsqueda lo más eficiente posible.
* Creación de espacio en ventana principal para acceder a ventana donde se pueda crear un nuevo índice.
11. Como usuario quiero elegir el algoritmo de búsqueda en la base de datos.
* * Creación de las estructuras de datos disponibles (árboles).
* * Árbol binario de búsqueda
* * Árbol AVL
* * Árbol B
* * Árbol B+
* * Árbol Rojo-Negro
* * Árbol Splay
* * Árbol AA
* Permitir al usuario seleccionar que tipo de Árbol desea utilizar para el nuevo índice.
* Enviar al Servidor la información sobre el índice que se desea crear.
* Creación del nuevo índice (Servidor).
* Recibir confirmación del servidor sobre creación del índice.
* Actualización de la interfaz.

12.Como usuario espero poder borrar índices que he creado.
* Creación de espacio en ventana principal para poder eliminar un índice creado.
* Eliminación del índice seleccionado (Servidor).
* Recibir del servidor confirmación sobre la eliminación del índice.
* Actualización de la interfaz.

**Plan de iteraciones**
***

**Iteración 1**

* Creación de la pantalla principal.(1.a)
* Conexión con el servidor. (2.a)
* Manejar conexiones con el cliente. (Servidor)(2.b) 
* Verificar que tipo de acción se desea realizar. (Servidor)(2.c) 
* Creación de espacio en ventana principal para poder acceder a otra ventana y crear un nuevo esquema. (2.d)
* Creación de ventana para crear esquema.(2.e)
* Creación de espacio en la ventana principal para acceder a ventana donde pueda agregar datos a un esquema previamente creado. (ventana principal) (5.a)
* Creación de espacio en ventana principal para acceder a ventana donde se pueda crear un nuevo índice. (10.a)
* Creación de un espacio en la ventana principal para poder acceder a otra ventana a modificar los datos de cierto esquema. (ventana principal) (3.a)
* Creación de espacio en ventana principal para acceder a ventana donde se puedan eliminar ciertos datos de la colección seleccionada.(9.a)
* Creación de espacio en ventana principal para poder eliminar un índice creado.(12.a)

**Iteración 2**

* Enviar la información reunida del nuevo esquema al servidor para crearlo.(2.f)
* Creación del nuevo esquema (Servidor).(2.g)
* Recepción de confirmación sobre el nuevo esquema que se desea crear.(2.i)
* Mostrar en pantalla principal el nuevo esquema creado (actualizar interfaz). (2.j)
* Creación de ventana para introducir los datos que se van a ingresar al esquema.(5.b)
* Envío de datos al servidor para su correcto almacenamiento. (5.d)
* Recepción de respuesta del servidor sobre la creación de la colección de datos. (5.e)
* Actualización de la interfaz con los nuevos datos.(5.f)
* En la ventana para ingresar datos, crear la opción que permita hacer uno o varios join con algún esquema en caso de ser necesario.(6.a)

**Iteración 3**

* Creación de las estructuras de datos disponibles (árboles).(11.a)
* Creación de ventana para buscar información de los esquemas creados. (7.a)
* Jalar los datos que estén relacionados con join.(7.b)
* Obtener todas las coincidencias con respecto a la búsqueda.(7.c)
* Mostrar los datos en la interfaz.(7.d)

**Iteración 4**

* Permitir al usuario seleccionar que tipo de Árbol desea utilizar para el nuevo índice.(11.b)
* Enviar al Servidor la información sobre el índice que se desea crear.(11.c)
* Creación del nuevo índice (Servidor).(11.d)
* Recibir confirmación del servidor sobre creación del índice.(11.e)
* Actualización de la interfaz.(11.f)

**Iteración 5**

* Creación de ventana para modificar los atributos, tipos y tamaño de los datos.(3.b)
* Cargar la información actual del esquema.(3.c)
* Modificar la información y enviarla al servidor para que se realice el cambio.(3.d)
* Cambiar la estructura del esquema (Servidor).(3.e)
* Recibir los datos y actualizar la interfaz.(3.g)

**Iteración 6**

* Permitir al usuario elegir un campo de búsqueda. (8.a)
* Permitir al usuario si desea buscar con o sin índice. (8.b)
*  Si se desea utilizar un índice se debe permitir al usuario especificar el que desea utilizar. (8.c)
* Codificación y decodificación de datos. (BASE64) (2.h)

**Iteración 7**

* Creación de espacio en ventana principal para eliminar un esquema. (4.a)
* Validación de que no se pueda eliminar un esquema si hay un join con otro esquema.(4.b)
* Validación de que no se pueda eliminar un dato si hay un join con otro esquema. (9.b)
* Envío de la nueva información al servidor para que sea actualizada la colección de datos.(9.c)
* Actualización de la información en el servidor.(9.d)
* Recepción de confirmación de la actualización de los datos.(9.e)
* Actualización de la interfaz con los nuevos datos.(9.f)

**Iteración 8**

* Eliminación del índice seleccionado (Servidor). (12.b)
* Recibir del servidor confirmación sobre la eliminación del índice.(12.c)
* Actualización de la interfaz.(12.d)


![](https://github.com/paola0298/inmenDB-Client/blob/master/res/images/Captura%20de%20pantalla%20de%202019-05-17%2009-24-22.png)

**Diagrama de clases**

***
Diagrama de clases del servidor 

![](https://github.com/paola0298/inmenDB-Client/blob/master/res/Server.png)
![](https://github.com/paola0298/inmenDB-Client/blob/master/res/Key.png)
![](https://github.com/paola0298/inmenDB-Client/blob/master/res/HashTableTest.png)

Diagrama de clases de las estructuras de arboles utilizados

![](https://github.com/paola0298/inmenDB-Client/blob/master/res/RedBlackNode.png)

Diagrama de clases del cliente 

![](https://github.com/paola0298/inmenDB-Client/blob/master/res/Top-Level%20Package.png)

Diagrama de clase para un nuevo esquema

![](https://github.com/paola0298/inmenDB-Client/blob/master/res/NewScheme.png)

Diagrama de clases de esquemas

![](https://github.com/paola0298/inmenDB-Client/blob/master/res/TableViewTest.png)

Diagrama de clases controlador

![](https://github.com/paola0298/inmenDB-Client/blob/master/res/Controller.png)

**Descripción de estructuras de datos desarrolladas**
***

Las estructuras jerárquicas utilizadas en el proyecto fueron:
_Árboles binarios_ los cuales el nodo hijo derecho mayor a padre, nodo hijo izquierdo menor a izquierdo.

_AVL_ el cual se basa en un factor de balanceo.

_SPLAY Tree_  es un Árbol binario de búsqueda auto-balanceable, con la propiedad adicional de que a los elementos accedidos recientemente se accederá más rápidamente en accesos posteriores. Realiza operaciones básicas como pueden ser la inserción, la búsqueda y el borrado en un tiempo del orden de O.

_Arbol rojo y negro_ es un tipo abstracto de datos. Concretamente, es un árbol binario de búsqueda equilibrado.

_Arbol AA_ Son variación de los árboles rojo-negro. Los árboles AA utilizan el concepto de niveles para ayudar a equilibrar los árboles binarios . El nivel de nodo (en lugar de color) se utiliza para equilibrar la información. Un enlace donde los niveles de padres e hijos son iguales, y el nivel de cada nodo de hoja es uno.
El nivel de los nodos rojos es el mismo que el nivel de sus nodos principales y los enlaces se denominan enlaces horizontales .Por ultimo el nivel de los nodos negros es uno menos que el nivel de su nodo principal.

_Arbol B_ B-Tree es un árbol de búsqueda de auto-equilibrio. En la mayoría de los otros árboles de búsqueda de equilibrio automático quiere decir que todo está en la memoria principal. Para comprender el uso de B-Trees, debemos pensar en la gran cantidad de datos que no caben en la memoria principal.Cuando el número de claves es alto, los datos se leen del disco en forma de bloques. El tiempo de acceso al disco es muy alto en comparación con el tiempo de acceso a la memoria principal. La idea principal de usar B-Trees es reducir la cantidad de accesos al disco.

_Arbol B+_ Un árbol B + se puede ver como un árbol B en el que cada nodo contiene solo claves (no pares clave-valor), y al que se agrega un nivel adicional en la parte inferior con hojas vinculadas.

El valor principal de un árbol B + es el almacenamiento de datos para una recuperación eficiente en un contexto de almacenamiento orientado a bloques.

 

**Descripción detallada de los algoritmos desarrollados**

Se utiliza un HashTable la cual permitirá guardar llaves y valores de las estructuras que se guardaran en el motor de bases de datos, también se utilizó Json como medio de comunicación enviar y recibir los datos, guárdalos de la manera establecida. Los índices utilizan árboles para realizar las búsquedas, el usuario podrá seleccionar el árbol con el que desea buscar. 

**Problemas encontrados en forma de bugs**

***
Investigación de los temas para el desarrollo del proyecto

* Por ejemplo, investigar que cosas de javafx funcionaban para lo que queríamos hacer, y adecuarlas para lo que se tenía planeado.

* Investigar cómo agregar atributos dinámicamente en la ventana de crear registro.

En el desarrollo de los árboles

* Hay muchas fuentes de donde se puede adaptar el código, pero la tienen la misma información, y no siempre los ejemplos que se pueden encontrar funcionan bien para adaptarlos a genéricos.

Falta de confianza para preguntarle al profesor, más adelante se le hicieron las consultas pero al inicio no.
