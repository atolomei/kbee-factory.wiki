## kbee Factory

Un servidor kbee es multi-tenant, es decir que permite correr múltiples servidores lógicos independientes. 

Cada servidor lógico se llama dominio y tiene sus propios usuarios,  permisos, contenidos, procesos, etc. Los  dominios no se ven entre sí. Es normal que un servidor kbee contenga decenas de dominios.

![dominios](https://github.com/user-attachments/assets/6666ed1e-47d7-4ee6-a979-7906839c175c)
Consola de dominios


## El dominio kbee 
En todo servidor kbee existe un dominio especial llamado “kbee” que en vez de servir para la gestión de contenidos digitales como los demás contiene todos los dominios del servidor y sirve para administrarlos. Además, en el dominio kbee se puede monitorear el estado de los subsistemas y APIs, y realizar tareas de mantenimiento y recuperación ante problemas de infraestructura. 

El dominio kbee se llama **kbee Factory**; el usuario **root@kbee** es el administrador de la kbee Factory, y también pueden existir otros usuarios con menos permisos.

## Arquitectura de software de kbee

La arquitectura de software de kbee está compuesta por:

- Aplicación web (Java)

Componentes externos para la gestión de datos:

- Servidor de Base de Datos (PostgreSQL)
- Buscador (Apache Solr)
- Almacenamiento de archivos (Odilon, Minio, AWS S3, y otros).

La aplicación web kbee tiene tres componentes principales: las consolas de gestión y consulta de los usuarios de cada dominio, la herramienta de definición del modelo de información de cada dominio, y la kbee Factory. 

Estas aplicaciones utilizan una cantidad de servicios de más bajo nivel tales como indexación, seguridad, motor de workflow y una capa de software que realiza las transacciones atómicas entre la base de datos, buscador y almacenamiento de archivos. 

Además kbee puede integrarse con un servidor de gestión de claves  (Hashicorp Vault y otros)

![arquitectura-kbee](https://github.com/user-attachments/assets/ed221612-2ed2-4749-b8a9-36d043d49f82)

