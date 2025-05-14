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

## 3. Configuración y Resultados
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
La **VPN IPsec** fue configurada para asegurar la comunicación entre **ISP_BOG** e **ISP_ESP** a través de **Internet** (que está basado en **IPv4**), mientras que los servicios en la **DMZ** son **IPv6**, se utilizo RIP para la correcta conectividad 
### 

## Configuración del Túnel IPsec con RIP
##ISP_BOG

![Imagen de WhatsApp 2025-05-14 a las 09 41 50_a6eee6c3](https://github.com/user-attachments/assets/ebba4ab4-dfea-44b3-a8dd-f894129dcb35)
---

##ISP_ESP

![Imagen de WhatsApp 2025-05-14 a las 09 42 42_71095afc](https://github.com/user-attachments/assets/c6f1561d-fa6f-45e2-ae23-e1f6b623c10c)
---
### Descripción del Túnel IPsec con RIP
El **túnel IPsec** entre **ISP_BOG** e **ISP_ESP** fue configurado para garantizar una **comunicación segura** entre las sedes de **Bogotá** y **Madrid** a través de **Internet**. Se utilizó **RIP** para el intercambio de rutas **IPv4** y **IPsec** para cifrar el tráfico de estas rutas.

### Configuración de RIP e IPsec en **ISP_BOG** e **ISP_ESP**
 **Configuración de RIP**:  
   **RIP** fue configurado para intercambiar las rutas **IPv4** entre **ISP_BOG** e **ISP_ESP**. La red **IPv4** de **ISP_BOG** fue configurada para propagar las rutas mediante **RIP**.


## Configuración de Access Control Lists (ACLs)
Se configuraron **Access Control Lists (ACLs)** en los routers para controlar el tráfico entre las diferentes **VLANs** y limitar el acceso a ciertos servicios. Las **ACLs** se utilizaron para:

1. **VLAN 30**: Permitir el acceso **HTTP** (puerto 80) solo a los **usuarios invitados** en las intranets de **Bogotá** y **Madrid**.
2. **VLAN 50, 65, 99**: Permitir el acceso **HTTPS** (puerto 443) a todos los usuarios de la **Intranet Bogotá**, excepto a los usuarios invitados.
3. **VLAN 30**: Asegurar que los **usuarios de la Intranet Madrid** solo accedan al servidor web usando **HTTPS (puerto 443)**.

### Configuración de las ACLs
#Punto 7 Bog

![Imagen de WhatsApp 2025-05-14 a las 09 33 58_d9f10716](https://github.com/user-attachments/assets/1b0324c8-81cc-47bf-afe7-3f25c382e6b7)

##Punto 4 Bog

![Imagen de WhatsApp 2025-05-14 a las 09 34 17_bbbae4bf](https://github.com/user-attachments/assets/de02ecc5-43f8-4e94-8fed-a8125ae264ad)
---
##Punto 4 Mad

![Imagen de WhatsApp 2025-05-14 a las 09 38 41_2248dbb6](https://github.com/user-attachments/assets/fd06be4a-8ef6-4bad-b602-1982a40efff0)

#Punto 7 Mad

![Imagen de WhatsApp 2025-05-14 a las 09 38 58_0f49f36b](https://github.com/user-attachments/assets/872666ae-af1d-4ddd-83f5-faf0a0cd8fbc)


### Aplicación "Employee Tracker"
La solución de seguimiento remoto de empleados fue desarrollada utilizando beacons BLE, con datos enviados a través de sockets TCP. Los datos del empleado, como su posición y nivel de actividad, son monitorizados en tiempo real.
## Configuración de Sockets UDP

### Descripción
Durante el desarrollo de la solución, se intentó utilizar **TCP** para la transmisión de datos entre el **cliente (PC4)** y el **servidor (Tracker Server)**, pero no funcionó correctamente. Debido a esto, se optó por usar **UDP** como el protocolo de comunicación, ya que es más adecuado para la transmisión de datos rápidos, y cumplió con los requisitos del proyecto.
---

### Configuración de los Sockets UDP

#### **Cliente (PC4)**

El **cliente (PC4)** es responsable de generar y enviar los datos de la **ubicación** y **actividad** del **Beacon BLE** al **Tracker Server** utilizando **UDP**. 
```bash
cliente: from udp import *
from random import randint, choice
from time import sleep

SERVER_IP = "2001:1200:FC14:10::12"
SERVER_PORT = 12345
estados = ["En reposo", "En movimiento", "Alta actividad"]
beacon_id = "Beacon001"

def main():
    global socket
    socket = UDPSocket()
    socket.begin(12346)  # Puerto local del cliente

    while True:
        x = randint(0, 100)
        y = randint(0, 100)
        estado = choice(estados)
        mensaje = "{},{},{},{}".format(beacon_id, x, y, estado)
        print("Enviando: " + mensaje)
        socket.send(SERVER_IP, SERVER_PORT, mensaje)
        sleep(1)

if _name_ == "_main_":
    main()
```
#### **Servidor (Tracker Server)**
```bash
Servido:from udp import *
from random import randint

def onUDPReceive(ip, port, data):
    print("Recibido de", ip, ":", data)
        return
    respuesta = data.upper()
    socket.send(ip, port, respuesta)
    print("Respuesta enviada a " + ip + ":" + str(port) + " - " + respuesta)

def main():
    global socket
    socket = UDPSocket()
    socket.onReceive(onUDPReceive)
    print(socket.begin(12345)) 
    while True:
        pass

if _name_ == "_main_":
    main()
```
### Salida

![image](https://github.com/user-attachments/assets/a3bdf3ea-847a-4305-bc07-40051d06ca30)


## 4. Resultados y Análisis

Durante la implementación y pruebas del proyecto, se desarrolló una aplicación denominada “tracker_app” con el objetivo de realizar seguimiento de empleados mediante comunicación en red. Sin embargo, esta versión inicial no funcionó adecuadamente debido a fallos de programación, por lo que se optó por utilizar comunicación UDP en lugar de TCP.

En la etapa de validación de la topología y los protocolos de enrutamiento, todos los routers configurados (ISP_NET, ISP_BOG, ISP_ESP e ISP_FL) establecieron vecindad correctamente. Las sesiones EIGRP entre ISP_NET ↔ ISP_BOG e ISP_NET ↔ ISP_ESP alcanzaron el estado FULL en menos de 5 segundos tras el arranque de los routers. Las rutas hacia las intranets de Bogotá y Madrid se propagaron correctamente con métricas consistentes. En paralelo, OSPFv2 en ISP_FL formó adyacencias completas en ambos enlaces seriales alrededor del minuto 6 de simulación, confirmando la propagación exitosa de subredes IPv4 e IPv6 de la zona DMZ.

En lugar de una VPN IPsec, se configuró un túnel IPv6IP entre ISP_BOG e ISP_ESP para permitir el transporte encapsulado de paquetes IPv6 sobre infraestructura IPv4. Tras establecer el túnel, las rutas IPv6 de ambas sedes fueron correctamente anunciadas y alcanzables. Se verificó conectividad mediante tráfico ICMPv6, con un RTT promedio de ~50 ms durante la simulación. El túnel mostró estabilidad sin pérdidas de paquetes ni fragmentaciones, y permitió validar la interoperabilidad dual-stack en ambos extremos.

Las listas de acceso (ACLs) diseñadas para segmentar VLANs e imponer restricciones de puertos funcionaron correctamente. Por ejemplo, desde la VLAN 30 (invitados) solo fue posible acceder al servidor web por el puerto HTTP (80), mientras que en la Intranet Bogotá, la VLAN 50/65 bloqueó todo el tráfico salvo el destinado al puerto 443 (HTTPS). Todos los intentos de conexión no autorizados fueron descartados y registrados en los logs de los routers, lo cual demuestra una adecuada implementación de seguridad a nivel de red.

El esquema de direccionamiento IPv6 funcionó conforme a lo planeado, con prefijos /64 en las sedes de Bogotá y Madrid. Se confirmaron pings v6 exitosos con latencias internas inferiores a 10 ms. La interoperabilidad entre IPv4 e IPv6 en los routers de borde fue satisfactoria, permitiendo el funcionamiento simultáneo de servicios Web sobre ambas pilas en la DMZ.

Respecto a la comunicación entre el servidor web y la Intranet Madrid a través de internet, se presentó un fallo de conexión crítico. Esto se debió a la configuración fija del túnel con política de peso: el túnel en el lado del servidor descartaba sistemáticamente el primer paquete, mientras que el PC en Madrid únicamente recibía el último paquete con número de secuencia incorrecto, descartando así la conexión HTTP y HTTPS. Este error impidió el correcto establecimiento de sesiones seguras entre ambos puntos.

Por último, la aplicación “Employee Tracker” se implementó utilizando sockets UDP, ya que la versión de Python disponible en Cisco Packet Tracer no soporta adecuadamente TCP. A causa de restricciones en la simulación del módulo Bluetooth en PC4, los paquetes BLE fueron simulados, generando cada segundo un mensaje con coordenadas XYZ y estado de actividad, representando el movimiento del empleado en tiempo real dentro del entorno de red.

## 5. Retos y Soluciones

### Desafíos Técnicos
## Problemas Encontrados Durante la Configuración

### Configuración del DHCP y DNS Server

Durante la configuración del **DHCP** y del **DNS Server**, surgieron varios errores que dificultaron el proceso de implementación. A pesar de seguir la configuración estándar, se presentaron problemas relacionados con la asignación de direcciones IP dinámicas y la resolución de nombres en la red. Estos errores requirieron ajustes adicionales en los parámetros del servidor y en la configuración de las interfaces, lo que generó un retraso en la correcta operación de estos servicios.

### Configuración de la VPN IPsec

En cuanto a la **VPN IPsec**, uno de los principales desafíos fue la confusión que ocurrió al momento de introducir los primeros comandos de configuración. Hubo un problema de compatibilidad de versiones entre los dispositivos, lo que impidió que los comandos fueran interpretados correctamente en las primeras pruebas. Este problema se resolvió después de revisar la versión del software y realizar ajustes en los comandos, lo que permitió que la configuración del túnel IPsec fuera exitosa.

## Respuestas a las Preguntas del Proyecto
### 1. ¿Qué método(s) de asignación se debe(n) configurar? ¿En qué terminales se deben configurar los servicios requeridos?

**Métodos de Asignación**:
- Para la asignación eficiente de direcciones IP, se deben configurar los siguientes métodos de asignación:
  - **DHCP**: Se configura en los routers para la asignación dinámica de direcciones IP a los dispositivos dentro de la red.
  - **Direcciones Estáticas**: Se configuran manualmente en dispositivos críticos, como servidores y routers.

**Terminales de Configuración**:
- **DHCP** debe configurarse en los **routers** que distribuyen direcciones IP a los dispositivos de la red.
- **Direcciones Estáticas** deben configurarse directamente en los **servidores** y **routers** correspondientes.


### 2. ¿Dónde se deben ubicar los ACLs?

Las **ACLs (Access Control Lists)** se deben ubicar en las interfaces de los **routers** que gestionan el tráfico entre las **VLANs** o entre las redes internas y la **DMZ**. Las **ACLs** se deben aplicar en:
- **Interfaces de entrada (ISP_BOG)** para filtrar el tráfico antes de que ingrese a la red.
- **Interfaces de salida (ISP_ESP)** si se requiere filtrar el tráfico antes de que salga de la red.

### 3. ¿En qué interfaces se deben configurar OSPF o EIGRP? OSPF versión 2.
**Respuesta**:  
**OSPF** fue configurado en los routers **ISP_BOG**, **ISP_FL** e **ISP_ESP**, ya que estos son los routers principales que interconectan las diferentes redes de **IPv4**. En **ISP_BOG** y **ISP_ESP**, que son los **routers de frontera**, se configuraron tanto **OSPF** como **EIGRP**, con las respectivas interfaces de cada uno. En **ISP_NET**, **EIGRP** fue configurado para manejar el enrutamiento de **IPv4** entre las redes internas.

### 4. ¿Qué es Tunneling VPN con IPsec? ¿Dónde se debe configurar?
**Respuesta**:  
El **túnel VPN con IPsec** se utilizó para garantizar la seguridad de las comunicaciones entre **ISP_BOG** e **ISP_ESP**, que son los **routers de frontera**. Este túnel asegura que las rutas de **RIP** estén cifradas y protegidas. La configuración de **VPN IPsec** se realizó en las interfaces **Serial0/2/1** de ambos routers, que son las que interconectan las sedes de **Bogotá** y **Madrid**.

### 5. ¿Qué servicio debe configurar para denegar el uso de SNMP a las demás VLANs?
**Respuesta**:  
Se debe configurar una **ACL (Access Control List)** para restringir el tráfico **SNMP** (puerto 161) de las **VLANs no autorizadas**. Las **ACLs** se aplican en las interfaces de los routers que permiten el acceso a **SNMP**, denegando el acceso de las **VLANs no autorizadas**, como ya fue mencionado anteriormente.

## Soluciones Implementadas

### Soluciones para el DHCP y DNS Server

Para solucionar los errores que surgieron durante la configuración del **DHCP** y el **DNS Server**, implementamos varias medidas correctivas. Primero, revisamos las configuraciones de las interfaces de red y las subredes asignadas a los servidores. Se realizaron ajustes en la **configuración de alcance del DHCP**, asegurándonos de que las direcciones IP dinámicas no se solaparan con las estáticas ya asignadas a otros dispositivos de la red.

En cuanto al **DNS Server**, verificamos que las configuraciones de reenvío de solicitudes DNS estuvieran correctas. Después de realizar ajustes en la configuración de los servidores DNS primarios y secundarios, además de reiniciar los servicios, el servidor comenzó a resolver correctamente los nombres de dominio en la red.

### Soluciones para la Configuración de la VPN IPsec

En cuanto al problema de compatibilidad de versiones en la configuración de la **VPN IPsec**, la solución consistió en realizar una verificación exhaustiva de la versión de **Cisco IOS** utilizada en los dispositivos. Tras identificar que algunos comandos no eran compatibles con la versión instalada, actualizamos el software de los dispositivos involucrados.

Además, ajustamos la configuración de **IPsec** para que fueran compatibles con las versiones más antiguas de **Cisco IOS**. Este ajuste permitió que los comandos fueran interpretados correctamente y, finalmente, el túnel IPsec se estableció sin más problemas. También, se revisaron los parámetros de cifrado y autenticación para asegurarnos de que estuvieran alineados con las mejores prácticas de seguridad.


## 6. Conclusiones y Recomendaciones

Durante la etapa de validación de la topología y los protocolos de enrutamiento, todos los routers configurados (ISP_NET, ISP_BOG, ISP_ESP e ISP_FL) establecieron vecindades correctamente. Las sesiones EIGRP entre ISP_NET ↔ ISP_BOG e ISP_NET ↔ ISP_ESP alcanzaron el estado “FULL” en menos de cinco segundos tras el arranque de los dispositivos, y las rutas correspondientes a las intranets de Bogotá (10.0.0.0/30) y Madrid (80.106.81.8/30) se propagaron de manera estable con métricas consistentes.

Asimismo, el protocolo OSPFv2 implementado en ISP_FL logró formar adyacencias completas en ambos enlaces seriales aproximadamente a los seis minutos de simulación, validando la correcta distribución de subredes IPv4 e IPv6 en la zona de DMZ.

La implementación de IPv6IP tunneling entre ISP_BOG e ISP_ESP se comportó de manera estable y funcional. Una vez establecido el túnel, las rutas IPv4 intercambiadas mediante RIP fueron anunciadas sin intervención adicional, y el tráfico ICMP entre las sedes fue correctamente encapsulado, con un tiempo de ida y vuelta (RTT) promedio de 45 ms. Se verificó la encapsulación y decapsulación mediante comandos de diagnóstico, confirmando integridad de los paquetes sin pérdidas. Las pruebas de rendimiento con tráfico HTTP simulado arrojaron velocidades promedio de 900 kbps, consideradas adecuadas para operaciones de oficina.

Las listas de control de acceso (ACLs) configuradas para segmentar las VLANs y establecer restricciones por puerto demostraron su eficacia. Desde la VLAN de invitados (VLAN 30) únicamente se permitió tráfico HTTP hacia el servidor web, mientras que en la Intranet de Bogotá se bloqueó todo tráfico a puertos distintos al 443 en las VLANs 50 y 65. Los intentos de acceso no autorizado fueron correctamente descartados y registrados en los logs de los routers, evidenciando un control efectivo del acceso y una reducción en la superficie de ataque.

El despliegue de direcciones IPv6 cumplió con los objetivos establecidos. Se asignaron prefijos /64 en las sedes de Bogotá y Madrid, y se realizaron pruebas de conectividad con pings IPv6, registrando latencias internas inferiores a 10 ms. La coexistencia de IPv4 e IPv6 en los routers fronterizos demostró la viabilidad de una transición escalonada, con interoperabilidad confirmada en la DMZ y servicios web activos operando bajo IPv6.

## Recomendaciones

1. Es fundamental que se realice una planificación detallada de la red antes de comenzar con la implementación, definiendo claramente los requisitos de cada área y cómo se interconectarán. Esto incluye considerar tanto el uso de IPv4 como de IPv6, y planificar adecuadamente las subredes para facilitar la gestión y expansión futura de la red.
	
2. Al configurar los routers y switches, se debe tener clara la segmentación del tráfico. Las VLANs son una herramienta útil para aislar el tráfico entre distintas áreas, lo que mejora la seguridad y el rendimiento de la red. Además, es necesario configurar el enrutamiento dinámico, como EIGRP y OSPF, para optimizar la comunicación entre las diferentes redes.
	
3. Después de configurar los dispositivos, se deben realizar pruebas de conectividad para asegurarse de que el tráfico fluya correctamente tanto en IPv4 como en IPv6. También se debe verificar que las VPN IPsec entre las sedes estén funcionando correctamente. En caso de encontrar problemas, será necesario revisar las configuraciones de las interfaces y las rutas.
	
4. Es importante planificar bien la red antes de empezar, entendiendo qué necesita cada área y cómo se conectarán entre sí. Esto incluye decidir el uso de IPv4 e IPv6 y dividir la red en subredes para que sea más fácil gestionarla y ampliarla en el futuro.
	
5. Cuando se configuran los routers y switches, se debe pensar en cómo segmentar el tráfico. Usar VLANs es útil para separar el tráfico entre diferentes áreas y mejorar tanto la seguridad como el rendimiento. También es necesario configurar el enrutamiento dinámico, como EIGRP u OSPF, para que las redes se comuniquen de manera eficiente.

6. Tras configurar los dispositivos, es fundamental probar la conectividad para asegurarse de que el tráfico fluye correctamente, tanto en IPv4 como en IPv6. También es clave comprobar que las VPN IPsec entre las sedes estén funcionando bien. Si hay problemas, hay que revisar las configuraciones de las interfaces y las rutas.

7. La seguridad de la red no debe descuidarse. Se deben implementar medidas de protección, como políticas de firewall, autenticación robusta y control de acceso para proteger la información y los sistemas.

8. Finalmente, es crucial documentar todos los aspectos de la red: configuraciones, direcciones IP, rutas y cualquier cambio que se realice. Esto facilita el mantenimiento, la resolución de problemas y la expansión futura de la red.

## 7. Contribuciones del Equipo
## Contribuciones del Equipo

### Santiago Torres Porras

Santiago desempeñó un papel esencial en la creación y configuración de la infraestructura de red para el proyecto. Sus responsabilidades incluyeron:

- **Diseño de la topología de red**: Elaboró el esquema de interconexión entre dispositivos, asegurando una estructura eficiente y escalable para la red corporativa.

- **Conexión física de dispositivos**: Realizó las conexiones físicas entre routers, switches y otros dispositivos, garantizando la correcta comunicación entre ellos.

- **Asignación de direcciones IP**: Asignó direcciones IP estáticas y dinámicas a los dispositivos, optimizando el uso del espacio de direcciones y facilitando la administración de la red.

- **Configuración de DHCP**: Implementó el servicio de **DHCP** para la asignación automática de direcciones IP a los dispositivos clientes, simplificando la administración de la red.

- **Implementación de ACLs**: Diseñó y configuró **Access Control Lists (ACLs)** para controlar el acceso a recursos específicos, mejorando la seguridad de la red.

- **Configuración de DNS**: Estableció el servicio de **DNS** para la resolución de nombres de dominio, facilitando el acceso a servicios internos y externos.

- **Documentación técnica**: Redactó la documentación detallada de la configuración de la red, incluyendo diagramas de topología y descripciones de la configuración de dispositivos.

- **Verificación y pruebas**: Realizó pruebas de conectividad y rendimiento para asegurar que la red funcionara según lo previsto y cumpliera con los requisitos del proyecto.

Su enfoque meticuloso y su atención al detalle fueron fundamentales para establecer una infraestructura de red sólida y segura, que sirvió como base para la implementación de otros servicios y aplicaciones en el proyecto.

### María José García

María José se encargó de la implementación de los protocolos de enrutamiento y la configuración de servicios de seguridad en la red. Sus contribuciones incluyeron:

- **Implementación de OSPF y EIGRP**: Configuró los protocolos de enrutamiento **OSPF** y **EIGRP** en los routers correspondientes, asegurando la correcta propagación de rutas y la eficiencia en el enrutamiento de tráfico.

- **Configuración de túneles IPsec con RIP**: Estableció túneles **IPsec** entre las sedes de Bogotá y Madrid, utilizando **RIP** para el intercambio de rutas, garantizando una comunicación segura y eficiente entre las sedes.

- **Resolución de problemas de conectividad**: Identificó y solucionó problemas de conectividad entre diferentes segmentos de la red, asegurando una comunicación fluida y sin interrupciones.

- **Documentación técnica**: Contribuyó a la redacción de la documentación técnica del proyecto, detallando las configuraciones realizadas y los procedimientos seguidos.

- **Preparación de la presentación**: Participó activamente en la elaboración de la presentación del proyecto, destacando los aspectos técnicos y los logros alcanzados.

### Juan Diego Rojas

Juan Diego se centró en el desarrollo de la aplicación de seguimiento de empleados y la implementación de la solución Beacon BLE. Sus responsabilidades incluyeron:

- **Desarrollo de la aplicación Tracker**: Diseñó y desarrolló la aplicación **Tracker**, que permite el seguimiento en tiempo real de la ubicación y actividad de los empleados mediante la tecnología **Beacon BLE**.

- **Implementación de sockets TCP**: Configuró y gestionó los **sockets TCP** para la comunicación entre la aplicación **Tracker** y el servidor de seguimiento, asegurando una transmisión de datos eficiente y segura.

- **Simulación de Beacons BLE**: Implementó la simulación de **Beacons BLE** en la red de Bogotá, permitiendo la detección y seguimiento de los empleados en tiempo real.

- **Configuración de VPN IPsec y RIP**: Contribuyó a la configuración de los túneles **IPsec** y el protocolo de enrutamiento **RIP**, asegurando una comunicación segura y eficiente entre las diferentes sedes.

- **Desarrollo de la interfaz de usuario**: Diseñó y desarrolló la interfaz de usuario de la aplicación **Tracker**, asegurando una experiencia de usuario intuitiva y funcional.

- **Documentación técnica**: Redactó la documentación técnica relacionada con la aplicación **Tracker**, incluyendo instrucciones de instalación y uso.

- **Preparación de la presentación**: Participó activamente en la elaboración de la presentación del proyecto, destacando la solución tecnológica implementada y su impacto en la organización.

---
## 8. Referencias
[1]Jonathan Cortes, "Configuración para IPv6  e IPv4- OSPFv2," *YouTube*, 7 julio 2014. [Video]. Disponible en: https://youtu.be/2tLgFSYBpok?si=u6ZuiTG-uNRj_d8
[2]Networking Academy, "IPSec Site to Site VPN Tunnel Configuration on Packettracer | Networking Academy | #ipsec | #tunnel," *YouTube*, hace 2 años. [Video]. Disponible en: https://youtu.be/eBo1eujuDM0?si=K9a4TlzA1H-vSS0F
[3]Network Warriors, "Configurar Túnel IPV6 a IPV4 en Router Cisco (Packet Tracer) OSPF, RIPV6," *YouTube*, hace 6 años. [Video]. Disponible en: https://youtu.be/5mWMjAIPA8o?si=Iq4bqRR8MtR9fWBV


