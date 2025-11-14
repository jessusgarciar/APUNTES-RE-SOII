
Objetivo de la clase: INTRODUCCION A LAS REDES VLAN

### REDES VLAN (Virtual LAN)

**¿Qué es?**
Es una red lógica que segmenta una red física más grande en subredes virtuales más pequeñas, lo que permite aislar el tráfico para mejorar la seguridad y el rendimiento.
- Cada VLAN tiene su propio dominio de broadcast
- Cada VLAN se identifica con un numero (VID) de 1 - 4094

**¿Por qué se utiliza?**
- Mejora de la seguridad:
Las VLAN aíslan diferentes grupos de dispositivos (como el departamento de finanzas y los invitados), impidiendo que accedan a información o recursos no autorizados en otras secciones de la red. 
- Gestión simplificada:
Permiten agrupar usuarios o dispositivos por función o departamento en lugar de por su ubicación física, lo que facilita la configuración, la administración y los cambios futuros en la red. 
- Flexibilidad y escalabilidad:
Las VLAN ofrecen flexibilidad, ya que se pueden reubicar dispositivos lógicamente sin necesidad de cambiar la infraestructura de cableado físico. 
- Separación de tráfico:
Es posible separar diferentes tipos de tráfico, como el de voz y el de datos, en VLAN distintas para garantizar la calidad y prioridad del tráfico sensible, como las llamadas de voz. 

**¿Cuáles son sus beneficios?**
Mayor seguridad, ya que aíslan y protegen datos confidenciales; mejor rendimiento de red, al reducir el tráfico de difusión y la congestión; y una administración de red más sencilla y flexible, al organizar usuarios y dispositivos en grupos lógicos sin importar su ubicación física. 


**TIPOS DE VLAN:**
- VLAN de datos (Data VLAN): Trafico de usuarios finales.
- VLAN de voz (Voice VLAN): Prioriza QoS para telefonia IP.
- VLAN de gestion (Management VLAN): Acceso a dispositivos de red (switches)
- VLAN de invitados (Guest VLAN)
- VLAN de transito

MEJORES PRACTICAS:
- Evitar VLAN 1 para trafico de usuario
- Limitar VLANs en trunk
- Aplicar QoS en VLAN de voz
- Documentar mapeo de puertos
- Auditar periodicamente la tabla de MAC

#### ARP
Es un protocolo de red fundamental que mapea una dirección IP a una dirección física (MAC) dentro de una red local (LAN), permitiendo la comunicación entre dispositivos.

### Firewalls

Un **firewall** (cortafuegos) es un sistema de seguridad de red que monitorea, filtra y controla el tráfico de red entrante y saliente, basándose en reglas de seguridad predeterminadas. Su principal propósito es establecer una barrera entre una red interna segura y redes externas no confiables, como internet. Existen dos tipos principales de firewalls:

- **Firewall de software:** Es un programa que se instala en un equipo individual para protegerlo. Un ejemplo común es el firewall que viene integrado en sistemas operativos como Windows o macOS. Son fáciles de usar y económicos para la protección de un solo dispositivo.

- **Firewall de hardware:** Es un dispositivo físico independiente (a menudo integrado en un router de banda ancha) que protege toda una red local. Es más robusto y escalable, ideal para empresas u oficinas, ya que una sola unidad puede proteger múltiples computadoras.

#### pfSense
**pfSense** es una distribución de software de código abierto basada en el sistema operativo FreeBSD. Su principal función es la de un **firewall** y **enrutador** (router). Es altamente configurable y puede ser instalado en una computadora o máquina virtual para funcionar como un dispositivo de seguridad de red dedicado.

Algunas de sus características clave son:

- **Interfaz web:** Permite una configuración sencilla a través de un navegador, sin necesidad de conocimientos avanzados de la línea de comandos de UNIX.

- **Gestor de paquetes:** Permite expandir sus funcionalidades con paquetes adicionales para servicios como proxies web, detección de intrusiones (IDS) y antivirus.

- **Funcionalidades avanzadas:** Incluye traducción de direcciones de red (NAT), alta disponibilidad, balanceo de carga, soporte para múltiples conexiones a internet (multi-WAN) y redes privadas virtuales (VPN)

### Fortinet

**Fortinet** es una empresa líder en ciberseguridad que desarrolla y comercializa una amplia gama de soluciones de seguridad de red. Su producto estrella es el **FortiGate**, un firewall de última generación (Next-Generation Firewall o NGFW) que integra múltiples funciones de seguridad en un solo dispositivo.

Las soluciones de Fortinet se caracterizan por:

- **FortiGate NGFW:** Combina las funciones tradicionales de un firewall con otras capacidades como prevención de intrusiones (IPS), antivirus, filtrado de contenido web y control de aplicaciones.

- **Ecosistema de seguridad:** Fortinet ofrece una plataforma de seguridad integrada, la **Fortinet Security Fabric**, que permite a diferentes productos (como firewalls, puntos de acceso inalámbricos y herramientas de análisis de seguridad) trabajar juntos para una protección unificada.

- **Seguridad impulsada por IA:** Utiliza inteligencia artificial para detectar y responder a amenazas de manera proactiva, automatizando las operaciones de seguridad y protegiendo la creciente superficie de ataque de las redes modernas.

### QoS (Calidad de Servicio)

**QoS** (por sus siglas en inglés, **Quality of Service**) es un conjunto de tecnologías y políticas que permiten a las redes de computadoras gestionar y priorizar el tráfico de datos. El objetivo principal de QoS es garantizar que las aplicaciones críticas reciban el ancho de banda, la latencia y la fluidez necesarios para un rendimiento óptimo, incluso en momentos de alta demanda.

QoS es crucial para el tráfico sensible a la latencia, como la voz sobre IP (VoIP) y las videoconferencias, ya que evita problemas como el retraso (delay) y la variación en el tiempo de llegada de los paquetes (jitter). Para ello, QoS utiliza técnicas como:

- **Clasificación y marcación:** Los paquetes de datos se clasifican según su importancia y se "marcan" con un valor en su encabezado (por ejemplo, el campo DSCP en paquetes IP) que indica su prioridad.

- **Manejo de la congestión:** Cuando la red está saturada, QoS utiliza mecanismos de cola para dar prioridad a los paquetes marcados como más importantes, descartando selectivamente los de menor prioridad para liberar espacio.