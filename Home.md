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

Se desarrolló un esquema de direccionamiento **IPv4** e **IPv6**, tomando en cuenta los requerimientos de red para la topología propuesta. Para la implementación de la red, se planificaron subredes adecuadas para cada segmento de la red corporativa. Esto incluye la creación de redes para diferentes áreas como la **DMZ**, las intranets de **Bogotá** y **Madrid**, y las conexiones entre **ISP_NET**, **ISP_BOG**, **ISP_ESP** y **ISP_FL**. A través de una planificación adecuada de las subredes, se asignaron rangos de direcciones que garantizan una correcta segmentación y comunicación entre los dispositivos y servicios de la red.

Para la interconexión de los diferentes dispositivos, se utilizaron direcciones **IPv4** como la principal para las comunicaciones internas, mientras que **IPv6** se utilizó en algunas áreas específicas, como la **DMZ** y para futuras ampliaciones de la red. La distribución de direcciones **IPv6** se hizo de manera eficiente para permitir la escalabilidad futura de la red sin tener que reconfigurar la infraestructura.

Se configuraron **subredes** tanto para los servicios internos como para los usuarios, así como también se implementaron direcciones **IPv6** en la red de **Bogotá** e **IPv6** en la red de **Madrid**, asegurando que el direccionamiento esté alineado con las políticas de red de la organización.

### Implementación en Cisco Packet Tracer

La topología propuesta se montó en **Cisco Packet Tracer** utilizando **routers** (modelo **2811**), **switches** (modelos **2960** y **3650**), y se aplicaron configuraciones adecuadas para cada tipo de dispositivo. Los routers **2811** fueron utilizados para gestionar el tráfico entre las distintas redes, configurando adecuadamente **EIGRP** y **OSPF** para garantizar el enrutamiento eficiente entre las diferentes intranets.

En los switches **2960** y **3650**, se configuraron **VLANs** para segmentar el tráfico de las diferentes áreas de la red, como la red **interna**, la red de **servidores**, y las redes de **invitados**. La configuración de VLANs fue crucial para garantizar el aislamiento de los diferentes tipos de tráfico, lo cual mejora la seguridad y el rendimiento de la red.

Además, se configuraron diversos servicios de red en los dispositivos, como servidores **DHCP** y **DNS** para la resolución de direcciones y la asignación dinámica de direcciones IP. Se implementaron también **VPNs IPsec** para garantizar la seguridad de las comunicaciones entre las intranets de Bogotá y Madrid.

Los ajustes de configuración fueron aplicados para garantizar el funcionamiento correcto de la red, y se realizaron pruebas de conectividad entre las diferentes sedes y servicios, asegurando que el tráfico IPv4 e IPv6 fluya correctamente entre los diferentes segmentos de la red.

![image](https://github.com/user-attachments/assets/5f8387e5-e85f-43c8-9f7b-619e81059320)


### Servicios Configurados

## 3. Configuración y Resultados

### Topología y Direccionamiento
Se documenta el direccionamiento de la red en IPv4 e IPv6, con la configuración de subredes y las direcciones asignadas a los diferentes dispositivos y segmentos de la red.

### Filtros y Seguridad

# Configuración de Protocolos de Enrutamiento y VPN
## Configuración de **EIGRP** en **ISP_NET** y Routers de Frontera
En **ISP_NET** y los routers de frontera (**ISP_BOG**, **ISP_ESP**), configuramos **EIGRP** para manejar el enrutamiento entre las redes de las intranets.
### Comandos utilizados en **ISP_NET**:
```bash
router eigrp 80
 network 10.0.0.0 0.0.0.3
 no auto-summary
```
### Comandos utilizados en **ISP_BOG** e **ISP_ESP**:
```bash
router eigrp 80
 network 80.106.81.0 0.0.0.3  
 no auto-summary

```
### Configuración de **EIGRP**
![image](https://github.com/user-attachments/assets/eb5d2c4a-1700-4392-a194-87f989d98f46)
## Configuración de **OSPFv2** en **ISP_FL**
En **ISP_FL**, configuramos **OSPFv2** para manejar el enrutamiento **IPv4** entre las redes internas y el tráfico hacia las intranets de **ISP_NET** y **ISP_BOG**.
### Comandos utilizados en **ISP_FL**:
```bash
router ospf 1
 network 10.0.0.0 0.0.0.255 area 0
```
### Configuración de **OSPFv2** en **ISP_FL**
Se usaron los siguientes comandos de configuración con su respectiva respuesta:
```bash
ISP_FL(config)#router ospf 1
ISP_FL(config-router)#network 80.106.81.10 0.0.0.0 area 0
ISP_FL(config-router)#network 80.106.81.8 0.0.0.3 area 0
ISP_FL(config-router)#network 80.106.81.12 0.0.0.0 area 0
ISP_FL(config-router)#network 80.106.81.13 0.0.0.3 area 0
ISP_FL(config-router)#exit
ISP_FL(config)#exit
ISP_FL#
%SYS-5-CONFIG_I: Configured from console by console
06:29:46: %OSPF-5-ADJCHG: Process 1, Nbr 80.106.81.9 on Serial0/2/0 from LOADING to FULL, Loading Done
06:34:00: %OSPF-5-ADJCHG: Process 1, Nbr 80.106.81.14 on Serial0/0/1 from LOADING to FULL, Loading Done
```
## Configuración de **VPN IPsec** entre **ISP_BOG** e **ISP_ESP**
### Objetivo
La **VPN IPsec** fue configurada para asegurar la comunicación entre **ISP_BOG** e **ISP_ESP** a través de **Internet** (que está basado en **IPv4**), mientras que los servicios en la **DMZ** son **IPv6**.
### Fase 1: Configuración de **ISAKMP** para la autenticación
Primero configuramos la **fase 1** de la VPN, que es responsable de la autenticación y establecimiento de la conexión.
### Comandos utilizados en **ISP_BOG** y **ISP_ESP**:
```bash
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 2
 lifetime 86400
```
### Fase 2: Configuración de **IPsec** para el cifrado
Una vez que la **fase 1** se establece, configuramos **IPsec** para cifrar el tráfico de la red que atraviesa el túnel.
### Comandos utilizados en **ISP_BOG** y **ISP_ESP**:
```bash
crypto ipsec transform-set ESP-AES-SHA esp-aes esp-sha-hmac
```
### Configuración del **crypto map** y su aplicación a las interfaces de salida
Para que los routers envíen el tráfico a través del túnel, se configuró un **crypto map** que aplica la política de **IPsec**.
### Comandos utilizados en **ISP_BOG** y **ISP_ESP**:
```bash
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 80.106.81.17  # Dirección de ISP_ESP (desde ISP_BOG)
 set transform-set ESP-AES-SHA
 match address 101  # ACL para el tráfico que debe pasar por el túnel
```
### Aplicación del **crypto map** a la interfaz de salida
```bash
interface Serial0/2/1  # O la interfaz correspondiente
 crypto map VPN-MAP
```
### Configuración de la ACL para definir qué tráfico pasa por el túnel
Se creó una **ACL** para especificar qué tráfico debe ser enviado a través del túnel.
### Comandos utilizados en **ISP_BOG** e **ISP_ESP**:
```bash
ip access-list extended VPN_TRAFFIC
 permit ip 10.0.0.0 0.0.0.255 10.0.0.0 0.0.0.255
```
### Salida de la configuración de **VPN IPsec** entre **ISP_BOG** e **ISP_ESP**
![image](https://github.com/user-attachments/assets/d45bc3dd-659c-48c2-95cf-bdaf1d764c87)

### Verificación del túnel VPN IPsec
Una vez configurado, puedes verificar el estado del túnel **ISAKMP** (Fase 1) y **IPsec** (Fase 2):
- **Verificar la fase 1 (ISAKMP)**:
```bash
show crypto isakmp sa
```
- **Verificar la fase 2 (IPsec)**:
```bash
show crypto ipsec sa
```
- **Verificar la conectividad**:
```bash
ping 10.0.0.2  # Desde ISP_BOG a ISP_ESP
ping 10.0.0.1  # Desde ISP_ESP a ISP_BOG
```


### Aplicación "Employee Tracker"
La solución de seguimiento remoto de empleados fue desarrollada utilizando beacons BLE, con datos enviados a través de sockets TCP. Los datos del empleado, como su posición y nivel de actividad, son monitorizados en tiempo real.

## 4. Resultados y Análisis

### Flujo de Datos de "Tracker App" a "Tracker Dashboard"


### Evaluación de SNMP


## 5. Retos y Soluciones

### Desafíos Técnicos
## Problemas Encontrados Durante la Configuración

### Configuración del DHCP y DNS Server

Durante la configuración del **DHCP** y del **DNS Server**, surgieron varios errores que dificultaron el proceso de implementación. A pesar de seguir la configuración estándar, se presentaron problemas relacionados con la asignación de direcciones IP dinámicas y la resolución de nombres en la red. Estos errores requirieron ajustes adicionales en los parámetros del servidor y en la configuración de las interfaces, lo que generó un retraso en la correcta operación de estos servicios.

### Configuración de la VPN IPsec

En cuanto a la **VPN IPsec**, uno de los principales desafíos fue la confusión que ocurrió al momento de introducir los primeros comandos de configuración. Hubo un problema de compatibilidad de versiones entre los dispositivos, lo que impidió que los comandos fueran interpretados correctamente en las primeras pruebas. Este problema se resolvió después de revisar la versión del software y realizar ajustes en los comandos, lo que permitió que la configuración del túnel IPsec fuera exitosa.


### Soluciones Implementadas
## Soluciones Implementadas

### Soluciones para el DHCP y DNS Server

Para solucionar los errores que surgieron durante la configuración del **DHCP** y el **DNS Server**, implementamos varias medidas correctivas. Primero, revisamos las configuraciones de las interfaces de red y las subredes asignadas a los servidores. Se realizaron ajustes en la **configuración de alcance del DHCP**, asegurándonos de que las direcciones IP dinámicas no se solaparan con las estáticas ya asignadas a otros dispositivos de la red.

En cuanto al **DNS Server**, verificamos que las configuraciones de reenvío de solicitudes DNS estuvieran correctas. Después de realizar ajustes en la configuración de los servidores DNS primarios y secundarios, además de reiniciar los servicios, el servidor comenzó a resolver correctamente los nombres de dominio en la red.

### Soluciones para la Configuración de la VPN IPsec

En cuanto al problema de compatibilidad de versiones en la configuración de la **VPN IPsec**, la solución consistió en realizar una verificación exhaustiva de la versión de **Cisco IOS** utilizada en los dispositivos. Tras identificar que algunos comandos no eran compatibles con la versión instalada, actualizamos el software de los dispositivos involucrados.

Además, ajustamos la configuración de **ISAKMP** y **IPsec** para que fueran compatibles con las versiones más antiguas de **Cisco IOS**. Este ajuste permitió que los comandos fueran interpretados correctamente y, finalmente, el túnel IPsec se estableció sin más problemas. También, se revisaron los parámetros de cifrado y autenticación para asegurarnos de que estuvieran alineados con las mejores prácticas de seguridad.


## 6. Conclusiones y Recomendaciones

### Recomendaciones


## 7. Contribuciones del Equipo

Cada miembro del equipo participó activamente en el diseño y la implementación de la red, con roles definidos en la configuración de la topología, la implementación de la VPN y el desarrollo de la solución de seguimiento remoto. Las actividades de cada miembro fueron las siguientes:



## 8. Referencias
[1]Jonathan Cortes, "Configuración para IPv6 - OSPFv3," *YouTube*, 7 julio 2014. [Video]. Disponible en: https://youtu.be/2tLgFSYBpok?si=u6ZuiTG-uNRj_d8
[2]Networking Academy, "IPSec Site to Site VPN Tunnel Configuration on Packettracer | Networking Academy | #ipsec | #tunnel," *YouTube*, hace 2 años. [Video]. Disponible en: https://youtu.be/eBo1eujuDM0?si=K9a4TlzA1H-vSS0F


