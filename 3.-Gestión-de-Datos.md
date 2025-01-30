La sección de gestión de datos permite actuar sobre los datos para recuperación ante fallas de infraestructura. 

## Base de Datos
Muestra Indicadores de configuración de la base y, si la instalación lo tiene habilitado, un gateway de base de datos que permite ejecutar sentencias SQL sobre la base de datos.

## Archivos
Muestra Indicadores de configuración y estado de todos los almacenamientos que utiliza el servidor. Para el caso de Minio y Odilon se incluye panel de control del shard de administración así como de cada uno de los servidores.

### Mover
Permite mover archivos de un almacenamiento a otro. 

### Encriptar
Permite encriptar archivos que se cargaron antes de haber habilitado la encriptación del almacenamiento.

### Borrar
Elimina definitivamente archivos de dominios borrados. Es análogo al “vaciar la papelera de reciclaje” de los sistemas operativos personales.

### Remover archivos fantasma
Este comando elimina archivos binarios "fantasma" del almacenamiento de objetos.
Son archivos que están en el almacenamiento de objetos pero que no tienen una entrada de base de datos que haga referencia a ellos. 

Esto se debe a que el archivo se cargó y la transacción no se completó o el archivo se eliminó de la base de datos y aún no se eliminó el archivo del almacenamiento de objetos. (cuando se elimina un archivo de kbee, la eliminación inmediata es del registro de la Base de Datos, la eliminación del archivo la realiza un proceso asincrónico diferido.)

## Buscador 
Muestra Indicadores de configuración y estado del buscador SolR. Además contiene comandos para reparar los índices en caso de problemas de infraestructura..


### Contenidos
Comandos para re indexar contenidos. 

### General
Comando general para reindexar contenidos mediante una sentencia HQL (https://hibernate.org/)

### Rehacer todos los índices
Indexa todo el servidor

### Limpiar índices
Elimina entradas espurias en los índices.
.
### Scheduler
El Scheduler es una cola de trabajos multiproceso cuyo objeto es  respaldar un 
funcionamiento altamente asincrónico de la aplicación.

Mantiene una cola de trabajos, que son ejecutados por sus worker threads. 


![scheduler](https://github.com/user-attachments/assets/fbaea7d2-14f3-4e57-beb9-5766583625e4)


Ejemplos:

Cuando se carga un archivo, el servicio de contenido de la capa de administración de contenido crea un trabajo para indexar de forma asincrónica el contenido del archivo (y permitir completar la transacción de la base de datos rápidamente).


Cuando un usuario edita un rol, el servicio de seguridad crea un trabajo para indexar de forma asincrónica parte de la base de datos.


Cuando un usuario envía un archivo por correo electrónico, el componente de la aplicación web crea un trabajo SendEmail asincrónico..


El Scheduler administra un grupo de threads (normalmente de 20 a 40 subprocesos) que toman trabajos de las colas y los ejecutan. Si un trabajo no se ejecuta, se vuelve a poner en cola 3 veces en total antes de marcarse como "error".
