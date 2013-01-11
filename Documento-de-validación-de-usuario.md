El **documento de validación de usuario** sirve para validar la [solicitud de certificación](http://en.wikipedia.org/wiki/Certificate_signing_request) enviada por un determinado usuario.

El **documento de validación de usuario** es un documento en formato [S\MIME](http://en.wikipedia.org/wiki/S/MIME) firmado con el DNI electrónico de un administrador de sistema o el propietario del NIF cuya **solicitud de certificación** se desee tramitar.

El contenido del documento firmado consiste en un documento en formato JSON con los datos de la **solicitud de certificación**.

## Estructura del documento JSON firmado en el documento de validación
{deviceId:"12312431234", telefono:"5555555", email:"votante@sistemavotacion.org", nif:"1234567H" }
