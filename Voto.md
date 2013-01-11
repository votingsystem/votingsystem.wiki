Un **voto** final válido es un archivo en formato [S\MIME](http://en.wikipedia.org/wiki/S/MIME) firmado por:

* El **usuario** que vota. Para firmar preservando el anonimato el usuario utiliza un [certificado de voto](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Certificado-de-voto) emitido por el [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso) en respuesta a la [solicitud de acceso](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Solicitud-de-acceso) enviada por el **usuario**.
* El [Centro de Control](https://github.com/jgzornoza/SistemaVotacionCentroControl/wiki/Centro-de-Control).
* El [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso).

Al terminar una **votación** se ponen a disposición pública todos los votos recibidos. Para que cualquiera pueda descargarlos y validarlos.

El usuario puede estar seguro de que se tomará como válida la opción que ha elegido porque al votar recibe como respuesta el archivo firmado por las tres partes. Al terminar una votación puede comprobar que su voto está disponible y si no lo está podrá presentar una reclamación aportando dicho archivo firmado.

## Estructura del documento JSON que viaja firmado en el Voto

    {
     "eventoURL":"http://sistemavotacioncontrolacceso.cloudfoundry.com/eventoVotacion?id=2"
     "opcionSeleccionadaId":"idDeLaOpcionSeleccionada"
    }