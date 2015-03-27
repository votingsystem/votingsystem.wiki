Para configurar una nueva base de datos hay que modificar el archivo [DataSource.groovy](https://github.com/jgzornoza/SistemaVotacion/blob/master/AccessControl/grails-app/conf/DataSource.groovy) según la [documentación de Grails](http://grails.org/doc/latest/guide/conf.html#dataSource) y construir la aplicación.


## Configuración de PostgreSQL

[Instalar base de datos en Debian](http://wiki.debian.org/PostgreSql)

### Preparar el servidor de bases de datos

Si las conexiones van a hacerse a través de una red TCP/IP se tienen que incluir las direcciones IP de las máquinas que van a acceder en el archivo _pg_hba.conf_. Para permitir que conectasen las direcciones 192.168.1.[0 ... 24] de una intranet:

          host    all         all       192.168.1.0/24               md5

En el fichero _postgresql.conf_ se debe especificar:

          listen_addresses = '*'

Una vez modificados los ficheros de configuración se pueden cargar los cambios en el servidor ejecutando:

          /etc/init.d/postgresql reload

### Crear el usuario y las bases de datos utilizadas por la aplicación

          $ sudo su
          # su postgres
          > createuser -P userVS

          > createdb AccessControl
          > psql AccessControl
          AccessControl=# ALTER ROLE userVS WITH PASSWORD 'userVS' \g
          AccessControl=# \q

          > createdb ControlCenter
          > psql ControlCenter
          ControlCenter=# ALTER ROLE userVS WITH PASSWORD 'userVS' \g
          ControlCenter=# \q

          > createdb TimeStampServer
          > psql TimeStampServer
          TimeStampServer=# ALTER ROLE userVS WITH PASSWORD 'userVS' \g
          TimeStampServer=# \q

          > createdb CurrencyServer
          > psql CurrencyServer
          CurrencyServer=# ALTER ROLE userVS WITH PASSWORD 'userVS' \g
          CurrencyServer=# \q
