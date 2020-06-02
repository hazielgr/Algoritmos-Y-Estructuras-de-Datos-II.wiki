**Martes 11 de Febrero.**
* Inicio de la primera clase, firmamos hojas de acreditación y revisamos cronograma y evaluación del curso.
* Nos presentamos e hicimos una actividad sobre nuestras virtudes y defectos.
* Simulación de recorrido de emergencia.
* Nos reunimos en grupo según algún termino o definición que recordábamos de Datos 1 y lo explicamos el resto de la clase.
* Leer capitulo 3 de libro sistemas operativos modernos.

**Jueves 13 de Febrero.**
* Introducción a la administración de memoria.
* Actividad en donde nos dividimos en grupos para explicar los 3 modelos de administración de memoria basado en el capitulo 3 del libro sistemas operativos modernos.

**Materia**

-Sistema operativo es software que se sitúa mas cerca del hardware, se encarga de acciones basicas del sistema, de proporcionar API para el usuario y tiene 4 principales procesos:
* Gestión de procesos
* gestión de memoria
* gestos de disco y archivo
* gestión de Input y Output.

-Gestión de Memoria
* Por medio de API podemos gestionar la memoria (Asignar y liberar memoria).
* La parte del sistema operativo que gestiona la memoria se llama Gestor de Memoria.
* Se gestiona para una buena practica de multiprogramacion.

-Existen 3 esquemas:
1. Sin separación con la memoria física, no hay abstracción ni transparencia:
* el problema de los hilos es que todos están en el mismo espacio de memoria.
* el problema del intercambio es el tiempo o rendimiento ya que se volvía lento el proceso.
* el problema de static relocation es que al ser en tiempo de compilación se gasta mucho tiempo actualizando direcciones ya que suma a todas las direcciones del programa.
2. Modelo de bloques de direcciones:
* Registro base y limite.
* Dynamic relocation, es en tiempo de ejecucion y solo suma en las direcciones deseadas no en todas.
* Todavía todo el programa debe estar cargado en memoria
3. Memoria virtual:
* Las paginas no necesariamente estan en memoria fisica, las paginas entran y salen segun necesita el programa y pueden estar desordenadas.
* La memoria virtual se encarga de ver donde esta cada pagina en la memoria física.
* Existen técnicas para realizar intercambio de paginas.
