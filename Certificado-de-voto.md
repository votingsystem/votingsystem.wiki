* El **certificado de voto** es un [certificado electrónico](http://es.wikipedia.org/wiki/X.509#Certificados) de un solo uso firmado por el [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso) que sirve para que [el programa utilizado para votar](https://github.com/jgzornoza/SistemaVotacionClienteVoto/wiki/Cliente-de-Voto) firme el voto.
* El **certificado de voto** se genera a partir de una [solicitud de certificación](http://en.wikipedia.org/wiki/Certificate_signing_request) generada por [el programa utilizado para votar](https://github.com/jgzornoza/SistemaVotacionClienteVoto/wiki/Cliente-de-Voto).
* Si aparecen dos votos firmados con el mismo **certificado de voto** no se contabiliza el valor de ningún voto asociado al mismo. 
* El **certificado de voto** tiene un campo SubjectDN con los siguientes parámetros: 
		
	* **OU=hashCertificadoVotoHEX:**. [hash](http://es.wikipedia.org/wiki/Hash) en formato hexadecimal que sirve para que el usuario tenga la opción de anular el **certificado** y cualquier voto asociado al mismo.
	* **OU=eventoId:**. Identificador que el **Control de Acceso** a dado al evento para el que se solicita el **certificado**.
	* **CN=controlAccesoURL:**. URL del **Control de Acceso** que plantea la convocatoria.
