**Martes 10 de Marzo**
-
* Profe entra nota quiz#1
* Repaso de materia de la semana pasada.
* Actividad recreativa(ninja) propuesta por companero.

**Jueves 12 de Marzo**
-
* Profe entra nota quiz#1
* Repaso de materia de la semana pasada.
* Actividad recreativa(ninja) propuesta por companero.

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
   * **Opacity:** codigo que es muy dificil de entender y no expresa su intencion real.
* Existen principios de diseno para evitar esos "olores".

