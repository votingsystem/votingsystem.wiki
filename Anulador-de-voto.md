El **anulador de voto** es un archivo en formato [S\MIME](http://en.wikipedia.org/wiki/S/MIME) firmado con el [DNI electrónico](http://www.dnielectronico.es/) de un **usuario** que se caracteriza por:

* Tener un campo **Asunto** con la estructura:
	* [ANULADOR DE VOTO] - IdentificadorDeVotacion
* Contener un documento JSON con los siguientes parámetros.
	* **origenHashCertificadoVoto**, cadena origen del hash **hashCertificadoVotoBase64**.
	* **hashCertificadoVotoBase64**, hash en BASE64 que sirve para anular un determinado [certificado de voto](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Certificado-de-voto).
	* **origenHashSolicitudAcceso**, cadena origen del hash **hashSolicitudAccesoBase64**.
	* **hashSolicitudAccesoBase64**, hash en BASE64 que sirve para anular una determinada [solicitud de acceso](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Solicitud-de-acceso).

Si el **anulador de sesión de voto** cumple con los requisitos, la solicitud acabará invalidando el **certificado de voto**, cualquier voto firmado con el **certificado de voto** anulado y la **solicitud de acceso** asociada al **usuario** firmante.

## Estructura del documento JSON firmado en la solicitud
{"origenHashCertificadoVoto":"ggGGBhHNKheoiMBeu23424ppoHNGtyn",

"hashCertificadoVotoBase64":"JnKlouZvmiPewSqgfxOqQ3ofzkMVCX",

"origenHashSolicitudAcceso":"dg564g4hgty47hfrgtbh587yhgbdgb6",

"hashSolicitudAccesoBase64":"JnKlouZvmiPewSqgfxOqQ3ofzkMVCX"
}
