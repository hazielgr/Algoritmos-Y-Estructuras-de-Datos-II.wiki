**Martes 10 de Marzo**
-
* Profe entra nota quiz#1
* Repaso de materia de la semana pasada.
* Actividad recreativa(ninja) propuesta por companero.

**Jueves 12 de Marzo**
-
* Actividad de repaso(kahoot).
* Materia nueva.
* Paso de quiz#2 para el proxio martes.

**Materia**
-
* **Testing**: Proceso para control de calidad. Se debe probar codigo para no dejar errores que se acumulas y se vuelven muy caros, es mejor hacerlo durante el proceso de desarrollo.
* **Test-Driven Development:** Pruebas antes de realizar el codigo real.
* Hay dos tipos de testing:
   * **Black box:** No sabemos que hay adentro del programa, se trata de evaluar el comportamiento y la estructura desde afuera, sin conocer lo interno. Ver el software como caja negra(no se que hay dentro). Ver si el programa da las respuestas que espero. La data de prueba esta basada en la especificacion del pograma y enfocandose en tratar la mayor cantidad de errores posibles con datos finitos.
   * **White box:** Tambien llamado **logic-driven testing**, permite examinar la logica y la estructura del programa, este testing se enfoca en ejecutar la mayoria o practicamente todas las posibles rutas y flujos del programa(es complicado).
   * Dentro de white/black box existen **categorias** para dichos testing como instalacion, compatibilidad, regresion, aceptacion, alpha, beta, funcionabilidad, accesibilidad y seguridad.
   * Tambien existen **niveles** como: Unit testing, integration testins, component interface testing y system testing.

* **Unit testing:** es todo sobre white box. Esta centrado en testear un modulo del software. Unit test es una parte de codigo que invoca a otra parte y checkea la valides. 
   * Se debe autimatizar y se debe repetir
   * Deber ser facil de implementar
   * Una vez que esta escrito deberia funcionar para un uso futuro.
   * Cualquiera deberia ser capaz de correr las pruebas.

* **Volviendo a mantenibilidad:** Existen "olores" que indican que algo no anda bien en un codigo o software. 
   * **Rigidity:** tendencia del software de ser dificil de cambiar incluso con cosas simples.
   * **Fragility:** Tendencia de un programa a fallar o caerse por cualquier cambio.
   * **Immobility:** partes del systema que se pueden reutilizar, pero es muy complicado y riesgoso separar esas partes.
   * **Viscosity**: 
   * **Needless complexity:** contiene elementos que no son utiles. Caracteristica lindas que nadie usa.
   * **Needless repetition:** Componentes que se repiten en muchas partes, no modularidad.
   * **Opacity:** codigo que es muy difícil de entender y no expresa su intención real.
* Existen principios de diseno para evitar esos "olores".

* Un algoritmo es un conjunto finito y preciso para ejecutar instrucciones computacionales y resolver un problema. Dan una solución en una cantidad de tiempo de finito. Y tiene características como:
   * Finito: Termina después de realizar cierta cantidad de pasos.
   * No ambiguo: no hay posibles interpretaciones.
   * Tiene input y output.
   * Tiene que ser efectivo(y no necesariamente efectivo).
   * Deterministic/Uniqueness: El resultado siempre debe ser el mismo con el mismo conjunto de entrada.
* El lenguaje natural es ambiguo mientras que el pseudocodigo no tambien se puede usar lenguaje formal(lo malo es que se necesita mucho conocimiento para entenderlo).
* Otra forma de representar un algoritmo es utilizando diagrama de flujo
* El análisis de algoritmo es una metodología para estimar el consumo de recursos de un algoritmo. Esto para comparar un algoritmo con otros y tambien para evaluar su 
   * Los evaluamos para clasificar problemas y algoritmos por dificultad.
   * Predecir rendimiento, compararlos y mejorarlos.
   * Para entender los algoritmos y mejorar su implementacion
* Factores que afectan Run Timen:
   * Compiler.
   * Computer system.
   * Programing language.
   * Operating system.
   * Developer
   * Size of input
* Time(CPU) y Space(Disk/Memory) pueden ser caracteristicas para evalular rendimiento de algoritmos. Tambien:
  * Network Bandwidth
  * Disk space
  * Peripherical objects
* Modelo empirico: Benchmarck,(mucho margen de error, a lo que salga)
* Simulational: simulated data, test cases,(no se pueden definir todos los casos de prueba)
* Analiticos: evaluan tiempo y espacio.
* En la mayoria de casos el modelo matematico es que nos servira mas.

* Complejidad computacional: Clasificar problemas computacionales segun su dificultad ya sea por **complejidad en tiempo** y **complejidad de espacio**.
* Time Complexity: clasifica el tiempo que toma un algoritmo, respresenta el algoritmo como una funcion de entrada. Se enfoca en las operaciones dominantes. Es estimado contando las instrucciones elementales. Analiza el crecimiento.
* Clock speed: la frecuencia a la cual el cpu is running.
* Elementary instruction: instrucciones que siempre toman la misma cantidad de tiempo independientemente del tamano del input.
* La variable "T" denota el tiempo requerido para ejecutar instrucciones elementales.
* Operaciones elementales: 
   * Basic arithmetic operators (+,-,/...)
   * Bitwise operators (<<,>>)
   * Logical operators (==,!=, and, or ..)
   * Asigment operators
   * Jumps (return, llamdas a funcion)
