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
Beneficios de las Direcciones Privadas
Conservación de IP públicas.
Mayor seguridad.
Organización de redes internas.
Reducción de costos.
Subneteo VLSM

VLSM (Variable Length Subnet Mask) es una técnica de subneteo que permite utilizar diferentes máscaras de subred según la cantidad de hosts requeridos.

Ventajas de VLSM
Optimización de direcciones IP.
Reducción de desperdicio.
Mayor flexibilidad.
Mejor organización de segmentos.
NAT (Network Address Translation)

NAT permite traducir direcciones IP privadas hacia una dirección pública.

Funciones de NAT
Conservación de direcciones públicas.
Acceso a Internet.
Ocultamiento de direcciones internas.
Protección adicional.
Tipos de NAT
NAT estático.
NAT dinámico.
PAT (Port Address Translation).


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

8. Autenticación Centralizada
Active Directory

¿Qué es Active Directory?
Active Directory es un servicio de directorio desarrollado por Microsoft que permite administrar usuarios, grupos, equipos y políticas dentro de un dominio.
Se configuró un dominio Windows mediante Active Directory para centralizar la administración de usuarios y equipos.

Funcionalidades implementadas
Creación de usuarios.
Administración de grupos.
Control centralizado.
Aplicación de políticas.

GPOs

Las políticas de grupo (GPO) fueron utilizadas para aplicar configuraciones específicas a usuarios y equipos según su rol.

Ejemplos de políticas aplicadas
Restricción de acceso al panel de control.
Configuración automática de proxy.
Políticas de contraseña.
Restricciones de ejecución.

LDAP

Como alternativa open source, LDAP permite centralizar autenticación y administración de directorios.

Dominio Windows

Un dominio es una estructura lógica que centraliza la autenticación y administración de equipos y usuarios.

Beneficios del Dominio
Administración centralizada.
Mayor control.
Aplicación de políticas.
Seguridad unificada.

9.Servicio Web HTTP y HTTPS
HTTP

HTTP es un protocolo utilizado para la transferencia de páginas web.

La información viaja sin cifrado.

HTTPS

HTTPS es la versión segura de HTTP.

Utiliza cifrado SSL/TLS para proteger la información transmitida.

Beneficios de HTTPS
Protección de datos.
Cifrado de información.
Integridad de comunicaciones.
Mayor seguridad.
Configuraciones Realizadas
Certificados HTTPS.
Redirección HTTP → HTTPS.
Restricciones de acceso.
Publicación del servicio.
Verificaciones
Acceso desde clientes.
Validación de certificados.
Disponibilidad del sitio web.
Correcto cifrado de comunicaciones.

10. LDAP

LDAP (Lightweight Directory Access Protocol) es un protocolo utilizado para acceder y administrar servicios de directorio.

Es considerado una alternativa open source a Active Directory.

Funciones de LDAP
Autenticación.
Gestión de usuarios.
Administración de directorios.
Centralización de accesos.
Ventajas de LDAP
Código abierto.
Compatibilidad multiplataforma.
Flexibilidad.
Integración con múltiples servicios.


11. Virtualización
-Hipervisor

Se utilizó un hipervisor para crear las máquinas virtuales necesarias para la infraestructura.

Tipos de Hipervisor

Tipo                        Características
Tipo 1                      Ejecuta directamente sobre hardware
Tipo 2                      Ejecuta sobre un sistema operativo anfitrión

Redes Virtuales

Red Interna
Permite comunicación únicamente entre máquinas virtuales.

Bridged
Permite que las máquinas virtuales se conecten directamente a la red física.

12. Redes Virtuales
Red Interna

Permite comunicación únicamente entre máquinas virtuales.

No existe acceso directo hacia la red física.

Bridged

Permite que las máquinas virtuales se conecten directamente a la red física.

Cada máquina obtiene acceso como si fuera un equipo independiente.

NAT Virtual

Permite que las máquinas virtuales accedan a Internet utilizando la conexión del host.

13. Seguridad Implementada
Medidas de Seguridad Aplicadas
Segmentación de redes.
Uso de firewall.
Restricción de puertos.
Políticas de acceso.
HTTPS.
Autenticación centralizada.
Filtrado web.
Aplicación de GPOs.
Objetivos de Seguridad
Protección de información.
Control de acceso.
Prevención de ataques.
Reducción de vulnerabilidades.
Monitoreo de actividad.

1. Resultados de Configuración y Verificación
1.Respuestas a las Preguntas Guía

1. Retos Presentados y Soluciones

Reto                                            Solución Aplicada
-Problemas de conectividad entre segmentos      -Verificación de rutas y reglas                                           
                                                de firewall.
-Errores de resolución DNS                      -Reconfiguración de zonas y 
                                                registros.
-Problemas de acceso HTTPS                      -Instalación y validación de 
                                                certificados.
-Restricciones incorrectas en GPO               - Ajuste de políticas y 
                                                permisos
-Problemas de virtualización                    -Reconfiguración de adaptadores 
                                                de red.

1. Conclusiones