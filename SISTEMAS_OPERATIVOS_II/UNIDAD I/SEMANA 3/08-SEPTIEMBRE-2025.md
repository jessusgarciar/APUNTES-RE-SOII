Objetivo de la clase: Analizar las características clave de los sistemas operativos distribuidos

==ACCESO TRANSPARENTE:==
==Los usuarios y aplicaciones pueden acceder a recursos sin preocuparse de donde están físicamente ubicados.==

==UBICACION TRANSPARENTE:==
==Los usuarios no necesitan conocer la ubicación física de los recurso, todo se presenta como si estuviera en un solo lugar.==

==MIGRACION TRANSPARENTE:==
==Los procesos pueden moverse entre diferentes nodos sin que los usuarios o aplicaciones se den cuenta.==

==RECURSOS COMPARTIDOS:==
==Todos los recursos en un sistema operativo distribuidos pueden ser compartidos entre diferentes nodos==. Esto incluye archivos, dispositivos entrada y salida, poder de procesamiento.
Esto maximiza la eficiencia del sistema al distribuir las cargas de trabajo y utilizar los recursos disponibles.

==ESCALABILIDAD:==
==Un sistema operativo distribuidos puede escalar fácilmente añadiendo mas nodos al sistema==. Esto permite manejar mayores cargas de trabajo sin sacrificar rendimiento.
Es ideal para entornos en crecimiento, como servidores en la nube, donde la demanda de recursos puede aumentar rápidamente.

==TOLERANCIA A FALLOS:==
==Los sistemas operativo distribuidos están diseñados para ser tolerantes a fallos. Si un nodo falla, el sistema puede redistribuir las tareas a nodos sin afectar significativamente a los usuarios.==
Esto es critico en aplicaciones que requieren alta disponibilidad, como los servicios en línea y las aplicaciones criticas.

- ==RAID 0: Muchos discos y un volumen, es una configuración que combina múltiples discos duros en un solo volumen lógico== para aumentar la velocidad de lectura y escritura al dividir los datos en fragmentos y distribuirlos entre los discos. 
- ==RAID 1: Espejos, es una configuración de almacenamiento de datos que crea una copia exacta de los datos en dos o más discos duros==, proporcionando una alta redundancia y protección contra fallos de disco.
- ==RAID 5: Espejo y velocidad, es una configuración de almacenamiento que usa paridad distribuida y segmentación de datos== (striping) para lograr un equilibrio entre rendimiento, capacidad y tolerancia a fallos.

==CONCURRENCIA:==
==Múltiples procesos pueden ejecutarse simultáneamente en diferentes nodos, lo que mejora el rendimiento general del sistema.==
Sistema operativo gestiona la sincronización y la comunicación entre estos procesos para asegurar la coherencia y la integridad de los datos.

==COMUNICACION Y COORDINACION:==
==Los nodos en un sistema distribuidos necesitan comunicarse y coordinarse entre si.== Esto se logra a traves de protocolos como RPC (Remote procedure call) o mensajes.
La coordinación asegura la tareas distribuidas se completen de manera eficiente.


==EJEMPLOS DE SOD==
==Google File System (GFS)==
==Apache Hadoop HDFS (Hadoop Distributed File System)==
==PelicanHPC==  