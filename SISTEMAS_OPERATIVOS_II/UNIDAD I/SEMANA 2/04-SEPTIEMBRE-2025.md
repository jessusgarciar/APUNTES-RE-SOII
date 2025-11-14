Objetivo de la clase: Ver las características de clave de virtualización.

==**Abstracción de hardware:** es una capa de software, conocida como Capa de Abstracción de Hardware (HAL), que oculta los detalles específicos del hardware==, permitiendo que el sistema operativo y las aplicaciones interactúen con diferentes dispositivos de manera estandarizada y uniforme. Esto significa que los desarrolladores pueden crear software que funcione en diversas plataformas de hardware sin necesidad de escribir código específico para cada componente.

==**Portabilidad**: Se refiere a la capacidad de un software de ser ejecutado en diferentes maquinas o SO==

==**Escalabilidad:** Capacidad de un sistema para manejar un aumento en la carga de trabajo o la demanda sin comprometer su rendimiento o funcionalidad.== Esto se logra añadiendo o actualizando recursos de hardware (escalabilidad vertical) o añadiendo más componentes y servidores (escalabilidad horizontal) a medida que el sistema crece, permitiendo a las organizaciones expandir sus sistemas de forma eficiente y económica. 

==**Flexibilidad de entornos**: Se refiere a la capacidad del sistema para adaptarse y funcionar correctamente en diferentes escenarios, como cambios en el hardware==, software, requisitos de los usuarios o volúmenes de carga de trabajo, sin requerir rediseños o modificaciones significativas. 

==**Snapshots y Clonación:** Es una copia o instantánea del estado de un sistema o datos en un momento determinado, similar a una fotografía.== Estos archivos de solo lectura se crean rápidamente y de forma eficiente, registrando principalmente los metadatos o los bloques de datos modificados desde la última instantánea, en lugar de duplicar todos los datos. ==Los snapshots son útiles para la protección de datos, para restaurar un sistema a un estado anterior en caso de errores o para pruebas de software==


### CARACTERISTICAS DE LOS SISTEMAS OPERATIVOS DISTRIBUIDOS

==**Transparencia:** es el principio de ocultar al usuario y programador la complejidad de los componentes, la distribución y la ubicación de los recursos==, haciendo que el sistema se perciba como una entidad única e integral. Esto se logra a través de varios tipos de transparencia, como la de acceso, ubicación, migración, replicación y concurrencia, que simplifican la interacción con el sistema sin necesidad de conocer sus detalles internos o la separación de sus partes. 

==**Recursos compartidos:** son hardware, software o datos que múltiples computadoras independientes pueden usar y coordinar para un objetivo común.== Estos recursos pueden incluir potencia de procesamiento, capacidad de almacenamiento, archivos o aplicaciones, y se hacen accesibles de forma transparente para los usuarios a través de la red, como si fueran recursos locales. 