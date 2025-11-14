GUIA PARA EXAMEN

1. ¿Qué es Docker?
==Plataforma que permite==  a los desarrolladores ==empaquetar aplicaciones y sus dependencias en un contenedor, asegurando que la aplicación funcione de manera uniforme en cualquier entorno ya sea en el ordenador del desarrollador en un servidor de pruebas o en producción==

2. ¿Qué es virtualización?
==Es una tecnología que permite crear una versión simulada o virtual de un recurso informático como hardware, SO, un dispositivo de almacenamiento, o una red, en lugar de usar la versión física final.==

3. ¿Qué es un sistema operativo distribuido?
==Es un software que administra una colección de computadoras== o nodos independientes ==conectadas en red, haciendo que parezcan y operen como si fueran un único y potente equipo para el usuario==

4. Diferencia
==La virtualización aísla sistemas operativos en una sola caja,, mientras que SOD unifica varias cajas en un solo sistema operativo lógico.==
==SOD: podemos usar 1 o mas hardware==
==Virtualización: Muchos softwares en un hardware==

5. Diferencia entre Docker y un VM
==Docker se conecta directa con el kernel, y una VM en el sistema operativo que tiene==

6. Comando básicos Docker
- Consultar imágenes: docker images
- Instalar una imagen: docker pull (nombre_imagen): (version)
- Consultar contenedores: docker ps
- Iniciar contenedor: docker run start id (imagen)
- Detener contenedor: docker stop (id_imagen)
- Eliminar contenedor: docker rm (id_o_nombre)
- Eliminar una imagen: docker rmi (id_o_nombreimagen)
- Respaldar: docker commit (contenedor_id)

5. Kernel
==Es el programa principal que actúa como puente entre las aplicaciones de software y el hardware de la computadora. Su función esencial es gestionar los recursos del sistema== (como memoria, tiempo del procesador y los dispositivos entrada y salida) permitiendo que múltiples programas y el hardware funcionen correctamente de manera simultanea.

6. Contenedores y imágenes en Docker
==Imagen de Docker: es la plantilla de solo lectura que contiene todas las instrucciones, código, dependencias, y bibliotecas para ejecutar una aplicación==

==Contenedor: Es una instancia en ejecución de una imagen (runtime), es el entorno aislado donde se ejecuta la aplicación.==
