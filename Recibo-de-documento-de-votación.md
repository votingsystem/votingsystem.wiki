Consiste en un documento JSON contenido en un archivo con formato [S\MIME](http://en.wikipedia.org/wiki/S/MIME ) firmado por el [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso) que certifica que un determinado [Documento de Votación](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Documento-de-votaci%C3%B3n) se ha publicado correctamente. En el documento JSON aparece:

* El identificador de votación.
* Nombres, apellidos y NIF de la persona que envió la solicitud.
* El contenido descriptivo del asunto que se desea tratar.
* Las opciones que se pueden elegir asociadas a unos identificadores.
* Fecha comienzo y fin de recepción de votos.
* Direcciones IP de los [Observadores](https://github.com/jgzornoza/SistemaVotacionObservador) y del [Centro de Control](https://github.com/jgzornoza/SistemaVotacionCentroControl)

Toda esa información se obtiene del [Documento de Votación](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Documento-de-votaci%C3%B3n) para el que se emite el recibo.