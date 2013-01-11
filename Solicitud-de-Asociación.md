La **Solicitud de Asociación** es un documento firmado con DNI electrónico enviado por un **Usuario** al **Control de Acceso**. La **Solicitud de Asociación** sirve dar de alta [Centros de Control](https://github.com/jgzornoza/SistemaVotacionCentroControl/wiki/Centro-de-Control) y [Observadores](https://github.com/jgzornoza/SistemaVotacionObservador/wiki/Observador) en el **Control de Acceso**.

[Ejemplo de Solicitud de Asociación](http://sistemavotacioncontrolacceso.cloudfoundry.com/mensajeMime?id=1)
### ¿Cómo se asocia un servidor? 
Para asociar un **Centro de Control**, desde el menú de la [Herramienta de Publicación](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Herramienta-de-Publicaci%C3%B3n):

     Herramientas > Asociar Centro de Control
## Estructura del documento JSON firmado en la Solicitud de Asociación
{serverURL:"http://sistemavotacioncentrocontrol.cloudfoundry.com/"}

### Parámetros del documento JSON
* **serverURL**: La URL del **Centro de Control** que se quiera asociar. 