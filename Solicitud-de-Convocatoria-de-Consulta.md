La **Solicitud de Convocatoria de Consulta** consiste en un archivo en formato [S\MIME](http://en.wikipedia.org/wiki/S/MIME) firmado por el convocante con su [DNI electrónico](http://www.dnielectronico.es/) que contiene un documento JSON en el que figura:

* El **asunto** de la convocatoria.
* El **contenido** que se pretende consultar.
* **Fecha inicio y fin** de recepción de votos.
* Las **opciones** a elegir.
* Información del [Centro de Control](https://github.com/jgzornoza/SistemaVotacionCentroControl/wiki/Centro-de-Control).
* Las **etiquetas** que el convocante crea puedan ser útiles para clasificar la votación.

El documento se generar y publica usando la [herramienta de publicación](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Herramienta-de-Publicaci%C3%B3n).

## Pasos que se siguen al hacer pública una convocatoria.
Una vez que el convocante rellena los datos solicitados por la [herramienta de publicación](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Herramienta-de-Publicaci%C3%B3n) y pulsa sobre el botón **Firmar y Enviar**, se desencadenan de forma transparente al usuario las siguientes tareas:
 
1. La [herramienta de publicación](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Herramienta-de-Publicaci%C3%B3n) genera un archivo firmado con el [DNI electrónico](http://www.dnielectronico.es/) del convocante y lo envía al [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso).
2. El [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso) hace sus validaciones y si todo es correcto notifica al [Centro de Control](https://github.com/jgzornoza/SistemaVotacionCentroControl/wiki/Centro-de-Control).
3. El [Centro de Control](https://github.com/jgzornoza/SistemaVotacionCentroControl/wiki/Centro-de-Control) hace sus validaciones y si todo es correcto notifica al [Control de Acceso](https://github.com/jgzornoza/SistemaVotacionControlAcceso/wiki/Control-de-Acceso) y la convocatoria se hace pública. 

## Estructura del documento JSON que viaja firmado

    {
    "asunto":"Asunto de la Votación",
    "contenido":"Contenido Votación 1",
    "fechaInicio":"2011-03-25 00:00:00",
    "fechaFin":"2011-03-26 00:00:00",
    "opciones":["Opción B","Opción A"],
    centroControl":{"nombre":"Primer CentroControl", "id":1,
        "serverURL":"http://localhost:8081/SistemaVotacionCentroControl"},
    "etiquetas":["Etiqueta1"," Etiqueta2"]
    }
