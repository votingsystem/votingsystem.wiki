Para configurar una nueva base de datos hay que modificar el archivo [DataSource.groovy](https://github.com/jgzornoza/SistemaVotacionCentroControl/blob/master/grails-app/conf/DataSource.groovy) según la [documentación de Grails, el framework empleado en el desarrollo,](http://grails.org/doc/latest/guide/conf.html#dataSource) y construir la aplicación.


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
          > createuser -P UsuarioVotacion
          > createdb SistemaVotacionControlAcceso
          > psql SistemaVotacionControlAcceso
          SistemaVotacionControlAcceso=# ALTER ROLE UsuarioVotacion WITH PASSWORD 'UsuarioVotacion' \g
          SistemaVotacionControlAcceso=# \q
          > createdb SistemaVotacionCentroControl
          > psql SistemaVotacionCentroControl
          SistemaVotacionCentroControl=# ALTER ROLE UsuarioVotacion WITH PASSWORD 'UsuarioVotacion' \g
          SistemaVotacionCentroControl=# \q
