**Martes 14 de Julio**
-
* Iniciamos con kahoot para repaso de materia.
* Algoritmo de comprension
* Sin perdida
* Con perdida

**Jueves 16 de Julio**
-
* Repaso de clase vista el martes
* Continuacion sobre algoritmos de compresión
* LZ77

**Materia**
-
* Sin perdida: elimina informacion que se repite, pero no se pierde informacion.
   * Existen LZ77, LZ78, LZW y Huffman Code.
   * Huffman: asigna codigo binario a la informacion que se repite.
* Con perdida: permite relacionar la información con un árbol, se utiliza en JPEG.
   * Elimina informacion que no es relevate.
   * Se usa mucho en multimedia.
   * La información original se pierde después de comprimir
* LZ77 o LZ1
   * desarrollado por Abraham lempel y jacob ziz en 1977.
   * Utiliza un diccionario con tamaño máximo definido
   * Buffer con tamaño máximo
   * Ventana corrediza
   * p tamaño del diccionario
   * n tamaño del buffer
   * c siguiente caracter fuera del buffer