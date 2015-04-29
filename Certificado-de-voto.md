* El **certificado de voto** es un [certificado electrónico](http://es.wikipedia.org/wiki/X.509#Certificados) anónimo y 
de un solo uso firmado por el [Control de Acceso](https://github.com/votingsystem/votingsystem/tree/master/AccessControl) que se utiliza para firmar el voto.
* Si aparecen dos votos firmados con el mismo **certificado de voto** sólo tiene valor el que lleva incorporado el sello de tiempo mas antiguo.
* El **certificado de voto** tiene un campo SubjectDN con los siguientes parámetros: 
		
	* **OU=hashCertificadoVotoHEX:**. [hash](http://es.wikipedia.org/wiki/Hash) en formato hexadecimal que sirve para que el usuario tenga la opción de anular el **certificado** y cualquier voto asociado al mismo.
	* **OU=eventoId:**. Identificador que el **Control de Acceso** a dado al evento para el que se solicita el **certificado**.
	* **CN=controlAccesoURL:**. URL del **Control de Acceso** que plantea la convocatoria.
