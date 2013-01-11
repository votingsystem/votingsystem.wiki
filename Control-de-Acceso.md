Servidor gestionado por una **autoridad de confianza** que se encarga de:

* Comprobar la identidad de los votantes. 
* Gestionar la [Autoridad de Certificación](http://es.wikipedia.org/wiki/Autoridad_de_certificaci%C3%B3n) que proporciona los certificados con los que se firman los votos.
* Validar los votos.
* Publicar las copias de seguridad de los resultados de las convocatorias.

Al ser el actor que gestiona la [Autoridad de Certificación](http://es.wikipedia.org/wiki/Autoridad_de_certificaci%C3%B3n) que proporciona los [certificados de voto](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Certificado-de-voto) con los que se firman los votos, ejecutado por una entidad malintencionada, se tiene la posibilidad de guardar información que relacione a un **Usuario** con su **Voto**. **Esta es la mayor pega del sistema**, para garantizar el anonimato de los **votantes** debe ser ejecutado por una entidad que garantice que no se guarda información que relacione al [certificado de voto](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Certificado-de-voto) con el **usuario** que lo solicita.

El **Control de Acceso** es uno de los actores que interviene en el **Sistema de Votación**, el otro es el [Centro de control](https://github.com/jgzornoza/SistemaVotacionCentroControl/wiki/Centro-de-Control).

Diagrama del sistema:
![Diagrama del Sistema de Votación](https://lh5.googleusercontent.com/-BXr_vOpVMUA/Tp_RRkpDuHI/AAAAAAAAAF0/0qkLYJ1s5zc/s786/SistemaVotacion.png)
	
El **Sistema de Votación** permite convocar elecciones y recoger votos garantizando el anonimato de los usuarios. Hace posible el recuento de los resultados por terceros al facilitar el acceso a copias de respaldo que contienen los documentos generados en la votación. 

El procedimiento queda legitimado al recibir confirmaciones firmadas con [firmas electrónicas reconocidas](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Firma-electr%C3%B3nica-reconocida) creadas con el [DNI electrónico](http://www.dnielectronico.es/) del usuario. 

[Aplicación prototipo](http://sistemavotacioncontrolacceso.cloudfoundry.com/)

## Documentos con los que trabaja el Control de Acceso
[Documento de Votación](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Documento-de-votaci%C3%B3n )

[Recibo de Documento de Votación](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Recibo-de-documento-de-votaci%C3%B3n)

[Solicitud de Asociación](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Solicitud-de-Asociaci%C3%B3n)
## Instalación en el servidor Tomcat
### Compilación
* [Configuración de la base de datos](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Configuraci%C3%B3n-de-la-base-de-datos)
* La aplicación utiliza [GWT 2.5.0](https://developers.google.com/web-toolkit/) para crear las interfaces de usuario, por eso necesita conocer el valor de la variable de entorno **GWT_HOME** que apunte al directorio en el que se encuentre el [SDK](http://code.google.com/p/google-web-toolkit/downloads/detail?name=gwt-2.5.0.zip&can=2&q=), p.e. /home/sinbad/dev/gwt-2.5.0 
* Para generar la aplicación ejecutar desde el directorio en el que se haya realizado la copia del repositorio de código:

          grails war
Ese comando genera en el directorio  _target_ el archivo _war_ de la aplicación.

### Añadir administradores
Para añadir un administrador al sistema hay que añadir al parámetro **SistemaVotacion.adminsDNI** del archivo _WEB-INF\classes\app-config.properties_ la lista de NIF de los adminsitradores separada por comas.

### Almacenes de Claves
Para que el servidor pueda firmar los recibos se necesita seguir los pasos explicados en [Obtener Almacén de Claves](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Almacenes-de-claves)

### Despliegue en el servidor
* Copiar en el directorio _webapps_ de [Tomcat](http://tomcat.apache.org/) el directorio descomprimido con las modificaciones partir del archivo _war_.

## Enlaces
[Preguntas frecuentes](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Preguntas-frecuentes)

[Entorno de desarrollo](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Entorno-de-desarrollo)

[Licencia](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Licencia)