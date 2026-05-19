Documentación Técnica del Proyecto de Infraestructura de Redes

1. Introducción

El presente documento describe el proceso de diseño, implementación, configuración y validación de una infraestructura de red orientada a la segmentación segura de servicios y administración centralizada. La documentación reúne los aspectos técnicos desarrollados durante el proyecto, incluyendo direccionamiento IP, servicios de red, control de acceso, virtualización y mecanismos de autenticación.

Asimismo, se presentan las pruebas realizadas para verificar el funcionamiento de la topología, los retos encontrados durante el desarrollo y las conclusiones obtenidas a partir de la implementación.


2. Objetivos

Objetivo General:

Diseñar e implementar una infraestructura de red segura y funcional que permita la segmentación de servicios, el control de acceso y la administración centralizada de usuarios y recursos.

Objetivos Específicos

Diseñar una topología de red segmentada mediante LAN, DMZ y zonas internas.
Configurar direccionamiento IP utilizando subneteo VLSM.
Implementar servicios de red como DNS, HTTP/HTTPS, FTP y SMB.
Configurar mecanismos de control perimetral mediante firewall y reglas de acceso.
Implementar autenticación centralizada utilizando Active Directory o LDAP.
Verificar el correcto funcionamiento de los servicios y políticas de seguridad.


3. Síntesis de la Metodología
Planeación y Diseño

Durante la fase inicial del proyecto se definieron los requerimientos funcionales y de seguridad de la infraestructura. Posteriormente se realizó el diseño lógico de la topología de red, estableciendo las zonas de seguridad necesarias:
LAN de usuarios.
Zona DMZ.
Zona de servidores internos.
Segmento de administración.

También se estableció el esquema de direccionamiento IP utilizando el estándar RFC 1918 y técnicas de subneteo VLSM para optimizar el uso de direcciones.
Montaje de la Infraestructura
Se procedió a crear las máquinas virtuales y redes virtuales necesarias utilizando un hipervisor. Cada equipo fue configurado según su rol dentro de la topología:
Firewall.
Servidor DNS.
Servidor web.
Servidor de archivos.
Controlador de dominio.
Equipos cliente.

-Configuración de Servicios

Posteriormente se configuraron los diferentes servicios de red:
NAT y reglas de firewall.
Resolución DNS.
Servicio web HTTP/HTTPS.
Compartición de archivos SMB.
Servicio FTP.
Políticas de grupo (GPO).
Filtrado de contenido mediante proxy.

-Verificación y Validación

Finalmente se realizaron pruebas de conectividad, acceso a servicios, autenticación y filtrado de tráfico para validar el correcto funcionamiento de toda la infraestructura.


5. Diseño de la Infraestructura

IMAGEN
Descripción General:

La infraestructura fue diseñada con una arquitectura segmentada orientada a mejorar la seguridad y administración de los servicios.
Las principales zonas implementadas fueron:

ZONA                                  Función
-LAN                                  -Red de usuarios internos
-DMZ                                  -Publicación de servicios accesibles 
                                      externamente
-Servidores internos                  -Servicios críticos no expuestos a
                                      Internet
-Administración                       -Gestión de monitoreo de dispositivos


-Segmentación de Redes y Zonas de Seguridad

LAN

Una LAN (Local Área Network) es una red local que conecta dispositivos dentro 
de una ubicación específica como oficinas, hogares o edificios.

DMZ

La DMZ (Zona Desmilitarizada) es un segmento de red ubicado entre la red interna y redes externas. Permite publicar servicios sin exponer directamente la red privada.

Zona de Servidores Internos

Corresponde al segmento donde se alojan servicios críticos que no deben ser accesibles desde Internet.

Principio de Mínimo Privilegio

Se aplicó el principio de mínimo privilegio para restringir el acceso únicamente a los recursos necesarios para cada usuario o servicio.

-Firewall y Control de Tráfico

El firewall fue configurado para controlar el tráfico entre las diferentes zonas de seguridad.

Funciones implementadas
Filtrado de paquetes.
Reglas de acceso por puerto.
NAT.
Restricción entre segmentos.
Protección perimetral.

Puertos utilizados

Servicio               Puerto               Protocolo

SSH                    22                   TCP
HTTP                   80                   TCP
HTTPS                  443                  TCP
RDP                    3389                 TCP
DNS                    53                   TCP/UDP
FTP                    21                   TCP
SMB                    445                  TCP


6. Direccionamiento IP


El direccionamiento privado utilizado en el proyecto se basó en los rangos definidos por la RFC 1918:


Clase                           Rango
Clase A                         10.0.0.0/8
Clase B                         172.16.0.0/12
Clase C                         192.168.0.0/16


NAT

Se configuró NAT (Network Address Translation) para permitir que múltiples equipos internos pudieran acceder a redes externas utilizando una dirección pública.

Funciones principales:

Conservación de direcciones IP públicas.
Ocultamiento de direcciones internas.
Acceso controlado a Internet.


7. Servicios Implementados
DNS

El servicio DNS fue configurado para resolver nombres internos dentro de la infraestructura.

Verificaciones realizadas
Resolución de nombres.
Resolución inversa.
Acceso mediante nombres de host.


IMAGEN EVIDENCIA

Servicio Web HTTP/HTTPS

Se implementó un servidor web accesible desde la red interna y/o DMZ.

Configuraciones realizadas
Certificado HTTPS.
Redirección HTTP → HTTPS.
Restricciones de acceso.
Verificaciones
Acceso desde clientes.
Validación de cifrado HTTPS.
Disponibilidad del servicio.

FTP y SMB
FTP

Servicio utilizado para transferencia de archivos.

SMB

Servicio utilizado para compartición de archivos y carpetas dentro de la red Windows.
Diferencias

Característica               FTP                            SMB
Función principal            transferencia de archivos      Compartición de 
                                                            recursos
Seguridad                    Baja sin cifrado               Integración con 
                                                            autenticación
Uso típico                   Transferencia remota           Red local

-Proxy y Filtrado de Contenido

Se implementó un proxy basado en Squid para controlar el acceso a contenido web.

Funciones implementadas
Filtrado por categorías.
Restricción de páginas web.
Monitoreo de navegación.
Control de acceso por usuarios.

