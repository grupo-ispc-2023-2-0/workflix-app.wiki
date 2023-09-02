### </div><br /><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial,sans-serif;color:#365f91;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"></span></p><br /><br /><br /><br /></b>Especificación de requisitos de software

##  Proyecto: Workflix Aplicación Móvil

2do Cuatrimestre TSDWAD - ISPC

2023

***



### Ficha del documento


| Fecha | Revisión | Autor | Referencias de cambios |
| ---- | ---- | ---- | ---- |
| 2023/09/05 | ALVAREZ, Natalia Beatriz; DELGADO, Marcelo; DÍAZ, Yandira; GIMÉNEZ, Diego Fabián; GÓMEZ, Mariela Beatriz; LÓPEZ, Erick; LORENTI, Valentino; TRONCOSO, Braian |  | Se comienza con la construcción de la documentación. Se redactan historias de usuarios | 








### Contenido
* FICHA DEL DOCUMENTO
* CONTENIDO
* 1	INTRODUCCIÓN
* 1.1	Propósito
* 1.2	Alcance
* 1.3	Personal involucrado
* 1.4	Definiciones, acrónimos y abreviaturas
* 1.5	Referencias
* 1.6	Resumen
* 2	DESCRIPCIÓN GENERAL
* 2.1	Perspectiva del producto
* 2.3	Características de los usuarios
* 2.4	Restricciones
* 3	REQUISITOS ESPECÍFICOS
* 3.2	Product Backlog
* 3.2.1	Product Backlog
* 3.3	Sprints
* 3.3.1	Sprint 0
* 3.3.2	Spint 1	
* 3.3.3	Spint 2	




### Introducción

Este documento es una Especificación de Requisitos de Software (ERS) para el Sistema de información para la gestión de procesos y control de una aplicación móvil. Esta especificación se ha estructurado basándose en las directrices dadas por el estándar IEEE Práctica Recomendada para Especificaciones de Requisitos Software ANSI/IEEE 830, 1998.


### Propósito

El presente documento tiene como propósito definir las especificaciones funcionales, para el desarrollo de una aplicación móvil que permitirá que trabajadores de mantenimiento y servicios (plomeros, pintores, albañiles, etc) puedan  darse de alta, modificar su perfil y agregar servicios. A su vez podrán ser contactados, dentro de la plataforma, por los visitantes.
Alcance

Esta especificación de requisitos está dirigida a los desarrolladores de la aplicación. El objetivo principal es identificar qué herramientas se van a utilizar al momento de desarrollar este sistema de manera que tenga mayor eficiencia en un futuro. 


### Personal involucrado	

Nombre
Marcelo Delgado
Rol
Scrum Master / Desarrollador
Categoría Profesional
Estudiante
Responsabilidad
Diseño y programación del sistema
Información de contacto
marceloedelgado@gmail.com



Nombre
Mariela Beatriz Gómez
Rol
Scrum Master / Desarrolladora
Categoría Profesional
Estudiante
Responsabilidad
Diseño y programación del sistema
Información de contacto
marielagomez_95@hotmail.com




Nombre
Erick López
Rol
Desarrollador
Categoría Profesional
Estudiante
Responsabilidad
Diseño y programación del sistema
Información de contacto
erick.keyer@gmail.com




Nombre
Valentino Lorenti
Rol
Desarrollador
Categoría Profesional
Estudiante
Responsabilidad
Diseño y programación del sistema
Información de contacto
lorentivalentino@gmail.com



Nombre
Yandira, Díaz
Rol
Desarrolladora
Categoría Profesional
Estudiante
Responsabilidad
Diseño y programación del sistema
Información de contacto
yandiradiaz1@gmail.com



Nombre
Diego Giménez
Rol
Desarrollador
Categoría Profesional
Estudiante
Responsabilidad
Diseño y programación del sistema
Información de contacto
fabian.diego@gmailcom


Nombre
Natalia Beatriz Alvarez
Rol
Desarrolladora
Categoría Profesional
Estudiante
Responsabilidad
Diseño y programación del sistema
Información de contacto
natalia.humanista@gmail.com



Nombre
Braian  Troncoso
Rol
Desarrollador
Categoría Profesional
Estudiante
Responsabilidad
Diseño y programación del sistema
Información de contacto
troncosobraianaxel@gmail.com





### Definiciones, acrónimos y abreviaturas

Nombre
Descripción
Usuario
Persona que usará el sistema para gestionar procesos
SIS-I
Sistema de Información Web para la Gestión de Procesos Administrativos y Académicos
ERS
Especificación de Requisitos Software
RF
Requerimiento Funcional
RNF
Requerimiento No Funcional
FTP
Protocolo de Transferencia de Archivos
Moodle
Aula Virtual


### Referencias

Titulo del Documento
Referencia
Standard IEEE 830 - 1998
IEEE





### Resumen

Breve resumen de las secciones del documento.
Descripción general

### Perspectiva del producto
El sistema será un producto diseñado para trabajar en entornos WEB, lo que permitirá su utilización de forma rápida y eficaz.

### Características de los usuarios

Tipo de usuario
Usuario que contrata servicios
Formación
Manejo de entornos web


Actividades
Observar servicios disponibles. Poder crear su usuario, loguearse en la web y ponerse en contacto con usuarios proveedores de servicios. Puede editar o eliminar su cuenta, hacer comentarios y dar puntajes.





Tipo de usuario
Usuario que brinda servicios
Formación
Manejo de entornos web
Actividades
Poder crear su usuario, loguearse en la web y ponerse en contacto usuarios finales. Crea su perfil especificando el servicio que brinda, carga fotos de sus trabajos y descripción de los servicios que ofrece.  Puede editar o eliminar su cuenta.


.
Restricciones
Interfaz para ser usada con internet (solamente).
Lenguajes y tecnologías en uso: HTML, CSS, Bootstrap, JavaScript, MySQL. 
Los servidores deben ser capaces de atender consultas concurrentemente.
		
El sistema deberá tener un diseño e implementación sencilla, intuitiva y funcional, independiente de la plataforma o del lenguaje de programación.

Requisitos específicos


## Product Backlog


### HISTORIAS DE USUARIOS

* #US01: Como Usuario Cliente me gustaría encontrar profesionales que ofrezcan servicios de mantenimiento domiciliario para elegir entre varias opciones.
* #US02: Como Usuario Cliente quiero poder buscar profesionales o filtrarlos por categorías para encontrar más rápido el servicio que necesito.
* #US03: Como Usuario Cliente una vez elegido el profesional quisiera tener la posibilidad de acceder a más detalles sobre el mismo para contratarlo.
* #US04: Como Usuario Cliente me gustaría tener un botón para que me redireccione directamente al whatsapp del profesional para contactarlo.
* #US05: ComComo Usuario Cliente me gustaría poder calificar a los profesionales de acuerdo a la prestación del servicio que me brindaron para que otros usuarios puedan tener referencias.
* #US06: Como Usuario Cliente me gustaría que en la aplicación se muestre el precio o presupuesto mínimo de trabajo para decidir si contactarlo o no al profesional.
* #US07: Como Usuario Profesional me gustaría poder Registrarme en la aplicación para ofrecer mis servicios.
* #US08: Como Usuario Profesional, una vez Registrado, me gustaría poder Loguearme para configurar mi perfil.
* #US09: Como Usuario Profesional me gustaría poder editar mi perfil profesional para ofrecer mis servicios.
* #US10: Como Usuario Profesional me gustaría poder establecer la tarifa mínima de visita a domicilio para tener visibilidad en la aplicación.
* #US11:  Como Usuario Profesional me gustaría poder agregar una foto de perfil para que el cliente me reconozca.
* #US12:  Como Usuario Profesional me gustaría poder limitar mi horario laboral para no recibir consultas fuera del horario establecido.
* #US13: 
* #US14: 

* #US13: 
* #US14: 
* #US15: 
* #US16: 
* #US17: 
* #US18: 




### 3.2 Sprints.

| Nro de sprint     | 0                                                                                                       |
|-------------------|---------------------------------------------------------------------------------------------------------|
| Sprint Backlog    | #US01, #US02, #US03, #US04, #US05, #US06, #US07, #US08, #US09, #US10, #US11, #US12, #US13, #US14, #US15, #US16, #US17 |
| Responsabilidades | Definir Proyecto.Definir Scrum Master inicial y registrar cada integrante faltante dentro del repositorio a trabajar. Revisar documentación IEEE830 si está completa y retomar desde allí para esta nueva etapa seguir documentando los avances. Delinear el trabajo del grupo. Crear historias de usuarios. Crear documentación y diagramas |
| Calendario        | CIERRE: 05/09 /2023                                                                                     |
|Inconvenientes:    |  |

| Nro de sprint     | 1                                                                                                       |
|-------------------|---------------------------------------------------------------------------------------------------------|
| Sprint Backlog    | #US01, #US02, #US03, #US04, #US05, #US06, #US07, #US08, #US09, #US10, #US11, #US12, #US13, #US14, #US15, #US16, #US17 |
| Responsabilidades | Definir Proyecto.Definir Scrum Master inicial y registrar cada integrante faltante dentro del repositorio a trabajar. Revisar documentación IEEE830 si está completa y retomar desde allí para esta nueva etapa seguir documentando los avances. Delinear el trabajo del grupo. Crear historias de usuarios. Crear documentación y diagramas |
| Calendario        | CIERRE: 05/09 /2023                                                                                     |
|Inconvenientes:    |  |

| Nro de sprint     | 2                                                                                                       |
|-------------------|---------------------------------------------------------------------------------------------------------|
| Sprint Backlog    | #US01, #US02, #US03, #US04, #US05, #US06, #US07, #US08, #US09, #US10, #US11, #US12, #US13, #US14, #US15, #US16, #US17 |
| Responsabilidades | Definir Proyecto.Definir Scrum Master inicial y registrar cada integrante faltante dentro del repositorio a trabajar. Revisar documentación IEEE830 si está completa y retomar desde allí para esta nueva etapa seguir documentando los avances. Delinear el trabajo del grupo. Crear historias de usuarios. Crear documentación y diagramas |
| Calendario        | CIERRE: 05/09 /2023                                                                                     |
|Inconvenientes:    |  |





