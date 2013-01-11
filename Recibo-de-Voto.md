Consiste en un archivo con formato [S\MIME](http://en.wikipedia.org/wiki/S/MIME), firmado con el certificado del servidor que lo emite, que contiene un documento JSON en el que aparece:

* La URL **Control de Acceso** que emitió el [Token de Acceso](https://github.com/jgzornoza/SistemaVotacionProgramaCliente/wiki/Token-de-acceso)
* El identificador del **Evento** que se vota
* El identificador de la **Opción Seleccionada**
* El parámetro **hashEncabezadoSolicitudTokenBase64** del [Token de Acceso](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Token-de-acceso) que acompañaba al [Voto](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Voto)

[Ejemplo de recibo](http://sistemavotacionobservador.cloudfoundry.com/reciboMime?id=1)

El resultado final de una votación vendrá determinado por el recuento de todos los **Recibos de Voto** válidos firmados por el [Centro de Control](https://github.com/jgzornoza/SistemaVotacionCentroControl/wiki/Centro-de-Control)

El [Programa de Votación](https://github.com/jgzornoza/SistemaVotacionClienteVoto/wiki/Cliente-de-Voto) podrá validar que el valor del voto en el recibo coincide con el deseado, en caso contrario se ofrece la posibilidad de anular el **Voto**
## Estructura del documento JSON firmado en el recibo
{
"controlAccesoServerURL":"http://sistemavotacioncontrolacceso.cloudfoundry.com",

"eventoVotacionId":"2",

"opcionDeEventoId":"2",

"hashEncabezadoSolicitudTokenBase64":"DP9hoOmJs6gmVF5EP2sYJukr5wk="}