**Martes 25 de Febrero**
-
* Iniciamos con quiz.
* Hicimos test vocacional.
* Repaso de materia
* Tarea ver como se maneja en C++ el new y delete.
* Tarea moral ver que hace el operador "->".

**Jueves 27 de Febrero**
-
* Companero repaso sobre materia de la clase pasada.
* Buenas practicas de programacion y calidad de software.
* Para la otra semana hacer una investigacion sobre Builder para la proxima semana.


**Materia**
-
* Las principales para funciones en C para el heap son malloc y free. En c++ es new y delete.
* El malloc pide memoria y cuantos integeres se quieren reservar y devuelve un puntero con ese espacio o null si no se pudo reservar.
* Al usar arreglos, strings y objetos en java usamos punteros.
* En java tienes menos errores porque se maneja solo, se autogestiona, pero es mas lento porque el programa tiene que tomar su tiempo para evaluar cuales bloques se tienen que liberar. El recolector de basura tiene todas las referencias y las que estan vacias las libera.
* El garbage collector tiene dos fases: **Marking phase:** dentifica todas las celdas del heap que estan usadas y cuales no estan referenciadas. **Reclamation phase:** Todas las celdas que no se estan usando o no estas referenciadas son liberadas. Se compacta la memoria.
* **Little indian:** el valor menos significativo se guarda el valor mas bajo.
* **Big Indian:** el valor mas significativo se guarda en el valor mas bajo.

**UML, Patrones y Calidad de Software**

* UML tiene relacion estrecha con la programacion orientada a objetos.
* Al nombre de un metodo, parametros y valor de retorno es conocido como firma y el conjunto de todas las firmas es llamdada la interfaz del objeto(todas las acciones que se pueden ejecutar en un objeto).

* Una clase es una plantilla para crear objetos que define sus metodos y atributos(define la implementacion). Un objeto es una instancia de una clase y el proceso de crear instancias(objetos) se conoce como instanciacion. Al crear una instancia se crea un espacio en memoria y se asocian los metodos a ese espacio de memoria.

* Herencia es crear clases apartir de otra clase(subclase o clase hija hereda de clase padre o superclase).Las subclases tienen acceso a casi toda la informacion del padre excepto por privados.

* Una clase abstracta es una clase que no deberia tener instancias. Es una clase cuyo principal proposito es definir una interfaz comun. Las subclases de una clase abstracta son llamadas concrete class.

* Los metodos abstractos son metodos que no estan totalmente definidos(sondefinidos por clases hijas).
* **Override** es cambiar metodo que es heredado por una clase padre y **Overload** es tener metodos con el mismo nombre, pero con cantidad o tipo de parametros diferentes.

* **Dynamic bindind** permite sustituir objetos que tienen interfaces identicas en tiempo de ejecucion. Esta capacidad de sustitucion es llamada **polimorfismo** (tratar objetos distintos como uno mismo).

* Con herencia y composicion se pueden reutilizar objetos. Con **composicion** podemos hacer que dos objetos trabajen juntos para obtener un resultado y con **herencia** se puede definiir un objeto en termino de otro.

* **Pregunta de quiz y de examen: Cual es la direncia entre acoplamiento y cohesion?**
* **Acoplamiento** es el grado de independencia que hay entre modulos o clases. Si una clase depende mucho de los metodos de otra clase se dice que tienen alto acoplamiento(relaciones entre modulos).
* La **cohesion** es el grado de relacion entre los elementos de las clases o modulos(relacion interna de los elementos de modulos) o sea que todas las partes que forman un modulo esten relacionadas.
* Un programa debe tener bajo acoplamiento y alta cohesion.

**UML**

* Unified Modeling Language, leguaje estandar para escribir software. EL uso de UML da un approach profesional y estandar para el SDLC(Software Desing Life Cycle). Da una estructura para tener un estandar de calidad de software.

* Modelamos para poder **comunicar **la estructura y el comportamiento del sistema, para **ver o visualizar** y controlar la estructura para **entender** el sistema que vamos a realizar y asi podemos **gestionar** los riesgos y soluciones para el software.

* Modelo es una abstraccion de la realidad.
* UML se compone por modelo **funcional**, **modelo de objetos** y **modelo dinamico**.

**Diagrama de casos de uso** 

* Capturar el comportamiento de un sistema, subsistema, clase o componente. Un caso de uso es una unidad de funcionalidad.
* **Include** es una obligacion de ejecucion y **Extend** es una posibilidad de ejecucion.
* Un **Actor** es una entidad que interactura con los casos de uso.

**Diagrama de Clases**

* Me muestra los metodos, atributos y relacion entre clases de un programa.
* **Agregacion** es una relacion debil y **composicion** es una relacion fuerte.

