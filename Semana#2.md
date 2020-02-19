**Martes 18 de Febrero**
-
* Revisión de la primera tarea extra-clase.
* Compañero al azar explico rápidamente la materia de semana pasada.
* Repaso de materia de la semana pasada(administración de memoria). 
* Tarea de ver como manejar llamadas recursivas en un stack. Como manejar el stack frame de un programa de memoria
* Tarea diferencia entre malloc y calloc.

**Materia**
-
-Por que vemos administración de memoria si el curso es estructura de datos?
* Porque sin una buena gestión de memoria de nada sirve una buena estructura de datos.
* El gestor de memoria y el sistema operativo debe estar bien estructurado.

**Memory Layout**

En el texto se guarda el codigo, en Heap y Stack se guardan variables, estos dos comparten espacio y por eso hay que tener cuidado.

**Stack**: Es una seccion que funciona como LIFO(Pila). Esta compuesto por stack frames donde cada frame es una llamada a funcion. Cuando la funcion es llamada un nuevo stack frame es insertado en el stack. Cada stack frame debe tener almenos los siguientes elementos:
1. Espacio para las variables locales(variables automaticas).
1. Espacio para argumentos o parametros de entrada.
1. Numero de linea de retorno.

* El stack es fácil ya que se maneja solo porque es independiente y autogestionable, es transparente al programados. Cuando se saca un stack frame del stack todo el espacio de ese stack frame es liberado automáticamente.
* Con el stack se interactua indirectamente ya que el programador no crea el stack, el programador tiene contacto con el método que lo crea por medio de llamados de funciones.

**Heap**: No se maneja automaticamente por eso el programador interactua directamente con el heap mediante la administracion de memoria ya sea, asignando memoria, liberando memoria o cambiando tamano de memoria previamente asignado.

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
