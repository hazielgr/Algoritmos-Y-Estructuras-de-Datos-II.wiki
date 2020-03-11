**Martes 3 de Marzo**
-
* Repaso de materia
* Empezamos materia nueva
* Patrones de diseno

**Jueves 5 de Marzo**
-
* Iniciamos con quiz.
* Repaso de materia
* Continuacion de calidad de software.
* Division en grupos para explicar ciertos atributos de calidad de software.


**Materia**
-
* Ejemplo de un diagrama de clases, realización o dependencia entre clases: cuando hay varias clases relacionadas con otra pero esta última requiere de las otras para funcionar completamente.
* **Diagrama de componentes:** Agrupa y muestra la relación entre módulos del programa. Si ampliamos un módulo deberíamos ver clases.
* **Deployment diagram:** Muestra los componentes, paquetes o sistemas que se instalan a la hora de hacer un deployment. Ej: En el servidor debo instalar o incluir la base de datos, un archivo. #Dynamic model
* **Diagrama de secuencia**, formalizar el comportamiento dinámico de un sistema, me permite identificar los pasos y comunicación entre objetos para completar las funcionalidades del sistema, usuario siempre debe estar asociada a la interfaz gráfica, hardware . ;Watch ;Display pressButton()--->blinkHours()---->
* **Grady Booch James R. UML** (Literatura recomendada)
* Mensaje: ser ingenieros, evitar ser ser empíricos, modelar problemas antes de escribir código. Pensar.

**Patrones de diseño**
-
* **Patron:** Regularidad discernible, algo identificable que comienza a ser regular.
* No todo problema se resuelve desde 0, no se reinventa la rueda.
* Cada problema es único, pero se pueden reutilizar soluciones.
* **Patrón de diseño:** contiene descripción de comunicación de objetos y clases que son adaptables para resolver un problema general.
* Cada patrón tiene, nombre, problema-contexto, solución, consecuencias(ventajas y desventajas).
* Primer catálogo de patrones de diseño 1994
* Recompiló las mejores prácticas conocidas informalmente por varios ingenieros.
* **Categorías:** clasificado por dos criterios
   * **Propósito:** Que hace (**creacional:** proceso previo de creacion de objetos, estructural, relacionados con composición de clases y objetos, para realizar nuevas funcionalidades u obtener estructuras más grandes. De **comportamiento:** definir forma de interacción o distribución de tareas entre clases y objetos)
   * **Alcance(Scope):** Clases u objetos
* **Creacional:** Encapsulan conocimientos de uso de las clases concretas.
   1. **Builder**
   * **Propósito**: construcción de varios objetos complejos a partir de un constructor
   * **Estructura:** Lineas de producción(Director) <-- concreteBuilder <-- product.
   * **Cuando aplica:** crear objetos complejos que deben ser independientes de sus partes, quiero diferentes representaciones de un objeto.
   * **Consecuencias:**
      * Esconde el proceso de ensamblado.
      * Solo se necesita de un nuevo builder para cambiar la estructura de una representación.
      * Puedo tener multiples directores y reutilizar builders
      * Oculta la forma compleja en que se implementa el objeto
      * El director devuelve sólo cuando el producto finaliza.
   2. **Facade**
   * **Proposito:** Interfaz de mas alto nivel de modo que la interaccion con el usuario sea mas sencilla.
   * **Estructura:** Facade(interfaz)-->subsistemas complejos.(ojo, facade simplifica la interfaz de un subsistema, la gui no lo es, un menú tampoc
   * **Colaboraciones:**
      * Clientes no interactuan con los objetos del subsistema directamente.
   * **Cuando aplica:**
      * Cuando ocupo un punto único de vista que me simplifica la interfaz de un sistema complejo.
      * Facade desacopla el subsistema de los clientes.
      * Cuando quiero definir un punto de entrada único.
   * **Consecuencias:**
      * Esconde al cliente los componentes del subsistema, de forma que facilita su uso.
      * A veces es complicado que los clientes sigan accesando a los subsistemas, debido a la existencia de muchos clientes.
   3. **Adapter**
   * **Propósito:** Hace que las clases que no son compatibles lo sean.
   * **Estructura:** entidad1--->adapter<---entidad2
   * **Cuando aplica:** Cuando tengo dos clases existentes que no son compatibles y necesito comunicarlas
   * **Consecuencias:**
      * Permite sobre-escribir el comportamiento del adaptado.
      * No funciona cuando queremos adaptar una clase y todas su subclases.
* **Comportamiento**
   1. **Observer**
   * **Propósito:** Definir una dependencia 1...*, cuando un objeto cambia algo en su estado, los otros objetos son notificados por este.
   * **Colaboraciones:** El subject concreto notifica a sus observadores cuando un cambio ocurre que pueda cambiar el estado de los observadores.
   * **Aplica:** Cuando tengo elementos que dependen del otro, cuando un cambio requiere cambiar otros y se desconocen esos otros.
   * **Consecuencias:**
      * Desacopla el subject de los observadores
      * Permite comunicación masiva
      * Es difícil para los observadores saber que ha cambiado.

   2. **Cadena de responsabilidad**
   * **Propósito:** Evitar acoplamiento entre el que envía y quien recibe, no hay un solo receptor sino múltiples, voy pasando la solicitud hasta que algún objeto con la capacidad lo recibe y lo atiende.
   * **Cuando aplica:** Cundo hay más de un objeto que puede atender la solicitud pero no hay uno específico.
   * **Consecuencias:**
      * Reduce el acoplamiento
      * Flexibilidad en asignación de responsabilidades
      * No se garantiza que alguien vaya a manejar la solicitud.

**Calidad de software**
-
* **Calidad de Software:** QA,QC y Testing(Quality Assurance, Quality Control).
* **QA:** Aseguramiento de calidad - conjunto de actividades disenadas para asegurar que el proceso de desarrollo o mantenimiento es el adecuado para conseguir los objetivos(calidad de proceso).
* **QC:** Conjunto de actividades para evaluar que el producto desarrolado cumple con las expectativas(calidad de producto).
* **Testing:** Pruebas, ejecutar pruebas sobre un proyecto.
* Hay que asegurar que tanto el **proceso** como el **producto** sean de calidad y esten bien.
* ISO define la calidad como el grado de como se complentan los requirimientos. Normalmente hay dos requirimientos: **funcionales** y no **funcionales**.
* **Requirimiento Funcional:** Que quiero que haga el sistema y **Requirimiento No funcional:** Como quiero que el sistema lo haga(calidad).
* Dos estándares ISO/IEC 9126-1(Generalmente asociado a calidad de software)
* Gestion de calidad se divide en 4 partes:
   1. **Quality model:** Atributos internos(arquitectura de software) y externos(comportamiento del software ante ciertas circunstancias).

      * Categorías: functinality, rellabllity, usability, efficiency, maintainability (muy olvidada) , portability. (Explicado en grupos)
      * Para cumplir estos atributos se necesitan metricas, para cada uno se le deben asociar metricas.
      * Un sistema nuevo es fácil de tratar, un sistema se cometen muchos errores y se toman malas decisiones, el software empieza a degradarse, se vuelve muy complejo
      * Siempre se debe pensar en mantenibilidad, sino el software empieza a "apestar",
   2. **Internal metrics**
   3. **External metrics**
   4. **Quality in use metrics**

* Las metricas funcionan para medir calidad, se necesitan atributos asocidados a las metricas.
