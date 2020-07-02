**Martes 30 de Junio**
-
* Reunión en grupos para investigar sobre raid.
* Mostrar avances del proyecto 2.

**Jueves 2 de Julio**
-
* Quiz #8.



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
