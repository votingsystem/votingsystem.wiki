Una **Convocatoria de Consulta Validada** consiste en un archivo en formato [S\MIME](http://en.wikipedia.org/wiki/S/MIME) firmado por un [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso) y un [Centro de Control](https://github.com/jgzornoza/SistemaVotacionCentroControl/wiki/Centro-de-Control) que sirve para cerciorar que una determinada [Solicitud de Convocatoria de Consulta](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Solicitud-de-Convocatoria-de-Consulta) cumple con los requisitos necesarios para poder llevarse a cabo.

Para que pueda llevarse a cabo una **elección** es necesario que el [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso) y el [Centro de Control](https://github.com/jgzornoza/SistemaVotacionCentroControl/wiki/Centro-de-Control) validen la [Solicitud de Convocatoria de Consulta](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Solicitud-de-Convocatoria-de-Consulta) enviada por un **usuario**. Para ello se tienen que completar los siguientes pasos:

1. El usuario genera con la [Herramienta de Publicación](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Herramienta-de-Publicaci%C3%B3n) una [Solicitud de Convocatoria de Consulta](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Solicitud-de-Convocatoria-de-Consulta) que envía al [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso).
2. El [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso) hace sus validaciones y si todo es correcto envía al [Centro de Control](https://github.com/jgzornoza/SistemaVotacionCentroControl/wiki/Centro-de-Control) un un archivo en formato [S\MIME](http://en.wikipedia.org/wiki/S/MIME) en el que viaja la siguiente información en formato JSON:

    * El **identificador de votación**.
    * Una **URL** que apunta a la [Solicitud de Convocatoria de Consulta](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Solicitud-de-Convocatoria-de-Consulta) firmada por el **usuario**. 
    * El **nif** del usuario que envió el documento.
    * Las **fechas de inicio y fin** de la convocatoria.
    * El **tipo** de documento.
    * El **asunto** del documento.
    * El **contenido** del documento.
    * Las etiquetas descriptivas del documento
    * Las **opciones** que se pueden elegir asociadas a unos identificadores.
    * Los datos del [Centro de Control](https://github.com/jgzornoza/SistemaVotacionCentroControl/wiki/Centro-de-Control) y del servidor de [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso) en el que está publicado el documento.

3. El [Centro de Control](https://github.com/jgzornoza/SistemaVotacionCentroControl/wiki/Centro-de-Control) hace sus validaciones y si todo es correcto devuelve al [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso) el documento firmado por ambas partes.
4. EL [Centro de Control](https://github.com/jgzornoza/SistemaVotacionCentroControl/wiki/Centro-de-Control) y el [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso) hacen publico el documento de la convocatoria firmado por ambas partes (la **Convocatoria de Consulta Validada**).