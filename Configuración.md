La configuración del servidor kbee se realiza en el archivo ./config/kbee.properties

Los parámetros son:

```java
# ------------------------------------------
# Database

jdbc.url=jdbc:postgresql://localhost/kbfree
jdbc.driverClassName=org.postgresql.Driver
jdbc.username=kbfree_app
jdbc.password=novamens
liquibase.username=kbfree_admin
liquibase.password=novamens


; --------------------------------------
;
# SOLR Server
#
solr.mode=standalone
solr.url=http://localhost:8983/solr
solr.content-core=prd01-content
solr.file-core=prd01-file


# --------------------------------------
#
# Object Storage
#

kbfs.storage.default=odilon


#
# Object Storage. Odilon
#

odilon.enabled=yes
odilon.shard1.endpoint=http://localhost:9234
odilon.shard1.accesskey=odilon
odilon.shard1.secretkey=odilon
odilon.shard1.fsid= OD01

#
# Object Storage. Minio
#
kbfs2.enabled=yes
kbfs2.shard1.endpoint=http://localhost:9000
kbfs2.shard1.accesskey=AHAF865F4S0C9A95HD45
kbfs2.shard1.secretkey=s59f4D6s87FSvs654SDF4N+S9s5f4fdanpalj96sf
kbfs2.shard1.fsid=prd

#
# Object Storage. Amazon S3
#
#
amazonS3.enabled=yes
amazonS3.region=us-east-1
amazonS3.environment=kbee-prod
amazonS3.accesskey=AKIAWTIE7V
amazonS3.secretkey=




# --------------------------------------
#
# Email
#
email.server=localhost
email.port=25
email.username=postfix
email.password=postfixtexyc0w#
email.auth=false





# --------------------------------------
#
# Vault
#
vault.url=http://127.0.0.1:8200
vault.roleId=84b3057f-8809-d663-659b-4c46fb9728ad
vault.secretId= 26fe8895-78c9-1aaf-d37b-7ecf50fb95e4

```


