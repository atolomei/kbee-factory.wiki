La portada de kbee Factory tiene paneles de control con la información de los componentes instalados y su estado.

![portada](https://github.com/user-attachments/assets/f5cf3992-432b-4868-8abb-0b173e8c10bf)


## Sistema
Es un panel de información general de status de funcionamiento de todos los componentes.


## Gestión de Datos
Contiene una sección por cada uno de los tres subsistemas de gestión de datos 
(base de datos,  archivos, buscador).

### Base de Datos

![portada-gestion-datos](https://github.com/user-attachments/assets/f21c78fb-cbf3-4133-a309-b451eae95253)

Información de la base de datos PostgreSQL instalada: en el ejemplo versión **17.2**, está instalada en el servidor **localhost**, el nombre de la base es **kbeeio** y pesa **233 MB**.


### Archivos

El servidor kbee puede utilizar múltiples subsistemas de almacenamiento de archivos y.
cada dominio se configura para guardar sus archivos en Odilon, Minio o S3.

A su vez tanto Odilon como Minio pueden tener varias instancias en distintos servidores (sharding). kbee administra las instancias de ellos mediante dos agentes de software internos de la aplicación web: Minio Shard Manager y Odilon Shard Manager. AWS S3 no soporta shading.


![portada-archivos](https://github.com/user-attachments/assets/d5f9f202-0248-4364-a0ef-1654e99d3886)

### Buscador


![portada-buscador](https://github.com/user-attachments/assets/69045e58-51b3-4ecd-97f3-3390c15a81ad)


