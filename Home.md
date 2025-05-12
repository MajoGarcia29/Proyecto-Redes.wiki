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

## 3. Configuración y Resultados

### Topología y Direccionamiento
Se documenta el direccionamiento de la red en IPv4 e IPv6, con la configuración de subredes y las direcciones asignadas a los diferentes dispositivos y segmentos de la red.

### Filtros y Seguridad


### Protocolos de Enrutamiento y VLANs


### Aplicación "Employee Tracker"
La solución de seguimiento remoto de empleados fue desarrollada utilizando beacons BLE, con datos enviados a través de sockets TCP. Los datos del empleado, como su posición y nivel de actividad, son monitorizados en tiempo real.

## 4. Resultados y Análisis

### Flujo de Datos de "Tracker App" a "Tracker Dashboard"


### Evaluación de SNMP


## 5. Retos y Soluciones

### Desafíos Técnicos

### Soluciones Implementadas
.

## 6. Conclusiones y Recomendaciones

### Resumen del Proyecto

### Recomendaciones


## 7. Contribuciones del Equipo

Cada miembro del equipo participó activamente en el diseño y la implementación de la red, con roles definidos en la configuración de la topología, la implementación de la VPN y el desarrollo de la solución de seguimiento remoto. Las actividades de cada miembro fueron las siguientes:



## 8. Referencias


