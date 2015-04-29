La **solicitud de cambio de estado de un actor** consiste en la notificación al [Control de Acceso](https://github.com/votingsystem/votingsystem/tree/master/ControlCenter) del cambio de estado, (**activo** o **no activo**), de un [Centro de Control](https://github.com/votingsystem/votingsystem/wiki/Centro-de-Control).

En una votación intervienen 3 actores:

* Votante.
* [Control de Acceso](https://github.com/votingsystem/votingsystem/tree/master/ControlCenter).
* [Centro de Control](https://github.com/votingsystem/votingsystem/wiki/Centro-de-Control).

La **solicitud de cambio de estado de un actor** es un documento firmado con DNI electrónico enviado con la [Herramienta de Publicación](https://github.com/votingsystem/votingsystem/wiki/Herramienta-de-Publicaci%C3%B3n) al [Control de Acceso](https://github.com/votingsystem/votingsystem/tree/master/ControlCenter).

Para que el cambio de estado del actor tenga efecto, el DNI con el que se firma la solicitud debe estar dado de alta como **administrador** en el [Control de Acceso](https://github.com/votingsystem/votingsystem/tree/master/ControlCenter).
## Estructura del documento JSON firmado en la Solicitud de Asociación
{actorConIPId:"2"}

### Parámetros del documento JSON
* **actorConIPId**: Identificador del [Centro de Control](https://github.com/votingsystem/votingsystem/wiki/Centro-de-Control) en la base de datos del [Control de Acceso](https://github.com/votingsystem/votingsystem/tree/master/ControlCenter). 