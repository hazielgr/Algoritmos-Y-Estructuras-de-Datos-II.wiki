**Martes 18 de Febrero**
-
* Explicación de la primera tarea extra-clase.
* Compañero al azar explico rápidamente la materia de semana pasada.
* Repaso de materia de la semana pasada(administración de memoria). 
* Tarea de ver como manejar llamadas recursivas en un stack. Como manejar el stack frame de un programa de memoria
* Tarea diferencia entre malloc y calloc.

**Jueves 20 de Febrero**
-
* Repaso de la materia de clase anterior.
* Compañero al azar explico rápidamente los conceptos sobre la tarea moral de la semana pasada.
* Continuamos con la materia de punteros.
* Analizamos en parejas códigos sencillos para ir entendiendo el funcionamiento de los punteros.
* 

**Materia**
-
-Por que vemos administración de memoria si el curso es estructura de datos?
* Porque sin una buena gestión de memoria de nada sirve una buena estructura de datos.
* El gestor de memoria y el sistema operativo debe estar bien estructurado.

**Memory Layout**

En el texto se guarda el codigo, en Heap y Stack se guardan variables, estos dos comparten espacio y por eso hay que tener cuidado.

**Stack**: Es una sección que funciona como LIFO(Pila). Esta compuesto por stack frames donde cada frame es una llamada a función. Cuando la función es llamada un nuevo stack frame es insertado en el stack. Cada stack frame debe tener al menos los siguientes elementos:
1. Espacio para las variables locales(variables automáticas).
1. Espacio para argumentos o parámetros de entrada.
1. Numero de linea de retorno.

* El stack es fácil ya que se maneja solo porque es independiente y autogestionable, es transparente al programados. Cuando se saca un stack frame del stack todo el espacio de ese stack frame es liberado automáticamente.
* Con el stack se interactua indirectamente ya que el programador no crea el stack, el programador tiene contacto con el método que lo crea por medio de llamados de funciones.

**Heap**: No se maneja automaticamente por eso el programador interactua directamente con el heap mediante la administración de memoria ya sea, asignando memoria, liberando memoria o cambiando tamano de memoria previamente asignado.

* El programador tiene (en C) el malloc(asignar memoria), calloc(asignar memoria), realloc(reacomodar memoria) y free(liberar memoria) para hablar con el heap.
* Si un método no libera el espacio en memoria las variables se quedan reservadas haciendo perdida de memoria.
* El sistema operativo compacta(burst) la memoria para no tenerla fragmentada y así poder tener separado el espacio utilizado y el espacio disponible(ordenado), pero es un proceso costoso.

**Cuando usar heap?**

* Cuando se debe asignar grandes bloques de memoria.
* Cuando se necesita una variable por largo tiempo.
* Si hay estructuras que van a crecer dinamicamente, por ejemplo listas.
* Ventaja del heap es que podemos administrar el espacio de memoria.
* Desventaja es que se necesita mas trabajo debido a la gestión
* Desventaja es que al ser hecho por programador es fácil cometer errores.

**Cuando usar stack?**

* Cuando son variables pequeñas y bien conocido 
* cuando las variables no van a crecer de forma dinámica
* Cuando las variables solo son usadas en su propio scope.
* Ventaja es conveniente porque es espacio de memoria temporal
* Ventaja porque es mas simple para el programador
* Desventaja es que el tiempo de vida de las variable es muy corto
* Desventaja por comunicación restringida debido a que no hay gestión de variables.

**Punteros**

* Los punteros no almacenan valores directamente sino almacena una referencia a otro espacio o dirección de memoria.
* Cuando se declara un puntero siempre toma el espacio en memoria de un integer. Independientemente del tipo de variable las direcciones de memoria siempre son integer. El espacio predeterminado del valor del integer es propio de cada lenguaje(pueden ser 4,6,7 o X cantidad de bytes).
* Normalente los punteros son utilizados para interactuar con el heap.
* De que sirve escificar el tipo de puntero? : da una pista sobre la cantidad bytes que se van a leer y para facilitar el manejo de errores. 
* Para asignar el valor a un puntero se utilizar el operador "&" y para obtener el valor(valor de la variable) al que esta referenciando el puntero se utiliza "*". 
* El valor por default de un puntero normalmente se inicializa en una dirección de memoria cualquiera de forma aleatoria(bad value). El puntero se puede inicializar con valor especial NULL y así ya no apunta a cualquier dirección de memoria, pero causaría un error en tiempo de ejecución. Antes de compilar se debe asignar valor.
* Dereferenciar un puntero es obtener obtener el valor que esta en la variable a la cual el puntero esta apuntando.

**Sharing**: Tener varios punteros apuntando a una misma dirección de memoria.
* Shallow copy: 2 punteros referenciados a una misma direccion de memoria sin el valor del dato. Una accion en esa direccion de memoria afecta a ambos punteros.
* Deep copy: 2 punteros referenciados a un mismo valor, pero a diferentes direcciones de memoria. Un cambio en algunas de las dos direcciones no se refleja en ambas. Algunos comandos como memcpy, strcpy.

**Arreglos**

Un arreglo es un bloque contiguo de memoria.

**Referencias**
Es practicamente lo mismo que un puntero
* Paso de parametros por valor: El que hace el llamado no ve reflejado los cambios.
* Paso de parametros por referencia: El que hace el llamado si ve reflejado los cambios del método que utiliza para variable.



