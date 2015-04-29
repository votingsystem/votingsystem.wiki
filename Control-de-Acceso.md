Servidor gestionado por una **autoridad de confianza** que se encarga de:

* Comprobar la identidad de los votantes. 
* Gestionar la [Autoridad de Certificación](http://es.wikipedia.org/wiki/Autoridad_de_certificaci%C3%B3n) que proporciona los certificados con los que se firman los votos.
* Validar los votos.
* Publicar las copias de seguridad de los resultados de las convocatorias.

Al ser el actor que gestiona la [Autoridad de Certificación](http://es.wikipedia.org/wiki/Autoridad_de_certificaci%C3%B3n) que proporciona los [certificados de voto](https://github.com/votingsystem/votingsystem/wiki/Certificado-de-voto) con los que se firman los votos, ejecutado por una entidad malintencionada, se tiene la posibilidad de guardar información que relacione a un **Usuario** con su **Voto**. **Esta es la mayor pega del sistema**, para garantizar el anonimato de los **votantes** debe ser ejecutado por una entidad que garantice que no se guarda información que relacione al [certificado de voto](https://github.com/votingsystem/votingsystem/wiki/Certificado-de-voto) con el **usuario** que lo solicita.

El **Control de Acceso** es uno de los actores que interviene en el **Sistema de Votación**, el otro es el [Centro de control](https://github.com/votingsystem/votingsystem/wiki/Centro-de-Control).

Diagrama del sistema:
![Diagrama del Sistema de Votación](https://lh5.googleusercontent.com/-BXr_vOpVMUA/Tp_RRkpDuHI/AAAAAAAAAF0/0qkLYJ1s5zc/s786/SistemaVotacion.png)
	
El **Sistema de Votación** permite convocar elecciones y recoger votos garantizando el anonimato de los usuarios. Hace posible el recuento de los resultados por terceros al facilitar el acceso a copias de respaldo que contienen los documentos generados en la votación. 

El procedimiento queda legitimado al recibir confirmaciones firmadas con [firmas electrónicas reconocidas](https://github.com/votingsystem/votingsystem/wiki/Firma-electr%C3%B3nica-reconocida) creadas con el [DNI electrónico](http://www.dnielectronico.es/) del usuario. 

[Aplicación prototipo](http://sistemavotacioncontrolacceso.cloudfoundry.com/)

## Documentos con los que trabaja el Control de Acceso
[Documento de Votación](https://github.com/votingsystem/votingsystem/wiki/Documento-de-votaci%C3%B3n )

[Recibo de Documento de Votación](https://github.com/votingsystem/votingsystem/wiki/Recibo-de-documento-de-votaci%C3%B3n)

[Solicitud de Asociación](https://github.com/votingsystem/votingsystem/wiki/Solicitud-de-Asociaci%C3%B3n)

### Añadir administradores
Para añadir un administrador al sistema hay que añadir al parámetro **SistemaVotacion.adminsDNI** del archivo _WEB-INF\classes\app-config.properties_ la lista de NIF de los adminsitradores separada por comas.

### Almacenes de Claves
Para que el servidor pueda firmar los recibos se necesita seguir los pasos explicados en [Obtener Almacén de Claves](https://github.com/votingsystem/votingsystem/wiki/Almacenes-de-claves)

### Despliegue en el servidor
* Copiar en el directorio _webapps_ de [Tomcat](http://tomcat.apache.org/) el directorio descomprimido con las modificaciones partir del archivo _war_.

## Enlaces
[Preguntas frecuentes](https://github.com/votingsystem/votingsystem/wiki/Preguntas-frecuentes)

[Entorno de desarrollo](https://github.com/votingsystem/votingsystem/wiki/Entorno-de-desarrollo)

[Licencia](https://github.com/votingsystem/votingsystem/wiki/Licencia)