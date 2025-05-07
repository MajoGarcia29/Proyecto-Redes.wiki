# Proyecto Final: Redes y Comunicación de Datos

## 1. Introducción

### Resumen del Proyecto
El proyecto final de la asignatura de Redes y Comunicación de Datos tiene como objetivo diseñar, configurar y simular una red corporativa moderna utilizando Cisco Packet Tracer. Este proyecto busca integrar los conocimientos adquiridos en el curso, aplicándolos a un escenario empresarial donde se requiere una infraestructura de red eficiente, segura y escalable. La red propuesta debe ser capaz de soportar las necesidades operativas y de monitoreo de la empresa, permitiendo el crecimiento futuro mediante la implementación de tecnologías actuales como IPv4 e IPv6. Además, se implementará una VPN IPsec para garantizar la seguridad de las comunicaciones entre las intranets de diferentes sedes, asegurando la protección de la información y la interoperabilidad de los protocolos de red.

### Objetivos
- Diseñar y configurar una red corporativa utilizando Cisco Packet Tracer.
- Implementar servicios de red como HTTP, DNS, VPN IPsec y SNMP.
- Desarrollar una solución de seguimiento y localización remota de empleados mediante tecnología BLE.
- Configurar filtros de paquetes, protocolos de enrutamiento y migración de IPv6.

### Importancia
La implementación de redes eficientes y seguras es crucial en el entorno empresarial actual, donde las organizaciones dependen cada vez más de infraestructuras tecnológicas robustas para operar de manera continua. Con el crecimiento de dispositivos conectados y la expansión de servicios digitales, las redes deben ser capaces de manejar un alto volumen de datos, garantizar la seguridad y ofrecer escalabilidad para adaptarse al futuro. En este contexto, la transición a IPv6 se vuelve esencial, ya que IPv4 ha llegado a su límite, lo que hace necesario un esquema de direccionamiento que sea capaz de cubrir la creciente demanda de dispositivos conectados.

Además, la seguridad es un componente fundamental, ya que las empresas deben proteger su infraestructura contra amenazas cibernéticas. La implementación de VPN IPsec asegura la confidencialidad de las comunicaciones entre sedes remotas, protegiendo la información sensible. Al mismo tiempo, la solución de seguimiento remoto de empleados utilizando tecnología BLE mejora la seguridad interna y optimiza la gestión de recursos humanos, proporcionando un monitoreo en tiempo real. De esta manera, el proyecto no solo busca crear una red eficiente, sino también garantizar la protección de la infraestructura y la mejora operativa dentro de la organización.

## 2. Metodología

### Diseño de la Red
Se desarrolló un esquema de direccionamiento IPv4 e IPv6, tomando en cuenta los requerimientos de red para la topología propuesta en la Figura 1. Se configuraron subredes adecuadas para cada parte de la red corporativa.

### Implementación en Cisco Packet Tracer
Se montó la topología en Cisco Packet Tracer utilizando routers (2811), switches (2960 y 3650) y configuraciones adecuadas para cada dispositivo. Se aplicaron las configuraciones necesarias para garantizar el funcionamiento correcto de la red.

### Servicios Configurados
- **HTTP, DNS, VPN IPsec**: Servicios básicos para la conectividad y la seguridad de la red.
- **Filtros de Paquetes (ACLs)**: Configuración de listas de control de acceso para restringir el acceso a la web según las intranets y el tipo de usuario.
- **SNMP**: Gestión de la red utilizando SNMP, permitiendo la monitorización de dispositivos dentro de la red.
- **Seguimiento Remoto de Empleados**: Implementación de la solución "Employee Tracker" utilizando beacons BLE y sockets TCP para la localización y monitorización de la actividad de los empleados.

## 3. Configuración y Resultados

### Topología y Direccionamiento
Se documenta el direccionamiento de la red en IPv4 e IPv6, con la configuración de subredes y las direcciones asignadas a los diferentes dispositivos y segmentos de la red.

### Filtros y Seguridad
- **Acceso HTTP/HTTPS**: Configuración de ACLs para permitir a los usuarios de la intranet Bogotá acceder por HTTPS y a los invitados por HTTP.
- **VPN IPsec y Migración IPv6**: Implementación de túneles VPN para interconectar las intranets de Bogotá y Madrid de manera segura, y la configuración de servicios de migración IPv6 para garantizar la interoperabilidad.

### Protocolos de Enrutamiento y VLANs
Se configuraron protocolos como OSPF y EIGRP para asegurar la conectividad entre las VLANs y las interfaces de red necesarias.

### Aplicación "Employee Tracker"
La solución de seguimiento remoto de empleados fue desarrollada utilizando beacons BLE, con datos enviados a través de sockets TCP. Los datos del empleado, como su posición y nivel de actividad, son monitorizados en tiempo real.

## 4. Resultados y Análisis

### Flujo de Datos de "Tracker App" a "Tracker Dashboard"
El flujo de datos fue evaluado, mostrando cómo la aplicación Tracker App detecta los beacons y envía los datos al servidor Tracker, que luego es procesado por la aplicación Tracker Dashboard en la Intranet Madrid. Se capturaron evidencias utilizando el simulador de Cisco Packet Tracer.

### Evaluación de SNMP
Se documentó el uso de SNMP en la red, detallando cómo se utilizan los comandos "get" y "set" sobre una variable MIB seleccionada, con las capturas de tráfico correspondientes.

## 5. Retos y Soluciones

### Desafíos Técnicos
- **Configuración de VPN**: Un reto fue la implementación de los túneles VPN para la comunicación segura entre las intranets de Bogotá y Madrid.
- **Filtros de Paquetes**: La configuración de ACLs y el manejo de puertos HTTP y HTTPS según los distintos tipos de usuarios.

### Soluciones Implementadas
Se resolvieron los problemas de seguridad mediante la correcta configuración de las ACLs y la implementación de VPN IPsec. Además, se solucionaron los problemas relacionados con la localización remota mediante la integración de los beacons BLE y la comunicación por sockets TCP.

## 6. Conclusiones y Recomendaciones

### Resumen del Proyecto
El proyecto fue exitoso en la creación de una red corporativa funcional con todos los servicios configurados correctamente. La solución de seguimiento remoto de empleados fue implementada y testeada exitosamente.

### Recomendaciones
Se recomienda mejorar la seguridad en el tráfico interno de la red y considerar la integración de más dispositivos IoT para el monitoreo de la red en tiempo real.

## 7. Contribuciones del Equipo

Cada miembro del equipo participó activamente en el diseño y la implementación de la red, con roles definidos en la configuración de la topología, la implementación de la VPN y el desarrollo de la solución de seguimiento remoto. Las actividades de cada miembro fueron las siguientes:

- **Miembro 1**: Diseño del direccionamiento IPv4/IPv6 y configuración de la topología en Cisco Packet Tracer.
- **Miembro 2**: Implementación de los servicios de red (HTTP, DNS, VPN IPsec) y configuración de los filtros de paquetes.
- **Miembro 3**: Desarrollo de la solución "Employee Tracker" y configuración de SNMP.

## 8. Referencias

- [Documentación Cisco Packet Tracer](https://www.cisco.com/)
- [Guía de Diseño Estructurado de Redes](https://www.networks.com/)
