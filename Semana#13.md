**Martes 30 de Junio**
-
* Reunión en grupos para investigar sobre raid.
* Mostrar avances del proyecto 2.

**Jueves 2 de Julio**
-
* Quiz #8.
* Materia sobre file systems y terminologia.

**Materia**
-
**Disk Array**
* Raid 0: No tolera erores, acceso paralelo y necesita minimo 2 discos.
* Raid 1: Mirroring, No parity, No stripping, información se guarda idénticamente en ambos discos, mínimo 2 discos y redundancia (para tener tolerancia a fallos).
* Raid 2: Bit level stiping, no se usan comunmente.
* Raid 3: Byte leve striping, dedicate parity, no se usa comunmente, todos los discos rotan de forma simultanea.
* Raid 4: Block level striping, es equivalente a raid 5, pero con diferente que toda la información de paridad se almacena en un solo disco, cada disco opera de forma independiente, input/output de forma paralela.
* Raid 5: Block level striping, paridad distribuida, tolerancia a fallos, requiere dos discos, buen rendimiento, buena redundancia, rapidas lecturas, pero escrituras lentas.
* Raid 6: Block level striping, double distribuited parity.
* Raid 10(raid 1+0 o raid01): Minimo 4 discos, excelente rendimiento, excelente redundancia, bueno para app criticas.

**File Systems**
* Hardware: Video memory, HDD, Memory, CPU
* User Abstraction: GUI, Directory, Files, Address space, process.
* The operating systems provides an abstract representation: Files. File son unidades logicas de informacion creado por procesos.
* La informacion en Files debe ser persistente: no es afectado por procesos de creacion o terminacion.
* La parte del sistema operativo que trata con los archivos es conocido como file system.
* Existen diferentes tipos de sistemas de archivos: NTFS/FAT/FAT2(windows), Ext2/Ext3(linux).
* Requirimientos de File System: Presistencia, rapidos, size, sharing, proteccion, facil de usar y acceso random.
* El OS solo ve bytes,  provee la maxima flexibilidad.
* Cuando un archivo utiliza estructura de bytes se llaman plain files. Si usan records
* Tipos de archivos; Regular files, Directorios, archivos de caracter especial, block files, binary files, archive files.
* Sequential access y random access.
* Sector 0 de un dico se llama Master Boot Record. AL final del MBR esta la tabla de particiones.
* Asignacion contigua: todos los bloques de archivos estan fisicamente a la par de otro.
* Linked-List Allocation: mantiene cada archivo como una lista enlazada de bloques de disco.4
* i-nodos: estructura que guarda informacion sobre los archivos como el peso, propietario, etc, guarda toda la informacion excepto el contenido interno y nombre de un archivo.