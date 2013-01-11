Al arrancar el procedimiento de voto [el programa que ejecuta el usuario](https://github.com/jgzornoza/SistemaVotacionClienteVoto/wiki/Cliente-de-Voto) envía al [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso) dos archivos en la misma petición:

* Una [solicitud de certificación](http://en.wikipedia.org/wiki/Certificate_signing_request) para que el [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso) le proporcione el [certificado de voto](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Certificado-de-voto) con el que se 
firmará el voto. 
* Un archivo en formato [S\MIME](http://en.wikipedia.org/wiki/S/MIME) firmado con el [DNI electrónico](http://www.dnielectronico.es/) con:

	* Un campo **Asunto** con la estructura '[Solicitud de acceso] - IdentificadorDeVotacion'

	* Un documento JSON en el que figura:
		* Un [hash](http://es.wikipedia.org/wiki/Hash), **hashSolicitudAccesoBase64**, que es una cadena en [Base64](http://es.wikipedia.org/wiki/Base64) que sirve para que el usuario pueda anular la **solicitud de acceso**.
		* La URL del evento que se vota, **eventoURL**.
El **Control de Acceso** guardará la  **solicitud de acceso** enviada por el usuario evitando almacenar ninguna información que relacione a un usuario con un [certificado de voto](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Certificado-de-voto) concreto

[Ejemplo de solicitud de acceso](https://github.com/downloads/jgzornoza/SistemaVotacionControlAcceso/solicitudAcceso.p7m)

## Estructura del documento JSON firmado en la solicitud
{
"hashSolicitudAccesoBase64":"JnKlouZvmiPewSqgfxOqQ3ofzkMVCX",

"eventoURL":"http://sistemavotacioncontrolacceso.cloudfoundry.com/evento?id=1"}}
}